---
layout: default
title: Sourcetypes
nav_order: 6
---

# Sourcetypes

Assign `kaspersky:leef` on the syslog or file monitor input. `package/default/props.conf` describes that sourcetype as "Kaspersky SC events (LEEF)", category "Network & Security", with `pulldown_type = true`.

At index time, `TRANSFORMS-rename` on `kaspersky:leef` runs these transforms in order. Each one rewrites `MetaData:Sourcetype` when its regex matches.

| Order | Transform | Regex | Stored sourcetype |
| --- | --- | --- | --- |
| 1 | `kaspersky_klaud` | `\|KLAUD_` | `kaspersky:klaud` |
| 2 | `kaspersky_klsrv` | `\|KLSRV_` | `kaspersky:klsrv` |
| 3 | `kaspersky_gnrl` | `\|GNRL_` | `kaspersky:gnrl` |
| 4 | `kaspersky_klnag` | `\|KLNAG_` | `kaspersky:klnag` |
| 5 | `kaspersky_klprci` | `\|KLPRCI_` | `kaspersky:klprci` |
| 6 | `kaspersky_klbl` | `\|KLBL_` | `kaspersky:klbl` |

`[kaspersky:leef]` also sets `rename = kaspersky`. That is a search-time rename for events that are still stored as `kaspersky:leef`. The `[kaspersky]` stanza only sets `pulldown_type = false`.

A `[kaspersky:cef]` stanza is in the same file and is fully commented out. It is not active.

## Log types

Names below come from comments in `eventtypes.conf` and from the previous sourcetypes page. The add-on renames on the prefix only. It does not have a props stanza per event identifier.

| Prefix | Name recorded in this repository | Renamed sourcetype |
| --- | --- | --- |
| `GNRL_` | General | `kaspersky:gnrl` |
| `KLAUD_` | Audit | `kaspersky:klaud` |
| `KLNAG_` | Network Agent | `kaspersky:klnag` |
| `KLPRCI_` | Tasks (comment in `eventtypes.conf`). The previous sourcetypes page left this description blank. | `kaspersky:klprci` |
| `KLSRV_` | Server Administration on the previous sourcetypes page. The `eventtypes.conf` comment says "Server". | `kaspersky:klsrv` |
| `KLBL_` | TODO: neither the package nor the previous sourcetypes page names this prefix. | `kaspersky:klbl` |

