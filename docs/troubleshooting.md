---
layout: default
title: Troubleshooting
nav_order: 7
---

# Troubleshooting

## The timestamp in the data is wrong

Kaspersky LEEF writes the timestamp in UTC. In add-on versions 0.1.2 and earlier the timezone was not set in props, so Splunk assumed the system default. Events showed in the future on systems west of UTC and in the past on systems east of UTC.

`package/default/props.conf` now sets these values on sourcetype `kaspersky:leef`:

```conf
TZ = UTC
TIME_FORMAT = %Y-%m-%d %H:%M:%S
TIME_PREFIX = devTime=
MAX_TIMESTAMP_LOOKAHEAD = 19
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\n\r]+)
TRUNCATE = 999999
```

Those settings run on the Splunk instance that parses the events (an indexer or a heavy forwarder). The raw event needs `devTime=` followed by 19 characters of the form `2020-04-07 12:34:56`. A timestamp split across lines is not joined.

The samples in this repository use the placeholder `devTime=##TIMESTAMP##` and also carry `devTimeFormat=yyyy-MM-dd HH:mm:ss`. The props stanza does not read `devTimeFormat`.

## Events stay on sourcetype kaspersky:leef

The index-time rename looks for `|GNRL_`, `|KLAUD_`, `|KLNAG_`, `|KLPRCI_`, `|KLSRV_`, or `|KLBL_` in the event. An event with none of those prefixes stays `kaspersky:leef`. At search time that sourcetype is also visible as `kaspersky`, because `[kaspersky:leef]` sets `rename = kaspersky`.

The rename transforms run only when the event is parsed as `kaspersky:leef` on an indexer or heavy forwarder that has this add-on installed.

## Fields are empty

Extractions run at search time. Install the add-on on the search heads. The wildcard stanza sets `KV_MODE = none`, so Splunk does not auto-extract `key=value` pairs. Only the `REPORT-` transforms and `EVAL-` lines on the [Sourcetypes](sourcetypes.html) page fill fields.

`user` becomes the string `unknown` when no transform wrote `user`. `category` becomes the string `unknown` when the signature lookup does not replace it. `dvc` is `coalesce(dvc_name,dvc_ip,dvc_host)`, and no transform in this package writes those three fields.

`kaspersky_filename` reads `SOURCE_KEY = file_path`. `file_path` comes from `kaspersky_file`, which is listed in the same `REPORT-kaspersky_file` attribute on `kaspersky:gnrl`.

## status and result

`EVAL-result = lower(result)` and `EVAL-status = if(result="Allow","success",NULL)` both read a field named `result`. No transform in this package writes `result`. The result transforms write `vendor_action`. The action lookup also reads `vendor_action`.

## A CIM data model is empty for these events

The Splunk CIM app has to be installed for the data models to exist. This add-on does not include it.

| Tag this add-on sets | Event types that set it | Model named in `app.manifest` |
| --- | --- | --- |
| `authentication` | `kaspersky_authentication_successfull` | Authentication |
| `change` | `kaspersky_configuration_change`, `kaspersky_external_device` | Change |
| `malware` | `kaspersky_threat_malware`, `kaspersky_threat_attack`, `kaspersky_prci_event` | Malware |

`app.manifest` also names Change Analysis. TODO: no event type sets a tag that this repository identifies as Change Analysis. The `change` tag is the closest setting, and the file does not say that it fills that model.

`kaspersky_prci_event` matches every `KLPRCI_*` log type and sets `malware`. A task event with that prefix is tagged `malware` whether or not the event describes malware.

The manifest bounds for these models stop at CIM 4.15.0. `.splunkbase` and the Splunkbase 1.0.1 release also list CIM 5.x. See [Requirements](requirements.html).

## Event types match events that are not Kaspersky events

Only `kaspersky_authentication_successfull` and `kaspersky_configuration_change` include `sourcetype="kaspersky:klaud"` in the search. The other event types search `log_type` alone. A matching `log_type` in any index the role can read gets that event type and its tags.

## The add-on does not appear in the Apps menu

`app.conf` sets `is_visible` to `0`. That is the shipped setting. The add-on has no dashboards or setup view to open.

## CEF events

A `[kaspersky:cef]` stanza is present in `props.conf`. Every line of it is commented out, including `disabled = true`. Splunk does not load that stanza. This add-on does not assign a CEF sourcetype.

## Kaspersky documentation

Event export, from `package/README`: [https://help.kaspersky.com/KSC/EventExport/en-US/140022.htm](https://help.kaspersky.com/KSC/EventExport/en-US/140022.htm)

The previous sourcetypes page pointed at [https://support.kaspersky.com/9323](https://support.kaspersky.com/9323) for the event-identifier list. TODO: this repository does not include that page's text, and it does not say which product version that article describes.
