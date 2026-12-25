---
description: Optional secret storage for CREDEBL Platform credentials using OpenBao
icon: lock
---

# OpenBao Secret Storage (Optional)

The CREDEBL Platform can read credentials from an [OpenBao](https://openbao.org) server instead of plain environment variables. OpenBao is a HashiCorp Vault-compatible secrets engine that gives you a central, access-controlled store.

{% hint style="info" %}
OpenBao is **optional**. It is used only when `ENABLE_BAO=true` and `SECRETS_PROVIDER=openbao`. The platform repository's `.env.demo` ships with `ENABLE_BAO=true`, so set it to `false` if you are not running OpenBao.
{% endhint %}

## What can be stored

| Settings                                                                                                                                               | Secret path                                                                      | When it is read                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- | ---------------------------------- |
| Keys at your bootstrap path (`BAO_SECRET_PATH`)                                                                                                        | Any path allowed by the policy, `secret/data/credebl_resend_api_key` in the demo | Once, at service start-up          |
| `RESEND_API_KEY`                                                                                                                                       | `secret/data/credebl_resend_api_key`                                             | When needed, cached for 10 minutes |
| `SENDGRID_API_KEY`                                                                                                                                     | `secret/data/credebl_sendgrid_api_key`                                           | When needed, cached for 10 minutes |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`                                                                                                     | `secret/data/credebl_smtp_config`                                                | When needed, cached for 10 minutes |
| `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `AWS_PUBLIC_ACCESS_KEY`, `AWS_PUBLIC_SECRET_KEY`, `AWS_S3_STOREOBJECT_ACCESS_KEY`, `AWS_S3_STOREOBJECT_SECRET_KEY` | `secret/data/credebl_aws_keys`                                                   | When needed, cached for 10 minutes |

* **At start-up**, every microservice reads the secret at `BAO_SECRET_PATH` and copies each key into its process environment. A key stored in OpenBao replaces an environment variable of the same name. Restart the service to pick up a change.
* **Email and S3 clients** read their own paths when needed, so you can rotate those credentials without a restart.
* The RustFS storage provider reads its credentials from environment variables only.

### What must stay outside OpenBao

* The `BAO_*` settings, `ENABLE_BAO` and `SECRETS_PROVIDER`, which are needed to reach OpenBao.
* Everything the database seed job needs, such as `CRYPTO_PRIVATE_KEY`. The seed job does not read from OpenBao.
* Settings for Studio, Postgres, Keycloak and the NATS server, which do not read from the platform's OpenBao paths.

The agent controller has its own, separate [OpenBao key management](https://docs.credebl.id/docs/contribute/setup/optional-agent) option. You can use either, both or neither.

## Step 1: Run the OpenBao server

From the root of the platform repository:

```bash
docker compose -f docker-compose.openbao.yml up -d
```

This starts OpenBao on `http://127.0.0.1:8200` with single-node raft storage on a named Docker volume. Server settings are in `config.hcl`, which must be present in the same directory.

{% hint style="warning" %}
The bundled configuration has TLS disabled and is meant for local use. For production, enable TLS, restrict network access, and use more than one unseal key share or an auto-unseal method.
{% endhint %}

## Step 2: Provision the server

OpenBao starts uninitialized and sealed. Run the provisioning script from the same directory. It stores each credential only if the matching environment variable is set. For example, if you use Resend:

```bash
RESEND_API_KEY=your-resend-key ./openbao-init.sh
```

The script initializes and unseals the server, enables the KV v2 engine at `secret/` and the AppRole auth method, creates the `credebl-secrets` policy and the `credebl` role, and prints the role ID and secret ID.

If you do not use Resend, run `./openbao-init.sh` without `RESEND_API_KEY`. The script will not create the demo bootstrap secret, so create it before starting the platform:

1. Sign in to the OpenBao UI at `http://127.0.0.1:8200` with the root token printed by the script.
2. Open the `secret` KV engine and create `credebl_resend_api_key`. Add a startup setting as a flat key-value pair. If you have none to store yet, add `CREDEBL_BOOTSTRAP_READY` with the value `true`.
3. If you use a different `BAO_SECRET_PATH`, create its corresponding secret instead and ensure the AppRole policy grants read access.

The UI path omits `/data/`: `secret/credebl_resend_api_key` corresponds to `secret/data/credebl_resend_api_key`. If the secret already exists, update it without replacing its other keys. The placeholder is copied into each service's environment at startup; it does not enable Resend.

{% hint style="danger" %}
On the first run the script also prints `BAO_UNSEAL_KEY` and `BAO_ROOT_TOKEN`. They are shown **only once**. Store them safely, outside the repository and the platform's `.env` file.
{% endhint %}

To run the script again later, pass `BAO_ROOT_TOKEN`, plus `BAO_UNSEAL_KEY` if the server is sealed and `BAO_SECRET_ID` to print it again.

{% hint style="warning" %}
The script writes each path with `bao kv put`, which **replaces every key at that path**. If you added other keys to `secret/credebl_resend_api_key` (for example NATS seeds) and run the script again with `RESEND_API_KEY` set, those keys are removed from the current version. Use `bao kv patch` to add or change single keys.
{% endhint %}

## Step 3: Configure the platform

```sh
ENABLE_BAO=true
SECRETS_PROVIDER=openbao
BAO_URL=http://openbao:8200
BAO_SECRET_PATH=secret/data/credebl_resend_api_key
BAO_ROLE_ID=<role-id>
BAO_SECRET_ID=<secret-id>
```

{% hint style="warning" %}
`BAO_URL` must be reachable from every service. In containers on the same Compose network use `http://openbao:8200`. Use `http://127.0.0.1:8200` only when the services run directly on the host. The script prints the loopback address, so change it for containers.
{% endhint %}

Restart the services. Each one logs `Successfully fetched secrets from OpenBao` when it has read them.

{% hint style="danger" %}
If OpenBao cannot be reached, is sealed or rejects the credentials, a service logs `Critical Lifecycle Boot Failure` and **carries on with its environment variables**. Check the logs after a deployment.
{% endhint %}

## Store NATS credentials in OpenBao

{% hint style="info" %}
This needs a platform build that includes [credebl/platform#1964](https://github.com/credebl/platform/pull/1964). It is not in release v2.3.3 or earlier, where NATS credentials must stay in environment variables.
{% endhint %}

NATS NKey seeds (or `NATS_PASSWORD`) can be stored at the bootstrap path and removed from the environment. The variable names are:

`API_GATEWAY_NKEY_SEED`, `USER_NKEY_SEED`, `ORGANIZATION_NKEY_SEED`, `AGENT_PROVISIONING_NKEY_SEED`, `AGENT_SERVICE_NKEY_SEED`, `VERIFICATION_NKEY_SEED`, `LEDGER_NKEY_SEED`, `ISSUANCE_NKEY_SEED`, `CONNECTION_NKEY_SEED`, `ECOSYSTEM_NKEY_SEED`, `CREDENTAILDEFINITION_NKEY_SEED`, `SCHEMA_NKEY_SEED`, `UTILITIES_NKEY_SEED`, `CLOUD_WALLET_NKEY_SEED`, `GEOLOCATION_NKEY_SEED`, `NOTIFICATION_NKEY_SEED`, `X509_NKEY_SEED`, `OIDC4VC_ISSUANCE_NKEY_SEED`, `OIDC4VC_VERIFICATION_NKEY_SEED`

Put the values in a flat JSON file named `nats-seeds.json`. Restrict access to the file and do not commit it. Ensure the bootstrap secret already exists; `kv patch` cannot create it. The following command targets the demo bootstrap path. If you changed `BAO_SECRET_PATH`, use its corresponding KV CLI path instead.

Enter the root token printed by the provisioning script when prompted:

```bash
printf 'OpenBao root token: '; read -rs BAO_ROOT_TOKEN
echo
docker exec -i -e BAO_TOKEN="$BAO_ROOT_TOKEN" openbao \
  bao kv patch secret/credebl_resend_api_key - < nats-seeds.json
unset BAO_ROOT_TOKEN
```

After the patch succeeds, delete the file, remove the same variables from `.env`, and restart the services.

For NKey authentication, configure the NATS server with the public keys matching the stored seeds. For username/password authentication, configure the server with the corresponding username and password. Keep `NATS_USER` and the appropriate authentication type in the platform configuration.

The agent controller does not read from these paths, so its NATS credentials are configured separately.

## Migrating from .env

There is no automatic migration. `openbao-init.sh` reads shell environment variables, not your `.env` file, and copies only the Resend, SendGrid, SMTP and AWS keys. Copy anything else yourself.

1. Back up `.env` and keep the backup private.
2. Provision OpenBao first (Step 2). Running the script again later can replace keys you added.
3. Save the script below as `env2json.py`. It prints the settings you name from an `.env` file as JSON, and stops if one is missing or empty.

```python
import json, re, sys

wanted, out = sys.argv[2:], {}
for line in open(sys.argv[1]):
    m = re.match(r'\s*(?:export\s+)?([A-Za-z_]\w*)\s*=\s*(.*?)\s*$', line)
    if not m or m[1] not in wanted:
        continue
    value = m[2]
    quoted = re.match(r'(["\'])(.*)\1\s*(?:#.*)?$', value)
    if quoted:
        value = quoted[2].replace('\\n', '\n') if quoted[1] == '"' else quoted[2]
    else:
        value = value.split('#')[0].rstrip()
    out[m[1]] = value
missing = [k for k in wanted if not out.get(k)]
if missing:
    sys.exit('missing or empty: ' + ' '.join(missing))
print(json.dumps(out))
```

4. Pipe the output straight into OpenBao, so no plaintext file is left behind. Set `BAO_ROOT_TOKEN` in your shell and name your own keys:

```bash
python3 env2json.py .env CRYPTO_PRIVATE_KEY API_GATEWAY_NKEY_SEED USER_NKEY_SEED \
  | docker exec -i -e BAO_TOKEN="$BAO_ROOT_TOKEN" openbao \
    bao kv patch secret/credebl_resend_api_key -
```

Use `bao kv put` instead if the secret does not exist yet. SMTP and AWS keys go to their own paths, `secret/credebl_smtp_config` and `secret/credebl_aws_keys`.

5. Set `ENABLE_BAO=true` and the `BAO_*` values, remove the moved keys from the `.env` your services use, and restart. Check that each service logs `Successfully fetched secrets from OpenBao`.

{% hint style="danger" %}
The seed job and Studio do not read from OpenBao. Keep `CRYPTO_PRIVATE_KEY` in their settings, with exactly the same value, or existing encrypted data cannot be read.
{% endhint %}

Some settings are read before secrets are loaded, so keep them in `.env`: `SUPABASE_URL`, `SUPABASE_KEY`, `UPLOAD_LOGO_HOST`, `OOB_BATCH_SIZE`, `PROOF_REQ_CONN_LIMIT`, `PULL_CONSUMER`, `DID_STREAM`, `AGGREGATE_STREAM` and `HEALTH_TARGETS`. This list may not be complete, so test each setting you move. Move NATS seeds only if your build supports it (see [Store NATS credentials in OpenBao](openbao.md#store-nats-credentials-in-openbao)).

## Use your own OpenBao server

If you do not use the bundled server, create the policy and role yourself with an admin token:

```bash
bao secrets enable -path=secret kv-v2
bao auth enable approle

bao policy write credebl-secrets - <<'POLICY'
path "secret/data/credebl_*" {
  capabilities = ["read"]
}
path "secret/metadata/credebl_*" {
  capabilities = ["read", "list"]
}
POLICY

bao write auth/approle/role/credebl \
  token_policies=credebl-secrets \
  secret_id_ttl=0 token_ttl=30m token_max_ttl=1h

bao read -field=role_id auth/approle/role/credebl/role-id
bao write -f -field=secret_id auth/approle/role/credebl/secret-id
```

`secret_id_ttl=0` creates a secret ID that does not expire. If your policy requires expiry, replace the secret ID before it runs out and restart the services.

Before starting the platform, populate the secrets using an admin token. In the OpenBao UI, open the `secret` KV engine and create each required secret with flat key-value pairs:

* Create `credebl_resend_api_key` for the demo bootstrap path. Add the `RESEND_API_KEY` if you use Resend, and any other keys the services need at startup, such as NATS seeds. If you use a different `BAO_SECRET_PATH`, create that secret instead and ensure the policy grants it read access.
* If you use SendGrid, create `credebl_sendgrid_api_key` with `SENDGRID_API_KEY`. If you use SMTP, create `credebl_smtp_config` with `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, and `SMTP_PASS`.
* If you use AWS S3, create `credebl_aws_keys` with the applicable AWS key pairs listed in **What can be stored**.

The bootstrap secret must exist even when its client-specific credential is not used. In that case, populate it with another startup setting, or use the placeholder described in Step 2. The UI uses paths without `/data/`; for example, `secret/credebl_resend_api_key` corresponds to `secret/data/credebl_resend_api_key` in `BAO_SECRET_PATH`. Check the paths and keys before configuring the platform in Step 3.

## After a restart: check the seal

The data survives a container restart. With the bundled manual-unseal configuration, OpenBao comes back **sealed** and the platform cannot read secrets until you unseal it:

```bash
docker exec -it openbao bao operator unseal
```

Enter the unseal key when asked. If your configuration uses multiple key shares, repeat the command with enough distinct shares to meet the threshold.

If you configured auto-unseal, OpenBao attempts to unseal automatically. Check its seal status and the auto-unseal provider if it remains sealed. Once OpenBao is unsealed, restart any platform service that started while it was sealed.

## Upgrading to OpenBao 2.7

OpenBao 2.7 removed the `file` storage backend used by earlier versions of the bundled configuration. On that data it stops with `unknown storage type file`. Before upgrading an existing volume, back it up and migrate it to raft once with a 2.6 image:

* Docker Compose: follow the [upgrade steps in the platform README](https://github.com/credebl/platform#openbao-secret-storage-optional).
* AWS ECS: follow [OpenBao 2.7 and AWS ECS deployments](https://github.com/credebl/platform/blob/main/docs/openbao-ecs.md).

## Disabling OpenBao

Set `ENABLE_BAO=false`, put the credentials back in `.env`, and restart the services.
