---
description: >-
  Import X.509 certificates and did:x509 through the Platform API, with
  encrypted keys and certificate chains
---

# X.509 and did:x509

{% hint style="info" %}
Available in Platform **v2.3.1** with agent controller **v2.3.4**. It needs an agent controller release that includes the encrypted key import and did:x509 APIs. **Agent controller v2.3.2 does not have them.** Check the **Compatibility matrix** in the Releases section for the matching agent version.
{% endhint %}

This page covers what the **Platform API** (API gateway) gives you. The agent side (JWE envelope format, did:x509 policies, supported key types, KMS backends) is explained in the **Agent Controller APIs** section.

## What is new

* **Private keys are sent encrypted.** Import APIs take the key inside an `encryptedKey` envelope. Plain text keys are rejected.
* **Certificate chain for X.509 signing certificates.** You can save the intermediate and root CA certificates with your signing certificate. The full chain goes with every credential you sign with it.
* **did:x509 import.** Import a CA issued chain and its leaf key as a `did:x509` for your organisation.
* **KMS backend of each DID.** The Platform shows where the key of each DID is kept (`askar`, `node`, `openbao` or `mixed`).
* **Clearer error on certificate activation.** The error tells which certificate is clashing.

All paths below are relative to the API gateway, for example `https://<gateway-host>/v1`. Every call needs a Bearer token of a user in that organisation.

## Step 1: create a key import session

Every key import starts with a session. The agent of your organisation gives a one-time public key, and you encrypt your private key with it.

`POST /orgs/{orgId}/agents/did/import/session`

* Roles: Owner, Admin, Issuer
* Body: `{ "method": "<method>" }`

| `method`           | Use it for                                                     |
| ------------------ | -------------------------------------------------------------- |
| `key`              | Import a key for `did:key`                                     |
| `web`              | Import a key for `did:web`                                     |
| `polygon`          | Import a key for `did:polygon`                                 |
| `x509`             | Import a did:x509 (leaf key)                                   |
| `x509-certificate` | Import an X.509 signing certificate (used for mDoc and SD-JWT) |

Response `data` (short):

```json
{
  "sessionId": "...",
  "method": "x509",
  "expiresAt": "2026-11-17T12:00:00.000Z",
  "alg": "RSA-OAEP-256",
  "enc": "A256GCM",
  "publicKeyJwk": { "kty": "RSA", "n": "...", "e": "AQAB" },
  "protectedHeader": { "...": "..." }
}
```

* A session works only **once**, only for the **same method** and only for the **same organisation agent**.
* It expires in 5 minutes by default.
* The response has `Cache-Control: no-store`, so it is not cached.

## Step 2: encrypt the key

* Build a JWE (compact) with `RSA-OAEP-256` and `A256GCM`, using `publicKeyJwk` and `protectedHeader` from step 1.
* The JWE payload is the key, for example `{ "privateKey": "-----BEGIN PRIVATE KEY-----\n..." }`.
* You get an envelope like this:

```json
{ "sessionId": "...", "jwe": "eyJhbGciOi..." }
```

* Send this envelope as `encryptedKey` in the import request (step 3).

{% hint style="success" %}
Studio does steps 1 and 2 for you in the browser. The key never leaves the browser as plain text.
{% endhint %}

## Import an X.509 signing certificate (with chain)

Use this for the certificate that signs **mDoc** and **SD-JWT** credentials with `x5c`.

`POST /x509/{orgId}/import`

* Roles: Owner, Admin
* Session method: `x509-certificate`

| Field              | Required | Meaning                                                                                      |
| ------------------ | -------- | -------------------------------------------------------------------------------------------- |
| `certificate`      | yes      | Your signing certificate (PEM or base64 DER).                                                |
| `encryptedKey`     | yes      | Private key of `certificate`, encrypted with the session from step 1.                        |
| `certificateChain` | no       | Certificates **after** `certificate`: intermediate CA(s), then root CA last. Max 10 entries. |
| `keyType`          | no       | `P-256` (default) or `Ed25519`.                                                              |

