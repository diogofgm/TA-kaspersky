---
layout: default
title: Configuration
nav_order: 5
---

# Configuration

The add-on has no setup view and no `inputs.conf`. `app.conf` sets `is_configured` to `0`. Nothing in `default/` chooses an index or opens a port. The steps below are the ones written in `package/README`.

## Splunk

- Configure a new index (for example `epav`) for the new logs.

### Receiving syslog on Splunk

{: .important }
> It's recommended to use a separate and dedicated syslog solution (e.g. rsyslog, syslog-ng, etc).

- Configure a new UDP port (for example 514) pointing to the new index using the `kaspersky:leef` sourcetype.

`[kaspersky:leef]` is the stanza that sets the timestamp, the line breaker, and the index-time sourcetype rename. A different sourcetype does not get those settings. Field names, event types, and tags are listed on the [Sourcetypes](sourcetypes.html) page.

### Monitoring log files

- Configure a new file monitor input pointing to the new index using the `kaspersky:leef` sourcetype.

## Kaspersky Security Center

- Configure syslog outputs.

`package/README` points at the Kaspersky event-export page [https://help.kaspersky.com/KSC/EventExport/en-US/140022.htm](https://help.kaspersky.com/KSC/EventExport/en-US/140022.htm). That URL redirects to `https://support.kaspersky.com/KSC/EventExport/en-US/140022.htm`.

TODO: this repository does not include the Security Center clicks or the export format beyond LEEF and the `devTime` field the props stanza reads. Samples under `samples/` use a LEEF 1.0 header. One of those files is empty. See [Samples](sourcetypes.html#samples).
