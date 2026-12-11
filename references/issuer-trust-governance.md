---
description: >-
  How ecosystem leads, members and holder wallet providers use the DID issuer
  trust list to make and communicate trust decisions.
icon: shield-check
---

# Issuer trust governance

The DID issuer trust list is an ecosystem governance instrument. It answers one question: **which DIDs may issue credentials that this ecosystem recognises?**

This page is for ecosystem leads, member organisations and cloud or mobile wallet providers. The technical contract, environment variables and endpoint payloads are in Issuer trust for holders.

## What the list is, and is not

It is:

* a governance instrument, owned by the ecosystem, not by an agent operator;
* a list of issuer DIDs, optionally published next to trusted CA certificates in the same trust list;
* enforced by the agent on every DID-signed credential, at verification and at receipt;
* independent of credential revocation.

It is not:

* a statement that every credential from a listed issuer is true, current or well-formed;
* a replacement for signature verification, holder binding or status checks;
* a revocation list. Removing an issuer stops new credentials from being accepted; it does not invalidate credentials already in wallets;
* an identity proofing scheme by itself. The ecosystem still decides what evidence an issuer must provide.

## Roles

| Role                      | Owns                                                                                                        |
| ------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Ecosystem lead            | The trust policy, the issuer list, additions/removals, review cadence, appeals and communication.           |
| Ecosystem member / issuer | A stable DID, proof of control, accurate metadata, status list support, incident contact, timely updates.   |
| Trust list operator       | Publishing the list or maintaining issuer records in the trust service, with an audit trail.                |
| Agent / platform operator | Enabling `TRUST_LIST_DIDS_ENABLED`, keeping the list endpoint available, monitoring `unknown` and failures. |
| Holder wallet provider    | Showing the trust state honestly, asking the holder, and enforcing the presentation gate.                   |
| Verifier                  | Deciding which issuers it accepts for its own checks, independently of the holder's wallet.                 |

The split is: the ecosystem decides **who is trusted**; the agent decides **what a trusted signature means technically**; the holder decides **whether to keep a credential from an untrusted issuer**.

## Onboarding an issuer

### Collect the evidence

| Field                    | Why                                                                |
| ------------------------ | ------------------------------------------------------------------ |
| Legal entity and country | Identifies who is accountable for the DID.                         |
| Issuer DID(s)            | The exact DIDs to list. DID URLs are reduced to their DID.         |
| DID method               | `did:web`, `did:key`, `did:jwk`, `did:x509` and so on.             |
| Proof of DID control     | A signed challenge or equivalent, checked by the ecosystem.        |
| Credential types         | What the issuer will issue (`ldp_vc`, `jwt_vc_json`, SD-JWT, ...). |
| Status list              | How the issuer revokes credentials.                                |
| Contact and escalation   | Who to reach during an incident or key rotation.                   |
| Review date              | When the listing is reviewed again.                                |

Verify that the DID resolves to the key that will sign credentials, that it is not shared with another organisation without a written arrangement, and that the issuer understands that removal does not revoke credentials already in wallets.

### Record and publish

Keep one decision record per issuer, versioned with the list:

```
Issuer:
DID(s):
Ecosystem:
Credential types:
Evidence of DID control:
Status list / revocation:
Decision: approved | rejected | suspended | removed
Effective from:
Review due:
Approved by:
Notes / conditions:
```

**NoAuth trust list.** Add the DID to the `dids` array at `TRUST_LIST_URL` and publish the new version. Keep previous versions in version control so the ecosystem can show what was trusted on any date.

```json
{
  "certificates": ["-----BEGIN CERTIFICATE-----..."],
  "dids": ["did:web:issuer.example.com"]
}
```

**ClientAuth trust service.** Register the DID with the trust service and keep its status `active` for the organisation's ecosystem. A dedicated agent uses the organisation's client; a multi-tenant agent uses the shared trust-service client and passes the tenant id, so the tenant must be mapped to an organisation.

Test one credential of each supported format from a listed DID and one from an unlisted DID before announcing. The unlisted one should reach the holder as pending, not as silently trusted.

## Key rotation, suspension and removal

**Key rotation.** Add the new DID before the issuer starts using it, keep the old DID listed while credentials signed with it may still be in circulation, then remove it on a published schedule. Overlap is a governance decision, not an agent setting.

**Suspension and removal.** Remove the DID from the list, or mark it inactive in the trust service. From the next check, verifiers reject new presentations, holders receive new credentials as `untrusted`, and already stored credentials stay in wallets but are rejected by verifiers. Suspension is not a recall; use the status list for that.

**Emergency removal.** For a compromised or impersonated issuer:

1. Remove the DID from the list, or mark it inactive in the trust service.
2. Tell verifiers and wallet providers immediately; verifier checks are strict and apply on the next request.
3. Start revocation of affected credentials, or publish guidance if the issuer does not cooperate.
4. Preserve the decision record and the evidence.
5. Review how the DID was onboarded and whether other issuers share the gap.

Do not conflate the actions:

| Action             | Effect on new receipts                | Effect on stored credentials               |
| ------------------ | ------------------------------------- | ------------------------------------------ |
| Remove from list   | Stored as `untrusted`, holder decides | Still in the wallet; verifiers reject them |
| Suspend in service | Same as removal                       | Same as removal                            |
| Revoke credential  | Credential fails the status check     | Still in the wallet but no longer valid    |

## What members must do

