---
description: APIs of the CREDEBL agent controller for DIDs and keys
icon: key
---

# Agent Controller APIs

The agent controller is the REST service that runs next to each CREDEBL agent (dedicated or tenant). These pages explain the APIs for bringing your **existing keys, certificates and DIDs** into the agent.

* Encrypted key import - how to send a private key to the agent safely, without plain text.
* Import did:web from an authority - use a did:web that is created and hosted by someone else, for example a government agency.
* did:x509 - import a CA issued certificate chain and use it as a DID, to sign and verify SD-JWT VC credentials.
* [Signing keys and credential formats](signing-key-types.md) - which DID key types can sign JSON-LD, JWT and SD-JWT credentials.
* KMS backends - where the agent stores each key (Askar, Node or OpenBao) and how to check it.
* X.509 issuance and holder errors - full chain in mDoc and SD-JWT, mDoc dates, certificate name format and readable wallet errors.
* Issuer trust for holders - enforce the ecosystem DID issuer trust list and let holders accept or reject credentials from issuers the ecosystem does not recognise.

{% hint style="warning" %}
These pages describe agent controller `v2.3.4`, paired with platform `v2.3.1`. With an older agent, did:x509 import, encrypted key import and KMS backend reporting are not available.
{% endhint %}

{% hint style="info" %}
Issuer trust is opt-in and ships with the agent builds that include the DID issuer trust list. It is off until `TRUST_LIST_DIDS_ENABLED=true`. See Issuer trust governance.
{% endhint %}

{% hint style="info" %}
You can call these APIs through the CREDEBL platform (Studio uses this way) or directly on the agent controller. The steps are the same, only the base URL is different.
{% endhint %}

Platform-side endpoints, `kmsBackend` values and migrations are in did:x509 and KMS backend. Agent settings such as `ALLOW_PLAINTEXT_KEY_IMPORT` and `OPENBAO_*` are in [(Optional) Agent](../contribute/setup/optional-agent "relative-link").