```json
{
  "certificate": "-----BEGIN CERTIFICATE-----\n...signing cert...\n-----END CERTIFICATE-----",
  "certificateChain": [
    "-----BEGIN CERTIFICATE-----\n...issuing CA...\n-----END CERTIFICATE-----",
    "-----BEGIN CERTIFICATE-----\n...root CA...\n-----END CERTIFICATE-----"
  ],
  "encryptedKey": { "sessionId": "...", "jwe": "..." }
}
```

What the Platform checks before sending to the agent:

* Every entry is a valid X.509 certificate.
* The order is correct: each certificate is **issued and signed by the next one**, root last.
* If not, you get `422` with a clear message, for example `certificateChain[0] was not issued by certificateChain[1]. List the chain in order...`

What happens after import:

* The chain is saved with the certificate (new column `x509_certificates.certificateChain`).
* When you issue an mDoc or SD-JWT credential with this certificate, the `x5c` header has the **full chain**: your certificate first, then the chain.
* So a wallet can build the path up to a root CA it trusts.

{% hint style="info" %}
The `certificateChain` field is optional. Old certificates without a chain keep working as before, with only the signing certificate in `x5c`.
{% endhint %}

### Activate a certificate

`PUT /x509/{orgId}/activate/{id}`

* Only one active certificate can cover a date range.
* If the dates overlap with another active certificate, the error now names it, for example: `... Conflicting certificate: issuer.example.com (expires 10 Nov 2027, id a50877c5)`
* Deactivate that certificate first (`PUT /x509/{orgId}/deactivate/{id}`), then try again.

## Import a did:x509

Use this when you have a CA issued certificate chain and want a `did:x509` for your organisation.

`POST /orgs/{orgId}/agents/did/x509/import`

* Roles: Owner, Admin, Issuer
* Session method: `x509`

| Field              | Required | Meaning                                                                                           |
| ------------------ | -------- | ------------------------------------------------------------------------------------------------- |
| `certificateChain` | yes      | **Leaf first, root CA last.** Each entry can be PEM, a PEM bundle or base64 DER. 1 to 10 entries. |
| `encryptedKey`     | yes      | Private key of the **leaf**, encrypted with the session from step 1.                              |
| `policies`         | no       | Policies of the DID. Default is `subject:CN` of the leaf.                                         |
| `did`              | no       | Import an existing did:x509. It is checked against the chain.                                     |
| `isPrimaryDid`     | no       | Make it the primary DID of the organisation. Default `false`.                                     |

Policy examples:

```json
{ "type": "subject", "fields": { "CN": "issuer.example.com", "O": "Example Org" } }
{ "type": "san", "sanType": "dns", "value": "issuer.example.com" }
{ "type": "eku", "value": "1.3.6.1.5.5.7.3.3" }
{ "type": "fulcio-issuer", "value": "https://accounts.example.com" }
```

* The agent checks the key matches the leaf, and checks the whole chain (signatures, CA flags and validity dates).
* The DID is saved in the organisation DID list like any other DID.

### Get the stored chain of a did:x509

`GET /orgs/{orgId}/agents/did/x509/chain/{did}`

* Roles: Owner, Admin, Issuer, Verifier
* Returns the chain saved with the DID (leaf first).

{% hint style="warning" %}
A did:x509 has `:` and sometimes `%` characters. **URL-encode the full DID** when you put it in the path.
{% endhint %}

## See where the key of a DID is kept (KMS backend)

* The DID list `GET /orgs/{orgId}/dids` now has a `kmsBackend` field for every DID.
* For details of one DID, call:

`GET /orgs/{orgId}/dids/{did}/kms`

* Roles: Owner, Admin, Issuer, Member
* Response `data`:

