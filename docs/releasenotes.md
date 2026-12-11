---
layout: default
title: Release Notes
nav_order: 2
---

# Release Notes

Versions below are the add-on versions recorded in this repository. The Splunkbase release API for [app 4656](https://splunkbase.splunk.com/app/4656/), read on 10 December 2026, returns three releases: 0.1.4, 1.0.0, and 1.0.1. The 0.1.4 release notes on Splunkbase are the four bullets in that section. The 1.0.0 and 1.0.1 release notes on Splunkbase are empty.

Knowledge objects live under `package/default/`.

## v1.0.1 - 17 September 2025

- `package/default/app.conf` and `package/app.manifest` set the version to 1.0.1. The launcher version and the `[id]` version are both 1.0.1.
- The `[author=...]` name in `app.conf` changed from Diogo Silva to Homeostase. The email changed from `diogo.silva@homeostase.pt` to `splunkbase@homeostase.pt`. Company stayed Homeostase.
- `app.manifest` author name and email changed the same way. Company stayed Homeostase.
- The "Last updated" comment in `app.conf` was set to 2025-09-17.
- Props, transforms, event types, tags, and lookups were not changed.
- Icon files under `resources/appIcon/` were removed. `package/static/appIcon.png` and `package/static/appIcon_2x.png` stayed.

Splunkbase published release 1.0.1 at 10:52 UTC that day. The version commit in this repository is earlier the same morning.

## v1.0.0 - 14 November 2024

- `package/app.manifest` and the launcher version in `app.conf` changed from 0.1.4 to 1.0.0.
- Author email and company changed from `diogo.silva@devbusters.com` / Devbusters to `diogo.silva@homeostase.pt` / Homeostase. The author name in that commit stayed Diogo Silva.
- `app.conf` gained an `[id]` stanza: `name = TA-kaspersky`, `version = 1.0.0`.
- `.splunkbase` was added: Splunkbase id 4656, Splunk 8.1, 8.2, 9.0, 9.1, 9.2, 9.3, and CIM 4.x, 5.x. That file is unchanged since this commit. The Splunk list on the published 1.0.0 release is different. See [Requirements](requirements.html).
- `package/metadata/default.meta` write access changed from `admin, power` to `sc_admin, admin, power`.
- Comment dates on props, transforms, event types, and tags were set to 2024-11-14. The settings in those files were not changed in this version.

Splunkbase published release 1.0.0 on 14 November 2024. Its stored release notes are empty.

## v0.1.4 - April 2020

Text written in the release notes on 10 April 2020, and stored on the Splunkbase 0.1.4 release:

- App compatibility changed to starting from 7.1.0 due to app.manifest version and Splunk Cloud compatibility
- Improved CIM Change datamodel coverage
- Improved CIM Malware datamodel coverage
- Added missing extractions of signature field for several sourcetypes

Commits later that day, while `app.conf` stayed at 0.1.4:

- `platformRequirements.splunk.Enterprise` changed from `>=7.1.0,<=8.0.3` to `>=7.0.0`.
- Event type `kaspersky_prci_event` was added for `log_type = "KLPRCI_*"`, with tags `malware` and `operations`.
- On `kaspersky:gnrl`, `EVAL-kb_url` was renamed to `EVAL-url`. The value is still `https://threats.kaspersky.com/en/threat/` plus `signature` when `signature` is present.
- Some `REPORT-` keys on `kaspersky:gnrl` and `kaspersky:klnag` were renamed. The transform names they call stayed the same.
- `package/README` gained the Kaspersky Security Center syslog link `https://help.kaspersky.com/KSC/EventExport/en-US/140022.htm`.

Further commits while the version stayed 0.1.4:

- 14 January 2021: `eventgen.conf` and the files now under `samples/` were added inside the app.
- 24–25 April 2022: the app moved to `package/`. `eventgen.conf` was removed. The sample files moved to `samples/`, outside the package.

## v0.1.3 - October 2019

- Fixed event timezone detection. LEEF writes the timestamp in UTC. This add-on did not set a timezone in props, so Splunk used the system default. Events showed in the future on systems west of UTC and in the past on systems east of UTC.

`package/default/props.conf` now sets `TZ = UTC` on `kaspersky:leef`. See [Troubleshooting](troubleshooting.html#the-timestamp-in-the-data-is-wrong).

## v0.1.2 - September 2019

- Small fixes
- Improvements on some extractions

## v0.1.0 - August 2019

- Public release to Splunkbase

The repository's release notes have no v0.1.1 section.
