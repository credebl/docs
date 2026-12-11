---
description: >-
  Enforce the ecosystem's DID issuer trust list and let holders accept or reject
  credentials from issuers the ecosystem does not recognise.
icon: list-check
---

# Issuer trust for holders

A credential can have a valid signature and still come from an issuer the ecosystem does not recognise. The DID issuer trust list is the ecosystem's list of DIDs that may act as credential issuers. The agent enforces the list at verification and at receipt; the holder decides what to do with a credential from an issuer that is not on it.

For the governance side, who decides what and how issuers are added or removed, see Issuer trust governance.

## What is checked

Issuer trust is separate from signature and revocation:

| Check               | Question                                                 | Controlled by                          |
| ------------------- | -------------------------------------------------------- | -------------------------------------- |
| Proof / signature   | Is the credential intact and signed by the key it names? | Credential format, KMS, DID resolution |
| Issuer trust        | Does the ecosystem recognise that issuer DID?            | `TRUST_LIST_DIDS_ENABLED` + trust list |
| Revocation / status | Is the credential still valid?                           | Status list (separate feature)         |

The list applies to DID-signed credentials: `ldp_vc` (VCDM 1.1 and 2.0), `ldp_vp` VCDM 2.0, `jwt_vc_json`, `vc+sd-jwt` and `dc+sd-jwt`. It does not apply to certificate-signed credentials (`x5c`, `did:x509`, mdoc), to DID-signed objects that are not credentials, to Bitstring status list credentials or to AnonCreds.

## Configuration

| Variable                       | Meaning                                                                                                                |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| `TRUST_LIST_DIDS_ENABLED=true` | Enforce the DID trust list. Unset or any other value: DID issuers are not checked.                                     |
| `TRUST_LIST_URL`               | NoAuth: the trust list JSON (below). ClientAuth: unchanged, used for certificates.                                     |
| `TRUST_SERVICE_DID_VERIFY_URL` | ClientAuth only, required with the flag: the trust service's `POST /api/dids/verify`.                                  |
| `ALLOW_TRUST_LIST_FALLBACK`    | `true` skips the DID check when the trust list can't be read, **outside production**.                                  |
| `TRUST_LIST_HOLDER_POLICY`     | `prompt` (default): store an untrusted credential and let the holder accept/reject it. `reject`: refuse it at receipt. |

The hook is registered on the agent and inherited by tenants. The list is read per credential check; there is no cache, so keep the endpoint fast and highly available.

Existing credentials are not re-evaluated. A credential stored before the flag was enabled has no trust tags and stays usable.

## Trust list sources

### NoAuth: trust list JSON

`TRUST_LIST_URL` may return the original certificate array or an object with DIDs:

```json
{
  "certificates": ["-----BEGIN CERTIFICATE-----..."],
  "dids": ["did:web:issuer.example.com", "did:key:z6Mk..."]
}
```

* A DID URL is reduced to its DID, which is what Credo compares.
* Entries that are not DIDs are ignored and logged.
* `"dids": []` means trust no DID.
* An object without `dids` is a configuration error when the flag is on: every DID is rejected and the reason is logged.

### ClientAuth: trust service

For each DID-signed credential the agent sends `POST TRUST_SERVICE_DID_VERIFY_URL` with `{ "did": "<issuer DID>", "tenantId": "<tenant id>" }` and the platform token, and trusts the issuer when the answer is `{ "verified": true }`. Register issuer DIDs with the trust service and keep them `active` for the organisation's ecosystem.

`TRUST_SERVICE_TOKEN_URL` is the platform token endpoint, not Keycloak directly: the agent posts `{ "clientId": "...", "clientSecret": "..." }` and reads `data.access_token`. A dedicated agent uses the organisation's client and sends no `tenantId`; a multi-tenant agent uses the shared trust-service client and sends the tenant id without Credo's `tenant-` prefix. The trust service maps that id to an organisation, so the tenant must be mapped.

## Verifier behaviour

Verification is always strict. A `trustedIssuers` list sent to `POST /agent/credential/verify` still takes precedence for that request.

| Situation (flag on)                                     | Verified DID-signed credential               |
| ------------------------------------------------------- | -------------------------------------------- |
| Issuer DID is listed / verified                         | accepted                                     |
| Issuer DID is not listed / not verified                 | rejected: `Signer did <did> is not trusted`  |
| `dids` is an empty array                                | rejected (trust no DID)                      |
| Trust list has no `dids` (e.g. the array form)          | rejected, logged as a configuration error    |
| Trust list / trust service unreachable or failing       | rejected                                     |
| Same, with `ALLOW_TRUST_LIST_FALLBACK=true`, not prod   | accepted, with a warning                     |
| Same, with `ALLOW_TRUST_LIST_FALLBACK=true`, production | rejected (`NODE_ENV` `PROD` or `PRODUCTION`) |
| Flag off                                                | accepted, as before                          |

