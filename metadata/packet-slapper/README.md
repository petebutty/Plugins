[Back to All Plugins](../../README.md)

# Packet Slapper

**Version:** `2.4.0` | **Author:** write-erase | **Last Updated:** Dec 01 2026, 21:03 UTC

Runs scheduled or on-demand Ookla speedtests through Dispatcharr's own network connection, with alerts and optional Discord posts and Prometheus metrics.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](https://spdx.org/licenses/MIT.html) [![Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/write-erase/packet-slapper)

![Dispatcharr min](https://img.shields.io/badge/Dispatcharr_min-0.34.0-brightgreen?style=flat-square)

## Downloads

### Latest Release

- **Download:** [`packet-slapper-latest.zip`](https://github.com/petebutty/Plugins/releases/download/packet-slapper-2.4.0/packet-slapper-2.4.0.zip)
- **Built:** Dec 11 2026, 16:33 UTC
- **Source Commit:** [`3eedb1a`](https://github.com/petebutty/Plugins/commit/3eedb1ad54a487ab7dc8e422791354d5135800c0)

**Checksums:**
```
MD5:    a060da45e81d2c8b6d219bcc7c23dfe6
SHA256: cac7305e832a73dcb5bacf31021a6311a5a9a98e6f72fd1d0375ff0f234d47ae
```

### All Versions

| Version | Download | Built | Commit | MD5 | SHA256 |
|---------|----------|-------|--------|-----|--------|
| `2.4.0` | [Download](https://github.com/petebutty/Plugins/releases/download/packet-slapper-2.4.0/packet-slapper-2.4.0.zip) | Dec 11 2026, 16:33 UTC | [`3eedb1a`](https://github.com/petebutty/Plugins/commit/3eedb1ad54a487ab7dc8e422791354d5135800c0) | a060da45e81d2c8b6d219bcc7c23dfe6 | cac7305e832a73dcb5bacf31021a6311a5a9a98e6f72fd1d0375ff0f234d47ae |

---

**Source:** [Browse Plugin](https://github.com/petebutty/Plugins/tree/main/plugins/packet-slapper)

**Metadata:** [View full manifest](./manifest.json)

---

## Plugin README

# packet-slapper
Packet Slapper runs an official Ookla speedtest directly from inside Dispatcharr, so it measures whatever network path Dispatcharr itself uses, VPN included, without needing a separate container or docker socket.

Run it on demand or on a schedule. Click Run Now for a one-off test, or turn on the scheduler. Scheduled runs skip themselves automatically if anyone's watching live TV, VOD, or catch-up, since a speedtest eats real bandwidth.

Results show right in Dispatcharr, no external service required. You get download, upload, latency, jitter, packet loss, and which server it hit. Add a Discord webhook if you want, and every result also posts there, either as a plain text message or a colored embed card.

A few extras, too. You can pin tests to one specific Ookla server ID so results stay comparable over time, pick your display timezone from a dropdown, and use Check Active Streams or Scheduler Status any time to see what the plugin is doing right now and when the next run is due.
