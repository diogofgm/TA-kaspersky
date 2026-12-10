---
layout: default
title: Home
nav_order: 1
---

# Kaspersky Add-on for Splunk

This site describes **TA-kaspersky** version **1.0.1**, the Kaspersky Add-on for Splunk.

The add-on parses Kaspersky Security Center events in LEEF format. On the input, set the sourcetype to `kaspersky:leef`. At index time the add-on reads `devTime` as UTC and renames the sourcetype when the event contains one of `GNRL_`, `KLAUD_`, `KLNAG_`, `KLPRCI_`, `KLSRV_`, or `KLBL_`. At search time it extracts fields, fills `action` and `category` from lookups, assigns event types, and sets CIM tags.

The package ships no inputs, no setup view, and no dashboards. `app.conf` sets `is_visible` to `0` and `is_configured` to `0`, so the add-on stays out of the Apps menu.

The Splunkbase listing is [app 4656](https://splunkbase.splunk.com/app/4656/). The public default release is 1.0.1, published on 17 September 2025. `package/app.manifest` and `package/default/app.conf` are also version 1.0.1.

`package/app.manifest` still sets `releaseNotes.uri` to `https://ta-kaspersky.readthedocs.io/en/latest/releasenotes.html`. `package/README` still links to `http://ta-kaspersky.readthedocs.org`. TODO: those package files were left unchanged. Updating them to this site is a package edit.

- [Release notes](releasenotes.html)
- [Requirements](requirements.html)
- [Installation](installation.html)
- [Configuration](configuration.html)
- [Sourcetypes](sourcetypes.html)
- [Troubleshooting](troubleshooting.html)
- [Support](support.html)
