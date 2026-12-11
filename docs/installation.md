---
layout: default
title: Installation
nav_order: 4
---

# Installation

## Install the Kaspersky Add-on for Splunk

- Get the Kaspersky Add-on for Splunk by downloading it from [Splunkbase](https://splunkbase.splunk.com/app/4656/) or browsing to it using the app browser within Splunk Web.
- Determine where and how to install this add-on in your deployment, using the tables on this page.
- Perform any prerequisite steps before installing, if required and specified in the tables below.
- Complete your installation.

Version 1.0.1 of `package/` contains:

- `app.manifest`
- `README`
- `LICENSE`
- `default/app.conf`
- `default/props.conf`
- `default/transforms.conf`
- `default/eventtypes.conf`
- `default/tags.conf`
- `lookups/kaspersky_sc_actions.csv`
- `lookups/kaspersky_sc_categories.csv`
- `metadata/default.meta`
- `static/appIcon.png`
- `static/appIcon_2x.png`

There is no `bin/` directory, no `inputs.conf`, and no setup page. `eventgen.conf` was removed from the package on 25 April 2022. Sample files live in `samples/` in this repository and are not part of the add-on.

`app.conf` sets `is_configured` to `0` and `is_visible` to `0`. After installation the add-on does not appear in the Apps menu. Search-time knowledge still applies. The launcher label is "Kaspersky Add-on for Splunk". `[package]` sets `id` to `TA-kaspersky` and `check_for_updates` to `1`. `[id]` sets `name` to `TA-kaspersky` and `version` to `1.0.1`.

`app.manifest` sets `supportedDeployments` and `targetWorkloads` to `*`.

## Where the settings run

`TZ`, `TIME_PREFIX`, `TIME_FORMAT`, `MAX_TIMESTAMP_LOOKAHEAD`, `SHOULD_LINEMERGE`, `LINE_BREAKER`, `TRUNCATE`, and `TRANSFORMS-rename` run when Splunk parses events. That happens on an indexer, or on a heavy forwarder that parses before the indexers. The input sourcetype for those settings is `kaspersky:leef`.

`REPORT-*` extractions, `EVAL-*` fields, lookups, `rename = kaspersky`, event types, and tags run at search time, on the search head.

## Distributed deployments

Reference the tables below to determine where and how to install this add-on in a distributed deployment of Splunk Enterprise or any deployment for which you are using forwarders to get your data in. Depending on your environment, your preferences, and the requirements of the add-on, you may need to install the add-on in multiple places.

### Where to install this add-on

Unless otherwise noted, all supported add-ons can be safely installed to all tiers of a distributed Splunk platform deployment. See [Where to install Splunk add-ons](https://docs.splunk.com/Documentation/AddOns/released/Overview/Wheretoinstall) in Splunk Add-ons for more information.

This table provides a reference for installing this specific add-on to a distributed deployment of Splunk Enterprise.

| Splunk platform component | Supported | Required | Comments |
| ------------------------- | --------- | -------- | -------- |
| Search Heads | Yes | Yes | Install this add-on on all search heads. The package contains the search-time extractions, lookups, event types, and tags. |
| Indexers | Yes | Optional | Required for index-time operations (timestamp, line breaking, and sourcetype renaming) when syslog or the monitored file is parsed here. |
| Heavy Forwarders | Yes | Optional | Required for those same index-time operations when syslog or the monitored file is parsed here. Search-time settings still belong on the search heads. |
| Universal Forwarders | No | No | This add-on defines no inputs. A universal forwarder does not apply these `props.conf` settings. |

The Sphinx installation page listed universal forwarders as supported and optional, and left the comment blank. The package has no universal-forwarder input.

### Distributed deployment compatibility

This table provides a quick reference for the compatibility of this add-on with Splunk distributed deployment features.

| Distributed deployment feature | Supported | Comments |
| ------------------------------ | --------- | -------- |
| Search Head Clusters | Yes | You can install this add-on on a search head cluster for all search-time functionality. |
| Indexer Clusters | Yes | Install on the cluster when the indexers parse `kaspersky:leef` events. |
| Deployment Server | Yes | Supported for deploying via Deployment server. |

## Installation walkthroughs

The Splunk Add-ons manual includes an [Installing add-ons](https://docs.splunk.com/Documentation/AddOns/released/Overview/Installingadd-ons) guide that helps you successfully install any add-on to your Splunk platform.
For a walkthrough of the installation procedure, follow the link that matches your deployment scenario:

- [Single-instance Splunk Enterprise](https://docs.splunk.com/Documentation/AddOns/released/Overview/Singleserverinstall)
- [Distributed Splunk Enterprise](https://docs.splunk.com/Documentation/AddOns/released/Overview/Distributedinstall)
- [Splunk Cloud](https://docs.splunk.com/Documentation/AddOns/released/Overview/SplunkCloudinstall)

On a single instance, that one Splunk instance both parses and searches, so install the add-on there.

## Knowledge object scope

`metadata/default.meta` exports `props`, `transforms`, `eventtypes`, and `lookups` to `system`. Extractions, event types, and the two lookups are visible outside the app.

The default stanza grants read to all roles and write to `sc_admin`, `admin`, and `power`. The `viewstates` stanza grants read and write to all roles.