Event identifiers listed on the previous sourcetypes page, which cited [https://support.kaspersky.com/9323](https://support.kaspersky.com/9323):

- `GNRL_EV_ATTACK_DETECTED`
- `GNRL_EV_DEVCTRL_DEV_PLUGGED`
- `GNRL_EV_DEVCTRL_DEV_UNPLUGGED`
- `GNRL_EV_LICENSE_EXPIRATION`
- `GNRL_EV_OBJECT_BLOCKED`
- `GNRL_EV_OBJECT_DELETED`
- `GNRL_EV_OBJECT_NOTCURED`
- `GNRL_EV_OBJECT_QUARANTINED`
- `GNRL_EV_PASSWD_ARCHIVE_FOUND`
- `GNRL_EV_SUSPICIOUS_OBJECT_FOUND`
- `GNRL_EV_VIRUS_FOUND`
- `KLAUD_EV_OBJECTMODIFY`
- `KLAUD_EV_SERVERCONNECT`
- `KLNAG_EV_DEVICE_ARRIVAL`
- `KLNAG_EV_DEVICE_REMOVE`
- `KLNAG_EV_INV_APP_INSTALLED`
- `KLNAG_EV_INV_APP_UNINSTALLED`
- `KLNAG_EV_PATCH_INSTALLED_SUCCESSFULLY`
- `KLNAG_EV_PATCH_INSTALL_STARTING`
- `KLPRCI_TaskState`
- `KLSRV_EVENT_HOSTS_NEW_DETECTED`
- `KLSRV_EVENT_HOSTS_NOT_VISIBLE`
- `KLSRV_EV_MASTER_SRV_CONNECTED`
- `KLSRV_EV_MASTER_SRV_DISCONNECTED`
- `KLSRV_HOST_MOVED_WITH_RULE_EX`
- `KLSRV_HOST_STATUS_CRITICAL`
- `KLSRV_HOST_STATUS_WARNING`
- `KLSRV_INVISIBLE_HOSTS_REMOVED`
- `KLSRV_RUNTIME_ERROR`
- `KLSRV_UPD_BASES_UPDATED`

The previous page ended the `KLBL` section with a blank heading. TODO: this repository does not list `KLBL` event identifiers.

Event types in this package search for some of these identifiers. They do not search for every name in the list. See [Event types and tags](#event-types-and-tags).

## Timestamp and line breaking

From the `[kaspersky:leef]` stanza:

```conf
TZ = UTC
TIME_FORMAT = %Y-%m-%d %H:%M:%S
TIME_PREFIX = devTime=
MAX_TIMESTAMP_LOOKAHEAD = 19
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\n\r]+)
TRUNCATE = 999999
```

`MAX_TIMESTAMP_LOOKAHEAD` is 19, which is the length of `2020-04-07 12:34:56`.

## Fields on every kaspersky sourcetype

This stanza is the wildcard. The `(?::){0}` prefix is what makes Splunk treat `kaspersky*` as a sourcetype wildcard, so the stanza matches `kaspersky`, `kaspersky:leef`, and the renamed sourcetypes. Where this stanza and a literal sourcetype stanza both set the same key, Splunk keeps the literal stanza. `kaspersky:leef` sets `pulldown_type` to `true`. The wildcard sets `pulldown_type` to `false`. The literal value on `kaspersky:leef` is the one that applies to that sourcetype.

```conf
[(?::){0}kaspersky*]
KV_MODE = none
REPORT-kaspersky_basefields = kaspersky_basefields
EVAL-app = "kl:sc"
EVAL-vendor_product = vendor+" "+dvc_product
EVAL-date = strftime(_time,"%m-%d-%Y")
EVAL-category = coalesce(category,"unknown")
EVAL-user = coalesce(user,"unknown")
EVAL-dvc = coalesce(dvc_name,dvc_ip,dvc_host)
EVAL-dest = coalesce(dest_name,dest_ip,dest_host,dest)
EVAL-src = coalesce(src_name,src_ip,src_host,src)
EVAL-result = lower(result)
LOOKUP-kaspersky_action_to_action = kaspersky_sc_actions vendor_action OUTPUT action
```

`KV_MODE = none` turns off automatic `key=value` extraction.

`kaspersky_basefields` reads the LEEF header:

```conf
[kaspersky_basefields]
REGEX = ^(?<log_format>[^\|]+)\|(?<vendor>[^\|]+)\|(?<dvc_product>[^\|]+)\|(?<product_version>[^\|]+)\|(?<log_type>[^\|]+)\|
```

A sample header in this repository is `LEEF:1.0|KasperskyLab|SecurityCenter|10.2.434|GNRL_EV_ATTACK_DETECTED|`. That line fills `log_format`, `vendor`, `dvc_product`, `product_version`, and `log_type` in that order. `vendor_product` is then `vendor` plus a space plus `dvc_product`. `app` is the literal `kl:sc`.

| Calculated field | Expression in props | Fields this package extracts for it |
| --- | --- | --- |
| `app` | `"kl:sc"` | None. The value is fixed. |
| `vendor_product` | `vendor+" "+dvc_product` | `vendor` and `dvc_product` from `kaspersky_basefields`. |
| `date` | `strftime(_time,"%m-%d-%Y")` | Uses `_time`. |
| `category` | `coalesce(category,"unknown")` | The `kaspersky:gnrl` lookup can write `category` after this eval. Other sourcetypes keep `unknown` unless another app set `category`. |
| `user` | `coalesce(user,"unknown")` | `kaspersky_user` on `kaspersky:gnrl`, and `kaspersky_audit_user` on `kaspersky:klaud`. Otherwise the value is the string `unknown`. |
| `dvc` | `coalesce(dvc_name,dvc_ip,dvc_host)` | No transform writes `dvc_name`, `dvc_ip`, or `dvc_host`. |
| `dest` | `coalesce(dest_name,dest_ip,dest_host,dest)` | `kaspersky_dest` writes `dest_name` and `dest_ip` on the sourcetypes that call it. No transform writes `dest_host`. |
| `src` | `coalesce(src_name,src_ip,src_host,src)` | `kaspersky_audit_srcip` writes `src_ip` on `kaspersky:klaud`. No referenced transform writes `src_name` or `src_host`. |
| `result` | `lower(result)` | No transform writes `result`. |
| `action` | Lookup `kaspersky_sc_actions`, input `vendor_action`, output `action` | `vendor_action` is extracted on `kaspersky:gnrl`, `kaspersky:klaud`, and `kaspersky:klnag`. The lookup is case-insensitive. |

Splunk runs `EVAL-*` before `LOOKUP-*`. The category lookup on `kaspersky:gnrl` therefore runs after `EVAL-category` has already set `unknown`.

## Fields by renamed sourcetype

`[[ipv4]]` in a transform regex is Splunk's IPv4 token.

### kaspersky:gnrl

```conf
REPORT-kaspersky_fields = kaspersky_dest, kaspersky_result, kaspersky_result_signature, kaspersky_virus_signature, kaspersky_result_file
REPORT-kaspersky_device = kaspersky_device_category, kaspersky_device_type, kaspersky_device_id, kaspersky_device_action, kaspersky_device_operation
REPORT-kaspersky_application = kaspersky_application, kaspersky_application_name
REPORT-kaspersky_object_signature = kaspersky_object_signature
REPORT-kaspersky_file = kaspersky_file, kaspersky_result_file, kaspersky_filename
REPORT-kaspersky_user = kaspersky_user
REPORT-kaspersky_decision = kaspersky_decision
EVAL-status = if(result="Allow","success",NULL)
EVAL-url = if(isnull(signature),NULL,"https://threats.kaspersky.com/en/threat/"+signature)
LOOKUP-kaspersky_signature_to_category = kaspersky_sc_categories signature OUTPUT category
```

`EVAL-status` compares `result` to the string `Allow`. No transform writes `result`. The result transforms write `vendor_action`. `EVAL-url` writes a Kaspersky threat URL when `signature` is present. `kaspersky_result_signature`, `kaspersky_virus_signature`, and `kaspersky_object_signature` each write `signature`.

| Transform | Fields |
| --- | --- |
| `kaspersky_dest` | `dest_ip`, `dest_name` |
| `kaspersky_result` | `vendor_action` |
| `kaspersky_result_signature` | `signature` |
| `kaspersky_virus_signature` | `signature` |
| `kaspersky_result_file` | `result_file_path` |
| `kaspersky_device_category` | `device_category` |
| `kaspersky_device_type` | `device_type` |
| `kaspersky_device_id` | `ext_device_info`, `ext_device_type`, `ext_device_vendor`, `ext_device_product`, `ext_device_revision` |
| `kaspersky_device_action` | `vendor_action` |
| `kaspersky_device_operation` | `operation` |
| `kaspersky_application` | `application` |
| `kaspersky_application_name` | `application_name` |
| `kaspersky_object_signature` | `signature` |
| `kaspersky_file` | `file_path` |
| `kaspersky_filename` | `file_name` (`SOURCE_KEY = file_path`) |
| `kaspersky_user` | `user_domain`, `user` |
| `kaspersky_decision` | `decision` |

### kaspersky:klaud

```conf
REPORT-kaspersky_dest = kaspersky_dest
REPORT-kaspersky_audit_srcip = kaspersky_audit_srcip
REPORT-kaspersky_audit_user = kaspersky_audit_user
REPORT-kaspersky_audit_action = kaspersky_audit_action
```

| Transform | Fields |
| --- | --- |
| `kaspersky_dest` | `dest_ip`, `dest_name`. The regex reads `src=`, `identSrc=`, and `identNetBios=`, and stores the last two as `dest_ip` and `dest_name`. |
| `kaspersky_audit_srcip` | `src_ip` |
| `kaspersky_audit_user` | `domain`, `user` |
| `kaspersky_audit_action` | `vendor_action` |

`kaspersky_audit_user` writes `domain` and `user`. `kaspersky_user` on `kaspersky:gnrl` writes `user_domain` and `user`.

### kaspersky:klnag

```conf
REPORT-kaspersky_fields = kaspersky_dest, kaspersky_app_name, kaspersky_app_action
```

| Transform | Fields |
| --- | --- |
| `kaspersky_dest` | `dest_ip`, `dest_name` |
| `kaspersky_app_name` | `dvc_app_name` |
| `kaspersky_app_action` | `vendor_action` |

### kaspersky:klprci

```conf
REPORT-fields = kaspersky_dest, kaspersky_dest_product, kaspersky_task
```

| Transform | Fields |
| --- | --- |
| `kaspersky_dest` | `dest_ip`, `dest_name` |
| `kaspersky_dest_product` | `dest_product_dis_version`, `dest_product`, `dest_product_version` |
| `kaspersky_task` | `task_name`, `task_id`, `task_new_state`, `task_old_state` |

### kaspersky:klsrv and kaspersky:klbl

Both stanzas set `pulldown_type = false` and call `kaspersky_dest` only.

## Extraction stanzas

The stanzas below are the field extractions in `package/default/transforms.conf`, copied from that file. `[[ipv4]]` is Splunk's IPv4 token. Three of these stanzas are not named by any `REPORT-` attribute: `kaspesrky_src`, `kaspersky_url`, and `kaspersky_rule`.

In `kaspersky_result_file`, one alternative is the characters `.r.nResult`. The file does not contain a backslash before `r` or `n` there.

```conf
[kaspesrky_src]
REGEX = src=(?:[^\t]*)\tidentSrc=(?<src_ip>[[ipv4]])\tidentNetBios=(?<src_name>[^\t]*)

[kaspersky_dest]
REGEX = src=(?:[^\t]*)\tidentSrc=(?<dest_ip>[[ipv4]])\tidentNetBios=(?<dest_name>[^\t]*)

[kaspersky_user]
REGEX = (?:(?:User:[\s\t]*)|(?:usrName=))(?:(?<user_domain>[^\\]+)?\\(?<user>[^\t\r\n\s]*))

[kaspersky_app_name]
REGEX = EVC_EV_APPL_NAME=(?<dvc_app_name>.*)

[kaspersky_app_action]
REGEX = (?<vendor_action>has been installed)

[kaspersky_result]
REGEX = Result(?:\\(?:Description|Decision))?:[\t\s]+(?<vendor_action>[^\\:]+)

[kaspersky_result_signature]
REGEX = Result\\Name:[\t\s]+(?<signature>[^\s\t\\]+)

[kaspersky_virus_signature]
REGEX = EVC_EV_VIRUS_NAME=(?<signature>[^\t\r\n\s]*)

[kaspersky_dest_product]
REGEX = EVC_EV_KL_PRODUCT_DISPVER=(?<dest_product_dis_version>[^\t]+)\tEVC_EV_KL_PRODUCT_NAME=(?<dest_product>[^\t]+)\tEVC_EV_KL_PRODUCT_VER=(?<dest_product_version>[^\t]+)


## GNRL_EV_DEVCTRL
[kaspersky_device_category]
REGEX = Device category:[\t\s]+(?<device_category>[\w\s]+)

[kaspersky_device_type]
REGEX = Bus type:[\t\s]+(?<device_type>[\w\s]+)

[kaspersky_device_id]
REGEX = EVC_EV_EXT_DEV_ID\=(?<ext_device_info>(?<ext_device_type>[\w\\]+)&(?<ext_device_vendor>[^\&]+)&(?<ext_device_product>[^\&]+)&(?<ext_device_revision>[^\&]+))&

[kaspersky_device_action]
REGEX = Result\\Verdict:[\t\s]+(?<vendor_action>[^\\]+)

[kaspersky_device_operation]
REGEX = Result\\Operation:[\t\s]+(?<operation>[^\\]+)

[kaspersky_result_file]
REGEX = Result\\File name:[\t\s]+(?<result_file_path>[^\t]+)(?:[\t\s]|(?:.r.nResult))

[kaspersky_file]
REGEX = EVC_EV_FILE_Name\=(?<file_path>[^\t]+)

[kaspersky_filename]
SOURCE_KEY = file_path
REGEX = [\\\/]{1}(?<file_name>[^\\\/\r\n]+)(?:\/\/encrypted)?$

[kaspersky_decision]
REGEX = Decision:[\t\s]+(?<decision>\w*)

### GNRL
[kaspersky_application]
REGEX = Application:[\t\s]+(?<application>[\w\s\.\-]+)

[kaspersky_application_name]
REGEX = Application.Name:[\t\s]+(?<application_name>[\w\s\.\-]+)

[kaspersky_url]
REGEX = url=(?<url>[^\t\s]+)

[kaspersky_rule]
REGEX = EVC_EV_RULE_NAME=(?<rule_name>.*)

# GNRL_EV_OBJECT_DELETED
[kaspersky_object_signature]
REGEX = Result:[\t\s]+(?:Untreated|Deleted|Disinfected|Moved to Quarantine|Blocked):[\t\s]+(?<signature>[\w\s\.\-\:]+)


## PRCI
[kaspersky_task]
REGEX = EVC_EV_TASK_NAME=(?<task_name>[^\t]+)\t+EVC_EV_TASK_ID=(?<task_id>[\d]+)\tEVC_EV_TASK_NEW_STATE=(?<task_new_state>[\d]+)\tEVC_EV_TASK_OLD_STATE=(?<task_old_state>[\d]+)


## AUDIT
[kaspersky_audit_user]
REGEX = (?i)User "(?:(?<domain>[^\\]+)[\\ ])?(?<user>[\w\-]+)"

[kaspersky_audit_srcip]
REGEX = from "(?<src_ip>[[ipv4]])"

[kaspersky_audit_action]
REGEX = (?<vendor_action>has connected to)
```

## Transforms that no props stanza calls

| Stanza | Fields the regex would write | Why nothing calls it |
| --- | --- | --- |
| `kaspesrky_src` | `src_ip`, `src_name` | The stanza name is spelled `kaspesrky_src`. No props key uses that spelling or `kaspersky_src`. |
| `kaspersky_url` | `url` | No `REPORT-` key references `kaspersky_url`. `kaspersky:gnrl` calculates `url` from `signature` instead. |
| `kaspersky_rule` | `rule_name` | No `REPORT-` key references `kaspersky_rule`. |

TODO: the repository does not say whether these three transforms were meant to be referenced.

## Lookups

### kaspersky_sc_actions

`LOOKUP-kaspersky_action_to_action` on the wildcard stanza. `transforms.conf` sets `case_sensitive_match = false`.

| vendor_action | action |
| --- | --- |
| Allow | allowed |
| Allowed | allowed |
| Blocked | blocked |
| Databases are corrupted | unknown |
| Detected | deferred |
| Invalid key file | unknown |
| has connected to | success |
| Password-protected | deferred |
| Untreated | allowed |
| has been installed | install |
| Moved to Quarantine | deferred |
| Deleted | blocked |

### kaspersky_sc_categories

`LOOKUP-kaspersky_signature_to_category` on `kaspersky:gnrl` only. `transforms.conf` sets `case_sensitive_match = false`, `match_type = WILDCARD(signature)`, and `max_matches = 1`. The first matching row in this file is the one that is kept.

| signature | category |
| --- | --- |
| `dos*` | DoS |
| `*scan*` | Scan |
| `*intrusion*` | Intrusion |
| `*adware*` | AdWare |
| `*net-worm*` | Net-Worm |
| `*backdoor*` | Backdoor |
| `*remoteadmin*` | Riskware |
| `*risktool*` | Riskware |
| `*webtoolbar*` | WebToolbar |
| `*downloader*` | Riskware |
| `*trojan-downloader*` | TrojWare |
| `*trojan*` | Trojan |

`*downloader*` is earlier in the file than `*trojan-downloader*` and `*trojan*`.

## Event types and tags

{: .warning }
> Only two event types restrict `sourcetype`. The others match `log_type` in any index the role can search.

Searches as stored in `package/default/eventtypes.conf`:

| Event type | Search | Tags enabled |
| --- | --- | --- |
| `kaspersky_audit_event` | `log_type = "KLAUD_*"` | None |
| `kaspersky_authentication_successfull` | `sourcetype="kaspersky:klaud" log_type="KLAUD_EV_SERVERCONNECT"` | `authentication` |
| `kaspersky_configuration_change` | `sourcetype="kaspersky:klaud" log_type="KLAUD_EV_OBJECTMODIFY"` | `change`, `audit` |
| `kaspersky_general_event` | `log_type="GNRL_*"` | None |
| `kaspersky_external_device` | `log_type = "GNRL_EV_DEVCTRL_DEV_PLUGGED" OR log_type = "GNRL_EV_DEVCTRL_DEV_UNPLUGGED"` | `change`, `endpoint` |
| `kaspersky_threat_malware` | `log_type = "GNRL_EV_OBJECT_*" OR log_type = "GNRL_EV_SUSPICIOUS_OBJECT_FOUND" OR log_type = "GNRL_EV_VIRUS_*"` | `malware`, `attack` |
| `kaspersky_threat_attack` | `log_type = "GNRL_EV_ATTACK_*"` | `malware`, `attack` |
| `kaspersky_server_event` | `log_type = "KLSRV_*"` | None |
| `kaspersky_server_error` | `log_type = "KLSRV_RUNTIME_ERROR"` | None |
| `kaspersky_nag_event` | `log_type = "KLNAG_*"` | None |
| `kaspersky_prci_event` | `log_type = "KLPRCI_*"` | `malware`, `operations` |

The stanza name `kaspersky_authentication_successfull` is spelled that way in `eventtypes.conf` and in `tags.conf`. The search matches `KLAUD_EV_SERVERCONNECT`. It does not test a success field. `kaspersky_audit_action` can set `vendor_action` to `has connected to`, and the action lookup maps that value to `success`, on events that contain that phrase.

## CIM mappings

`package/app.manifest` lists these `commonInformationModels` entries. The knowledge objects do not declare a CIM version themselves.

| Model | Version range in `app.manifest` | Tags in this repository |
| --- | --- | --- |
| Authentication | `>=4.0.0,<=4.15.0` | `authentication` on `kaspersky_authentication_successfull` |
| Change | `>=4.12.0,<=4.15.0` | `change` on `kaspersky_configuration_change` and `kaspersky_external_device` |
| Change Analysis | `>=4.0.0,<=4.15.0` | TODO: no event type or tag in this repository is named for Change Analysis |
| Malware | `>=4.0.0,<=4.15.0` | `malware` on `kaspersky_threat_malware`, `kaspersky_threat_attack`, and `kaspersky_prci_event` |

Tags set here that `app.manifest` does not list as a model:

| Tag | Event types | What the repository says the tag is for |
| --- | --- | --- |
| `attack` | `kaspersky_threat_malware`, `kaspersky_threat_attack` | TODO: no model name |
| `audit` | `kaspersky_configuration_change` | TODO: no model name |
| `endpoint` | `kaspersky_external_device` | TODO: no model name. Endpoint is not a `commonInformationModels` entry. |
| `operations` | `kaspersky_prci_event` | TODO: no model name |

Those manifest bounds stop at 4.15.0. `.splunkbase` lists CIM 4.x and 5.x. The Splunkbase 1.0.1 release lists CIM 5.x and 4.x. See [Requirements](requirements.html).

## Samples

`samples/` is not installed with the add-on. `eventgen.conf` was removed on 25 April 2022.

| File | Contents |
| --- | --- |
| `samples/GNRL_EV_ATTACK_DETECTED.sample` | One LEEF 1.0 line: `KasperskyLab`, `SecurityCenter`, version `10.2.434`, event `GNRL_EV_ATTACK_DETECTED`. `devTime`, host, and IP are the placeholders `##TIMESTAMP##`, `##SRC_NAME##`, and `##SRC_IP##`. |
| `samples/GNRL_EV_PASSWD_ARCHIVE_FOUND.sample` | One LEEF 1.0 line for `GNRL_EV_PASSWD_ARCHIVE_FOUND`, with the same kind of placeholders. `EVC_EV_FILE_Name` is `C:\excel_file.xlsx`. |
| `samples/GNRL_EV_DEVCTRL_DEV_PLUGGED.sample` | Empty. |
| `samples/kaspersky_device.info` | Two lines, `EP01,10.0.0.1` and `EP02,10.0.0.2`. No props stanza, transform, or lookup references this file. |

TODO: the repository does not say what `samples/kaspersky_device.info` is an input for.