Do not set the fallback in production: for DIDs there is nothing to fall back to, so skipping the check trusts every DID.

## Holder behaviour

The credential signature is still verified. If it is valid but the issuer is not trusted, the wallet stores the credential and flags it instead of throwing it away.

| Issuer trust while receiving | Stored as | Usable for presentation       |
| ---------------------------- | --------- | ----------------------------- |
| Trusted                      | accepted  | yes                           |
| Not trusted                  | pending   | only after the holder accepts |
| Cannot be checked            | pending   | only after the holder accepts |

The state is recorded in the credential tags, and derived fields are exposed to wallet clients:

| Field                 | Values                              | Meaning                                                             |
| --------------------- | ----------------------------------- | ------------------------------------------------------------------- |
| `issuerTrust`         | `trusted` / `untrusted` / `unknown` | Result of the check while receiving the credential.                 |
| `issuerTrustAccepted` | `true` / `false`                    | `true` for trusted issuers and for credentials the holder accepted. |
| `issuerTrustPending`  | `true` / `false`                    | Derived: not trusted (or unknown) and not accepted yet.             |

Paginated holder credential lists add the three fields at the top level. DIDComm credential list/detail/form-data responses and DIDComm credential webhooks/websockets add the same fields. Non-paginated OID4VCI holder lists return the raw records, so the state is in `tags` only. The fields are omitted when the credential has no recorded state.

### Accept and reject

| Transport | Accept                                                                                       | Reject                                                                            |
| --------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| OID4VCI   | `POST /openid4vc/holder/credential/accept-trust` with `{ "credentialType", "credentialId" }` | `DELETE /openid4vc/holder/credential` with `{ "credentialType", "credentialId" }` |
| DIDComm   | `POST /didcomm/credentials/{credentialRecordId}/accept-trust`                                | `DELETE /didcomm/credentials/{credentialRecordId}`                                |

`credentialType` is `sd-jwt-vc`, `mso_mdoc` or `w3c-vc`. Accepting marks the credential accepted and returns its trust summary. Rejecting deletes it. Accepting a DIDComm exchange accepts every credential it stored; rejecting deletes the exchange and its credentials. There is no un-accept; a holder who changes their mind rejects the credential and requests it again.

Pending credentials are excluded from automatic DCQL and Presentation Exchange selection, and explicit presentation is rejected until they are accepted. This applies to OpenID4VP holder flows and DIDComm proofs. Accepting a credential does not make a verifier trust its issuer; the verifier applies its own list.

Set `TRUST_LIST_HOLDER_POLICY=reject` to refuse untrusted credentials at receipt, as before. Verifiers are never affected by this setting.

## Rollout

1. Publish the trust list in the ecosystem's change process and keep a dated copy.
2. Enable `TRUST_LIST_DIDS_ENABLED=true` in a non-production agent with `TRUST_LIST_HOLDER_POLICY=prompt`.
3. Issue one credential per supported format from a listed and an unlisted issuer. Listed issuers should verify, unlisted ones should be stored as `untrusted`, and an unreachable list should store `unknown` instead of rejecting.
4. Check the holder APIs and webhooks return the trust fields, and that a pending credential cannot be presented.
5. Deploy to production with `ALLOW_TRUST_LIST_FALLBACK` unset. Monitor the log for trust-list fetch failures and a rising number of `unknown` credentials.
6. Choose the holder policy per ecosystem: `prompt` to let holders decide, `reject` to enforce the list at receipt.

## Troubleshooting

| Symptom                                              | Likely cause and fix                                                                                      |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Every DID is rejected and the log mentions no `dids` | The NoAuth list is the array form or has no `dids` member. Publish the object form.                       |
| `unknown` for every credential                       | The trust list or trust service is unreachable, or the tenant is not mapped to an organisation.           |
| A dedicated agent's DID is not verified              | The trust service resolves the organisation from the client token; check the client and the DID record.   |
| Credentials from a tenant are not verified           | Check `org_agents."tenantId"` → `"orgId"` mapping and that the DID's status is `active`.                  |
| A credential cannot be presented after acceptance    | It is accepted in a different tenant's wallet, or the verifier's own trust list does not include the DID. |
