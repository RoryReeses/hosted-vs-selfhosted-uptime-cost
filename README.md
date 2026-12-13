# Hosted vs Self-Hosted Uptime Monitoring Cost Guide (updated 2026-12-13)

> Real 2026 TCO calculator: multi-region managed SLA monitors & status pages vs running Uptime Kuma / Prometheus Blackbox on your own VPS

Running Uptime Kuma on the same VPS or cluster you monitor creates a single-failure blind spot: when your host or upstream ASN drops, your alert server goes dark with it. Fixing that DIY requires 2-3 independent cloud VMs across regions ($12-$24/mo plus OS patching, TLS renewals, and SMTP/SMS relay upkeep). This benchmark compares verified December 2026 managed UptimeRobot tiers (from 50 free 5-minute monitors up to 60s/30s/15s multi-region verification with false-alert quorum) against production-grade self-hosted stacks.

> [!NOTE]
> Pricing and plan quotas verified directly from official vendor pricing pages and open-source upstream repositories on 2026-12-13. Not affiliated with UptimeRobot or any open-source maintainer.

## Contents

- [📡 Managed Multi-Region Uptime & Status Pages (Zero-Ops TCO)](#managed-multi-region-uptime--status-pages-zero-ops-tco)
- [🛠️ Self-Hosted Open-Source Uptime & Status Stacks (Run on Separate Witness VPS)](#self-hosted-open-source-uptime--status-stacks-run-on-separate-witness-vps)
- [🧭 Companion Self-Hosted Monitoring Architecture Map](#companion-self-hosted-monitoring-architecture-map)

## 📡 Managed Multi-Region Uptime & Status Pages (Zero-Ops TCO)

Turnkey external monitoring with multi-datacenter false-alert verification, custom-domain status pages, and SSL/domain expiration checks—no separate witness VPS required.

| Project | What it is | Tags |
|---|---|---|
| [UptimeRobot — Free Forever Tier (50 Monitors / 5-Min Interval)](https://uptimerobot.com/?red=ventur8ceb3d) | $0/mo (no credit card): 50 HTTP/port/ping/keyword monitors at 5-minute intervals, multi-datacenter false-alert recheck, basic public status page, and 5 alert integrations. Best zero-cost external witness alongside a local dashboard. | `free-tier`, `50-monitors`, `multi-region` |
| [UptimeRobot — Solo, Team & Scale Plans (60s / 30s / 15s SLA + SSL/DNS)](https://uptimerobot.com/pricing/?red=ventur8ceb3d) | Solo $12/mo billed annually ($13/mo monthly, 10-50 monitors at 60s, SSL & DNS expiry alerts, 3 custom-domain status pages); Team $39/mo annual ($46/mo monthly, 100 monitors at 30s + 20 third-party service monitors, 3 seats, PagerDuty/Webhook); Scale from $79/mo annual (200-500 monitors at 15s). Cheaper than maintaining 3 cross-ASN witness VMs + Pager/SMS relays. | `60s-30s-15s`, `ssl-expiry`, `status-pages` |

## 🛠️ Self-Hosted Open-Source Uptime & Status Stacks (Run on Separate Witness VPS)

Open-source engines when data residency or private VPC probing is mandatory. Deploy on an external cloud provider outside your primary production network.

| Project | What it is | Tags |
|---|---|---|
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Self-hosted Node.js/Vue monitoring dashboard supporting HTTP(s), TCP, Ping, DNS, Docker containers, and 90+ notification services (Telegram, Discord, Slack, Pushover). Single-node architecture—pair with an external witness for host outages. | `self-hosted`, `docker`, `status-page` |
| [Gatus](https://github.com/TwiN/gatus) | Developer-oriented Go health dashboard configured as declarative YAML code: expressive response assertions (status, JSON body path, certificate expiration, DNS RCODE) with minimal RAM footprint (<40 MB). | `golang`, `gitops`, `yaml-config` |
| [Kener](https://github.com/rajnandan1/kener) | Modern SvelteKit status-page and incident-management system with cron-driven API probes, partial-degradation timelines, badge embeds, and Markdown incident postmortems. | `status-page`, `incidents`, `sveltekit` |
| [Checkmate](https://github.com/bluewave-labs/checkmate) | Open-source server, website, PageSpeed, and Docker infrastructure monitor with real-time hardware agent telemetry (CPU/RAM/disk) alongside external HTTP/SSL checks. | `infrastructure`, `server-agent`, `open-source` |
| [Prometheus Blackbox Exporter](https://github.com/prometheus/blackbox_exporter) | Official Prometheus prober for HTTP, HTTPS, DNS, TCP, ICMP, and gRPC endpoints. Ideal when you already run Alertmanager + Grafana across multiple Kubernetes clusters. | `prometheus`, `icmp-tcp-dns`, `kubernetes` |
| [Tianji](https://github.com/msgbyte/tianji) | All-in-one open-source workspace combining website analytics, uptime monitor, server status reporter, and public status pages in a single Docker stack. | `all-in-one`, `uptime`, `analytics` |

## 🧭 Companion Self-Hosted Monitoring Architecture Map

Architecture companion mapping probe engines, alert routers, and lightweight status communication layers.

| Project | What it is | Tags |
|---|---|---|
| [self-hosted-uptime-monitoring-map](https://github.com/RoryReeses/self-hosted-uptime-monitoring-map) | Component-level architecture map for self-hosted probing, synthetic checks, and incident status communication. | `architecture`, `observability`, `self-hosted` |

---

## About this list

- **9** entries across **3** sections.
- Compiled from public sources; every linked project carries its own license.
- Last updated: **2026-12-13**.
- Data lives in `data/content.json` — this README is generated, do not edit by hand.

## License

The text and curation in this repository are licensed under CC BY 4.0. Linked projects keep their own licenses.
