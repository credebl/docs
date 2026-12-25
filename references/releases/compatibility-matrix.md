---
description: Which Platform, Agent controller and Studio versions work together
---

# Compatibility matrix

Platform, Agent controller and Studio are released from different repositories, and their version numbers do not always match. Use this table to pick versions that work together.

## Supported combinations

| Platform | Released         | Agent controller | Agent image (`AFJ_VERSION`)               | Studio   |
| -------- | ---------------- | ---------------- | ----------------------------------------- | -------- |
| `v2.3.3` | 25 December 2026 | `v2.3.4`         | `ghcr.io/credebl/credo-controller:v2.3.4` | `v2.3.1` |
| `v2.3.2` | 25 December 2026 | `v2.3.4`         | `ghcr.io/credebl/credo-controller:v2.3.4` | `v2.3.1` |
| `v2.3.1` | 2 December 2026  | `v2.3.4`         | `ghcr.io/credebl/credo-controller:v2.3.4` | `v2.3.1` |
| `v2.3.0` | 23 November 2026 | `v2.3.3`         | `ghcr.io/credebl/credo-controller:v2.3.3` | `v2.3.0` |
| `v2.2.1` | 11 November 2026 | `v2.2.1`         | `ghcr.io/credebl/credo-controller:v2.2.1` | `v2.2.0` |
| `v2.2.0` | 13 May 2026      | `v2.2.0`         | `ghcr.io/credebl/credo-controller:v2.2.0` | `v2.2.0` |
| `v2.1.3` | 13 November 2025 | `v2.1.3`         | `ghcr.io/credebl/credo-controller:v2.1.3` | `v2.1.3` |
| `v2.1.2` | 23 October 2025  | `v2.1.2`         | `ghcr.io/credebl/credo-controller:v2.1.2` | `v2.1.2` |
| `v2.1.1` | 15 October 2025  | `v2.1.1`         | `ghcr.io/credebl/credo-controller:v2.1.1` | `v2.1.1` |
| `v2.1.0` | 9 September 2025 | `v2.1.0`         | `ghcr.io/credebl/credo-controller:v2.1.0` | `v2.1.0` |

Use the latest release, `v2.3.3`, for new deployments.

{% hint style="warning" %}
Upgrade to `v2.3.3` if you run an earlier release. `v2.3.2` and `v2.3.3` include security fixes: see [GHSA-mp2x-9h35-8px6](https://github.com/credebl/platform/security/advisories/GHSA-mp2x-9h35-8px6) and [GHSA-3rmc-wqmf-w379](https://github.com/credebl/platform/security/advisories/GHSA-3rmc-wqmf-w379). If you use push notifications, `v2.3.3` also requires a mediator that sends a token: read the [v2.3.3 release notes](https://github.com/credebl/platform/releases/tag/v2.3.3) first.
{% endhint %}

## Rules to follow

* **Pin the agent image.** Set `AFJ_VERSION` to the exact tag in the table. Do not use `latest`.
* **Do not mix lines.** For example, do not run platform `v2.3.x` with agent controller `v2.2.1`.
* **Schema file server.** From `v2.3.1`, use `ghcr.io/ayanworks/schema-file-server:v2.0.0` and set `JWT_TOKEN_SECRET` for it.
* **Image name.** The agent image is still called `credo-controller`, although the project is now called Agent controller.

## How to check what you are running

* **Platform:** the image tag of your platform services, for example `ghcr.io/credebl/api-gateway:v2.3.3`.
* **Agent controller:** the tag in `AFJ_VERSION`, or `docker inspect` on the running agent container.
* **Studio:** the image tag of your Studio deployment.

## Upgrade path

Upgrade in order, and read the notes for each release on the way:

```
v2.1.x → v2.2.0 → v2.2.1 → v2.3.0 → v2.3.1 → v2.3.2 → v2.3.3
```

* From `v2.2.0` you can go straight to `v2.3.0`. Apply the `v2.2.1` steps repeated on the [v2.3.0 page](https://docs.credebl.id/docs/references/releases/v.2.3.0).
* Notes for `v2.3.2` and `v2.3.3` are on GitHub: [v2.3.2](https://github.com/credebl/platform/releases/tag/v2.3.2) and [v2.3.3](https://github.com/credebl/platform/releases/tag/v2.3.3).
