# Service Catalog (Placeholder Addressing)

Summary of core infrastructure and self-hosted services running across segmented VLANs on Proxmox VE (PVE) and dedicated hosts. All IP addresses and `home.arpa` hostnames are documentation placeholders.

| Service | Hostname | VLAN | Placeholder IP | Port(s) | Dependencies | Recovery Approach |
| --- | --- | --- | --- | --- | --- | --- |
| Pi-hole + Unbound DNS | `pihole.home.arpa` | 99 (`mgmt`) | `10.10.99.11` | `53/tcp`, `53/udp` | OpenWrt DNAT & firewall rules | PVE snapshot + exported blocklists/custom DNS |
| Proxmox VE Storage (NFS) | `pve-storage.home.arpa` | 99 (`mgmt`) | `10.10.99.3` | `2049/tcp` | Core switch trunk (`10.10.99.7`) | Host config backup + RAID redundancy |
| NAS Storage | `nas-01.home.arpa` | 99 (`mgmt`) | `10.10.99.5` | Management | VLAN 99 isolation | Scheduled config & data backup |
| IoT Bridge / Runner Host | `iot-bridge.home.arpa` | 99 (`mgmt`) | `10.10.99.6` | `1883/tcp`, `6668/tcp`, `23779/tcp` | VLAN 20 & VLAN 55 firewall rules | PVE snapshot + container config |
| PostgreSQL Database | `db.home.arpa` | 55 (`trusted`) | `10.10.55.20` | `5432/tcp` | Restricted admin access (VLAN 99) | Scheduled `pg_dump` + PVE snapshot |
| Gitea | `git.home.arpa` | 55 (`trusted`) | `10.10.55.31` | `3000/tcp`, `22/tcp` | Runner on `10.10.99.6` | Repository dump + PVE snapshot |
| Immich | `photos.home.arpa` | 55 (`trusted`) | `10.10.55.15` | `2283/tcp` | PVE storage | Library sync + database dump |
| Syncthing | `sync.home.arpa` | 55 (`trusted`) | `10.10.55.13` | `8384/tcp`, `8384/udp` | Peer hosts on VLAN 55 | Distributed peer copies |
| Web / Vaultwarden | `web.home.arpa` | 55 (`trusted`) | `10.10.55.21` | `80/tcp`, `443/tcp` | Local DNS (`10.10.99.11`) | Encrypted vault export + PVE snapshot |
| Local LLM Endpoint | `llm.home.arpa` | 55 (`trusted`) | `10.10.55.22` | Internal API | Workstation / OpenWebUI (`10.10.55.70`) | Model manifest + service config |
| Home Assistant | `homeassistant.home.arpa` | 55 (`trusted`) | `10.10.55.71` | `8123/tcp`, `80/tcp` | MQTT (`10.10.99.6`), NFS (`10.10.99.3`), local LLM | Built-in HA backup + PVE snapshot |
| Plex Media Server | `media-server.home.arpa` | 30 (`media`) | `10.10.30.12` | `32400/tcp`, `32400/udp` | Media automation (`10.10.30.14`) | Metadata backup + PVE snapshot |
