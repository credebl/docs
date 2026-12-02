# v.2.3.1

Platform `v2.3.1` was released on **2 December 2026**, together with agent controller `v2.3.4` (`ghcr.io/credebl/credo-controller:v2.3.4`) and schema file server `v2.0.0` (`ghcr.io/ayanworks/schema-file-server:v2.0.0`). The previous release is [v2.3.0](v.2.3.0.md). Full platform changelog: [v2.3.0...v2.3.1](https://github.com/credebl/platform/compare/v2.3.0...v2.3.1).

## Agent controller compatibility

Platform `v2.3.1` requires agent controller `v2.3.4`. The image name is unchanged (`ghcr.io/credebl/credo-controller`).

```env
AFJ_VERSION=ghcr.io/credebl/credo-controller:v2.3.4
```

**Tested pair:** platform `v2.3.1` with agent controller `v2.3.4`. Checked: agent spin-up through the platform, SD-JWT and mdoc issuance, OID4VP verification with a DID signer and with x5c signers (`x509_san_dns` and `x509_hash`), selective disclosure, SD-JWT revocation, and multi-tenant mode.

### What agent controller 2.3.4 adds

* **Holder-controlled credential binding.** `request-credential` takes a `binding` object, and the platform forwards it.
* **VCDM 2.0 `ldp_vc`**: issuance, holder storage and listing, and OpenID4VP presentation. Bitstring status entries are kept on `ldp_vc` credentials.
* **Remote JSON-LD contexts resolve on Node 26.** Without this fix, issuing a JSON-LD credential with a remote `@context` fails with `invalid onError method`.
* The controller now builds with Bun. The image name and API are unchanged.

Earlier `2.3.x` behaviour still applies: notifications on by default, `did:web` validation, and plaintext `did:polygon` key import off. See [v.2.3.0](v.2.3.0.md).

## Platform

### Features

* **OID4VC holder binding.** The request-credential API accepts an optional `binding` object: `new-key` with optional `didMethod` and `signatureAlgorithm`, or `existing-did` with `holderDidUrl` and `policy`. The platform forwards it unchanged. The flat `holderDidUrl` and `bindingPolicy` fields keep working. See [Holder binding methods](../platform-apis/oid4vc-apis/holder-binding-methods.md).
* **Holder primary DID suggestion.** `GET`, `PUT` and `DELETE /orgs/:orgId/users/:userId/oid4vc/holder/primary-did`. It only pre-fills a UI and is never injected into a credential request; a fresh key stays the default.
* **Platform health.** `GET /platform/health` (platform admin only) checks every microservice through its `/health/ready` probe, configured with `HEALTH_TARGETS` (a comma-separated `service=baseUrl` list), plus a NATS ping. The result is cached for 5 seconds.
* **Service health endpoints.** A NATS microservice serves `GET /health/live` and `GET /health/ready` on a separate port when you set `HEALTH_PORT`. It is off by default. `/health/ready` returns `503` when the database, NATS or, for issuance and notification, Redis is unreachable.

### Fixes

* **Agent provisioning.** The readiness check waits until `POST /agent/token` returns `200`. Each agent starts in its own compose project, so starting a new agent no longer recreates the previous agent's container.
* **Agent provisioning image.** The runtime directories (`endpoints`, `agent-config`, `token`) are mode `775` and owned by the app user, instead of world-writable `777`.
* `docker-compose.yml` declares the `platform-volume` volume.

### Images and delivery

Service images contain production dependencies only and share one `node_modules` layer. They are 17% to 63% smaller:

| Image                | Before  | After                                         |
| -------------------- | ------- | --------------------------------------------- |
| `agent-provisioning` | 2.67 GB | 1.25 GB (987 MB with `INSTALL_AWS_CLI=false`) |
| `agent-service`      | 1.73 GB | 929 MB                                        |
| `seed`               | 1.09 GB | 893 MB                                        |

The seed image no longer needs `ts-node`. arm64 images build on native runners, so unchanged layers are shared between services.

## Schema file server

`docker-compose.yml` runs the Bun based image `ghcr.io/ayanworks/schema-file-server:v2.0.0`. It **refuses to start unless `JWT_TOKEN_SECRET` is set**. There is no default. Tokens are no longer printed in the logs. See [Schema File Server](../../contribute/setup/service-setup.md#schema-file-server).

```bash
openssl rand -base64 32
docker exec schema-file-server bun scripts/token.ts 3600
```

## Upgrade notes

* **Set `JWT_TOKEN_SECRET`** for the schema file server (`openssl rand -base64 32`), then create a write token with the `docker exec` command above and put it in `SCHEMA_FILE_SERVER_TOKEN` (`.env`) and `FILE_SERVER_TOKEN` (`agent.env`).
* **Set `AFJ_VERSION`** to `ghcr.io/credebl/credo-controller:v2.3.4`.
* **Health endpoints are opt-in.** Nothing changes unless you set `HEALTH_PORT` on a service and `HEALTH_TARGETS` on the gateway.

### Upgrade checklist

1. Back up the environment files and the schema file server `schemas` directory.
2. Generate `JWT_TOKEN_SECRET` and add it to the schema file server environment.
3. Set `AFJ_VERSION` to `ghcr.io/credebl/credo-controller:v2.3.4`.
4. Pull the new images (or rebuild without cache) and deploy `agent-service` and `agent-provisioning` together.
5. Create a new schema file server token and update `.env` and `agent.env`.
6. Run your regression tests.

## Known limitations

* **Trust list default (mdoc and x509 verification).** The default `TRUST_LIST_URL` in `agent.env` points at an empty file, and verification then fails with `Unexpected end of JSON input`. Until it is fixed, set `ALLOW_TRUST_LIST_FALLBACK=true` and add the issuer's certificate to the verifier agent (`POST /x509/trusted`), or host a real trust list. Tracked in [platform#1902](https://github.com/credebl/platform/issues/1902) and [agent-controller#531](https://github.com/credebl/agent-controller/issues/531).
* **mdoc revocation is not supported.** Revocation works for SD-JWT and W3C JSON-LD only, with a DID signer. The agent rejects a revocable mdoc offer. Tracked in [platform#1903](https://github.com/credebl/platform/issues/1903) and [agent-controller#530](https://github.com/credebl/agent-controller/issues/530).
* **`dc_api` response mode on `/oid4vp/presentation`.** `expectedOrigins` is required but neither documented nor validated, so leaving it out returns a `500` ([platform#1901](https://github.com/credebl/platform/issues/1901)). The controller's holder API cannot act on `dc_api` requests; they need a browser wallet.