* Keep the DID resolvable and the signing keys available for the lifetime of the credentials.
* Publish and maintain a status list, and tell holders how revocation works.
* Do not reuse one DID across ecosystems without agreement.
* Respond to key-compromise reports quickly.
* Tell the ecosystem before changing a DID, a key or a credential format.
* Do not ask holders to bypass a pending state. If a credential is pending, the fix is to get the issuer listed.

## Guidance for holder wallet providers

Cloud wallets, mobile wallets and wallet SDKs should present issuer trust as a decision for the holder, not as a silent success or a hard failure.

| State       | What it means                                                    | What the wallet should do                                         |
| ----------- | ---------------------------------------------------------------- | ----------------------------------------------------------------- |
| `trusted`   | The issuer is on the ecosystem's list.                           | Show the credential normally, with the issuer identified.         |
| `untrusted` | The check succeeded and the issuer is **not** on the list.       | Keep it, mark it unverified, and ask the holder to accept/reject. |
| `unknown`   | The check could not be made (list or trust service unavailable). | Keep it, mark it unchecked, and ask; never present it as trusted. |

The signature is valid in all three cases. Never describe an `untrusted` or `unknown` credential as forged or invalid; describe the issuer as not recognised, or not checkable, by the ecosystem.

Suggested wording:

* Trusted: "Issuer verified — this issuer is on the _\<ecosystem>_ trust list."
* Untrusted: "Issuer not recognised — the credential is correctly signed, but _\<issuer>_ is not on the _\<ecosystem>_ trust list. Accept it only if you trust this issuer."
* Unknown: "Issuer could not be checked — the trust list was unavailable. You can accept the credential now and check again later, or reject it."

Use explicit buttons: **Accept credential** and **Reject and delete**. Do not default to accepting, and do not use "OK" for both.

### Integration

* The OID4VCI `request-credential` response returns stored records with the trust state in `tags` (`issuerTrust`, `issuerTrustAccepted`); `issuerTrustPending` is derived. A paginated list call adds the three fields at the top level.
* DIDComm credential webhooks/websockets carry the same fields; use `issuerTrustPending` to trigger the holder prompt.
* Accept with `POST /openid4vc/holder/credential/accept-trust` or `POST /didcomm/credentials/{credentialRecordId}/accept-trust`.
* Reject with `DELETE /openid4vc/holder/credential` or `DELETE /didcomm/credentials/{credentialRecordId}`.
* Pending credentials are excluded from automatic proof selection and explicit presentation is rejected until accepted. Do not offer them as selectable.
* Call holder APIs with the tenant's token. Acceptance is recorded for that tenant's wallet.
* Batch receipts: group by issuer and ask once per issuer. Accepting a DIDComm exchange accepts all credentials it stored.

### Edge cases

* **A trusted issuer that is later removed.** Accepted credentials stay in the wallet, but verifiers reject them. Do not silently delete them; show that the issuer is no longer recognised.
* **`unknown` at receipt.** Do not treat it as trusted. Offer accept/reject and explain that the check can be retried by receiving the credential again or by restoring the trust list.
* **Credentials received before the feature.** They have no trust tags and are not pending. They remain usable. Enabling the list does not retroactively flag them.
* **Formats without a DID issuer.** mdoc and X.509-signed credentials use the X.509 trust path and are not affected by the DID list.

### Privacy and honesty

* Do not send holder identifiers to the trust list; the agent checks the issuer DID, not the holder.
* Do not imply that "trusted" means the claims are true. It means the issuer is recognised by the ecosystem.
* Keep the trust state visible on the credential after acceptance, so a later review can see what the holder decided.

## Rollout and policy choices

| Environment | Suggested setting                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------------ |
| Development | `TRUST_LIST_DIDS_ENABLED=true`, `TRUST_LIST_HOLDER_POLICY=prompt`, fallback allowed outside production |
| Staging     | Same as production, with a copy of the real list                                                       |
| Production  | `TRUST_LIST_DIDS_ENABLED=true`, `ALLOW_TRUST_LIST_FALLBACK` unset, holder policy chosen per ecosystem  |

Two holder policies belong to the ecosystem lead:

* **`prompt`** (default): holders see unlisted issuers and decide. Best for open ecosystems and phased rollouts, because it avoids losing credentials during list mistakes.
* **`reject`**: unlisted issuers cannot deliver credentials at all. Best where the list is the only door and holder clients cannot be trusted to ask.

Verifier strictness does not depend on this choice. Even with `prompt`, a verifier rejects a presentation from an issuer that is not on its own list.

## FAQ

**Does listing an issuer approve its credentials?** No. It says the issuer is recognised. Signature, status and claim checks still apply.

**Does removing an issuer delete credentials from wallets?** No. It stops new receipts from being trusted and makes verifiers reject presentations. Use revocation to invalidate credentials.

**Can a holder accept a credential the ecosystem removed?** Yes, acceptance is a holder-side record. It does not make verifiers accept the credential.

**What happens if the trust list is down?** New receipts are stored as `unknown` and the holder decides. Verifiers reject, unless `ALLOW_TRUST_LIST_FALLBACK=true` outside production. Do not use the fallback in production.

**Do we need one list per ecosystem?** Usually yes. A shared operator can host several lists, but each ecosystem should point at its own artefact or trust-service scope.

**How do we audit a decision?** Keep the published list and decision records in version control, with effective dates and the approver. The agent reads the current list per check, so the published artefact is the source of truth.