```json
{
  "did": "did:x509:0:sha256:...::subject:CN:issuer.example.com",
  "kmsBackend": "askar",
  "keys": [{ "...": "..." }]
}
```

| `kmsBackend` | Meaning                                           |
| ------------ | ------------------------------------------------- |
| `askar`      | Key is in the agent's encrypted wallet (default). |
| `node`       | Key is in the agent's Node KMS (RSA, P-521).      |
| `openbao`    | Key is in OpenBao. It cannot be exported.         |
| `mixed`      | The DID has keys in more than one backend.        |
| `null`       | Not known yet, or the agent does not report it.   |

* The value is saved in `org_dids.kmsBackend`.
* **Old DIDs** (created before this release) show `null` in the list until someone opens `.../kms` for that DID once. Then the value is read from the agent and saved.
* This API only reads. It never moves a key.

## Cloud wallet: did:polygon key import

The cloud wallet works the same way:

1. `POST /did/import/session` with `{ "method": "polygon" }` on the holder's cloud wallet.
2. `POST /did` with `encryptedKey` instead of `privatekey`.

## Plain text keys

* Fields `privateKey`, `privateKeyJwk`, `passphrase` and `privatekey` are **rejected by default** at the API gateway. The key does not reach NATS, other services or logs.
* Error: `Plaintext private key import is disabled. Request a key import session and send the encryptedKey envelope instead.`
* Only for migration of old clients, you can set `ALLOW_PLAINTEXT_KEY_IMPORT=true`.
  * The agent has the same check. You must set the flag on **both** Platform and agent, otherwise it still fails.
  * Do not use it in production. Remove it once your clients use the encrypted flow.

## For operators: upgrade checklist

* Upgrade the agent controller to a version with the key import session and did:x509 APIs.
* Run Prisma migrations. Two new columns are added, existing rows are not changed:
  * `org_dids.kmsBackend` (nullable)
  * `x509_certificates.certificateChain` (empty list by default)
* Upgrade Studio to the version that encrypts keys in the browser. Older Studio versions send plain text and will get the error above.
* If you run many agent instances behind a load balancer, use sticky routing for the agent. The session is kept in agent memory, so the session call and the import call must reach the same instance.

## Errors

| Status | Message (short)                                                    | What to do                                                       |
| ------ | ------------------------------------------------------------------ | ---------------------------------------------------------------- |
| 400    | `Plaintext private key import is disabled...`                      | Send `encryptedKey` from an import session.                      |
| 400    | `method must be one of key, web, x509, polygon, x509-certificate`  | Use a valid session method.                                      |
| 400    | `certificateChain must contain at most 10 entries`                 | Send a shorter chain.                                            |
| 4xx    | Session is invalid or has expired                                  | Create a new session. Each session works only once.              |
| 400    | `did:x509 does not validate against certificateChain: ...`         | Check order (leaf first), missing intermediate, or expired cert. |
| 409    | `Certificate date range collides ... Conflicting certificate: ...` | Deactivate the named certificate first.                          |
| 422    | `certificateChain[n] is not a valid X.509 certificate`             | Fix that entry (PEM or base64 DER).                              |
| 422    | `... was not issued by certificateChain[n] ...`                    | Put the chain in order, root last.                               |

## Prepare your files

If your CA gave you a `.p12` / `.pfx` file:

```bash
openssl pkcs12 -in bundle.p12 -clcerts -nokeys -out leaf.pem
openssl pkcs12 -in bundle.p12 -cacerts -nokeys -out ca-chain.pem
openssl pkcs12 -in bundle.p12 -nocerts -nodes -out leaf.key
```

Check the chain before import:

```bash
openssl verify -CAfile root.pem -untrusted issuing.pem leaf.pem
```

* For **did:x509**: send `leaf.pem`, then `ca-chain.pem` (issuing CA, then root) in `certificateChain`.
* For an **X.509 signing certificate**: send `leaf.pem` in `certificate`, and the CA certificates in `certificateChain`.
