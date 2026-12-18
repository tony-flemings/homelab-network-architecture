# Homelab Network & Virtualization Architecture

Sanitized reference templates and design notes for a self-hosted home network built to replace ISP-managed routing and DNS with segmented VLANs, local DNS filtering, and virtualized services.

> Note: All IP subnets, MAC addresses, hostnames, domains (`home.arpa`), and credentials in this repository are documentation placeholders.

## Goals & Operational Decisions
- **Replace ISP gateway limits:** Moved routing and DHCP to a dedicated mini-PC running OpenWrt for deterministic firewall rules and backupable configs.
- **Centralize local DNS & filtering:** Deployed Pi-hole for local name resolution and DNS-level blocking across subnets, using Unbound for upstream resolution.
- **Isolate traffic by trust level:** Separated management, trusted devices, media/services, and IoT hardware into distinct VLANs with explicit inter-VLAN firewall policies.
- **Consolidate compute:** Hosted core services on Proxmox VE (PVE) to simplify snapshots, rebuilds, and resource allocation.

## Logical Topology

| VLAN | Name | Subnet | Purpose |
| --- | --- | --- | --- |
| 20 | IoT | `10.10.20.0/24` | Smart-home devices with restricted outbound/inter-VLAN access |
| 30 | Media | `10.10.30.0/24` | Media devices - Roku, TVs, Media Servers, Game Consoles |
| 40 | Guest | `10.10.40.0/24` | A guest Internet only vlan |
| 50 | Default | `10.10.50.0/24` | A landing spot for other traffic|
| 55 | Trusted | `10.10.55.0/24` | Workstations and personal devices |
| 66 | Quarantine | `10.10.66.0/24` | Devices in for repair, inspection |
| 99 | Management | `10.10.99.0/24` | Router, hypervisor, and admin access |  

## Repository Layout
- `openwrt/` — Sanitized interface, VLAN, DHCP, and firewall zone templates
- `pihole/` — Placeholder local DNS records (`home.arpa`)
- `services/` — Role notes for PVE, PostgreSQL, Plex, and Home Assistant with local LLM integration

![Mermaid diagram of architecture](images/flow.png)
