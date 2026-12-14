# Slack EI
### Local-First Slack Export, Backup & Offline Archive Workbench
**Own, audit, and migrate your entire Slack history — 100% locally.**  
Archive public & private channels, 1:1 & group DMs, thread replies, external user profiles, and private attachments into an open **SQLite + raw JSON** archive with a built-in native offline reader.

[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-5b3ba6?style=flat-square)](https://www.slackei.com)
[![Local-First](https://img.shields.io/badge/Privacy-100%25%20Local--First-059669?style=flat-square)](#local-first-security)
[![Storage](https://img.shields.io/badge/Storage-SQLite%20%2B%20Raw%20JSON-0284c7?style=flat-square)](#open-dual-storage-architecture)
[![Website](https://img.shields.io/badge/Website-Visit%20Product%20Site-18181b?style=flat-square)](https://www.slackei.com)

---
## Why Slack EI?
Teams migrating off Slack, downgrading plans, or building compliance-ready retention archives consistently run into the same roadblocks:
- **Standard Slack Exports are incomplete** — private channels, 1:1 direct messages, and group DMs are excluded unless you pay for Business+ or Enterprise Grid, and exported file URLs expire over time.
- **Third-party cloud exporters create security risk** — uploading OAuth tokens and sensitive internal conversations to an external SaaS server is a non-starter for legal and security teams.
- **Raw JSON dumps are unreadable** — thousands of nested JSON files with opaque user IDs (`U049...`) and detached threads are painful to search, verify, or audit offline.
**Slack EI solves all three on your own machine.** It connects directly from your desktop to the Slack Web API using read-only scopes — zero cloud relay, zero vendor lock-in.
  
| Capability | Slack Standard Export | Cloud SaaS Exporters | **Slack EI (Desktop)** |
| :--- | :---: | :---: | :---: |
| Public & Archived Channels | Yes | Yes | **Yes** |
| Private Channels, 1:1 DMs & Group DMs | Business+ / Grid only | Partial | **Full support** |
| Private Attachments & Images Saved Locally | Expiring URLs | Vendor cloud | **Downloaded locally** |
| Data Never Leaves Your Machine | Manual zip | No (3rd-party server) | **100% local desktop app** |
| Built-in Offline Reader & Search | Raw JSON only | Paid web portal | **3-pane reader + `⌘K`** |
| External & Deactivated User Resolution | Raw user IDs | Partial | **Auto-enriched profiles** |
| Raw JSON Audit Payload Inspector | Manual editor | No | **1-click per message** |
| Pricing Model | Plan upgrade | Recurring per-seat | **Free tier + One-time buyout** |
---
