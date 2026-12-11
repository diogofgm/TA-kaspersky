---
layout: default
title: Requirements
nav_order: 3
---

# Requirements

The repository records more than one Splunk range, more than one CIM range, and two Kaspersky Security Center ranges. Each row below is copied from that source. TODO: this repository does not say which row is the range to publish or to test.

The add-on does not include the Splunk CIM app. CIM data models use the tags this add-on sets. See [CIM mappings](sourcetypes.html#cim-mappings).

## Splunk

| Source | What it says |
| --- | --- |
| `.splunkbase` `SPLUNKBASE_SPLUNK_VERSION` | 8.1, 8.2, 9.0, 9.1, 9.2, 9.3 |
| `package/app.manifest` `platformRequirements.splunk.Enterprise` | `>=7.0.0` |
| `package/README` | Splunk 7.1 or newer |
| Release notes for v0.1.4, including the text stored on the Splunkbase 0.1.4 release | Compatibility starting from 7.1.0 |
| Earlier requirements page in this repository | Splunk 7.0 or newer |
| Splunkbase release API for app 4656, read on 10 December 2026, for releases 0.1.4, 1.0.0, and 1.0.1 | 9.0, 9.1, 9.2, 9.3, 9.4 |

On 10 April 2020, after the v0.1.4 release notes were written, `platformRequirements` in `app.manifest` changed from `>=7.1.0,<=8.0.3` to `>=7.0.0`. The current manifest has no upper bound. The v0.1.4 notes still say 7.1.0.

`.splunkbase` was added on 14 November 2024 and still lists 8.1, 8.2, 9.0, 9.1, 9.2, and 9.3. The Splunkbase release API for the 1.0.0 and 1.0.1 releases lists 9.0, 9.1, 9.2, 9.3, and 9.4.

The same API reports `cloud_compatible: true` for releases 0.1.4, 1.0.0, and 1.0.1. `app.manifest` sets `supportedDeployments` and `targetWorkloads` to `*`. TODO: the repository does not name a Splunk Cloud version.

## CIM

| Source | What it says |
| --- | --- |
| `.splunkbase` `SPLUNKBASE_SPLUNK_CIM_VERSION` | 4.x, 5.x |
| Splunkbase release API, 0.1.4 | 4.x |
| Splunkbase release API, 1.0.0 and 1.0.1 | 5.x, 4.x |
| `package/app.manifest` `commonInformationModels` | Every listed model stops at 4.15.0 |

| Model in `app.manifest` | Version range |
| --- | --- |
| Authentication | `>=4.0.0,<=4.15.0` |
| Change Analysis | `>=4.0.0,<=4.15.0` |
| Change | `>=4.12.0,<=4.15.0` |
| Malware | `>=4.0.0,<=4.15.0` |

Those manifest bounds are CIM 4.x. `.splunkbase` and the Splunkbase 1.0.1 release also list CIM 5.x. The 1.0.0 and 1.0.1 commits did not change `commonInformationModels`.

## Kaspersky Security Center

| Source | What it says |
| --- | --- |
| `package/README` | Kaspersky Security Center 8 or newer |
| Earlier requirements page in this repository | Kaspersky Security Center 10 or newer |

TODO: neither `.splunkbase` nor `app.manifest` states a Kaspersky Security Center version. The two written requirements disagree.
