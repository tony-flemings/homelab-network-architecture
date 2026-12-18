### Switching Inventory (Placeholder Addressing)

| Device | Management IP | Purpose | MAC |
| --- | --- | --- | --- |
| TP-Link TL-SG108E | `10.10.99.7` | Core Switch | `02:00:00:00:99:07` |
| TP-Link TL-SG108E | `10.10.99.8` | Access Switch 1 | `02:00:00:00:99:08` |
| TP-Link TL-SG108E | `10.10.99.9` | Access Switch 2 | `02:00:00:00:99:09` |
| TP-Link TL-SG105E | `10.10.99.10` | Access Switch 3 | `02:00:00:00:99:10` |

#### Core Switch — TP-Link TL-SG108E (`10.10.99.7`)

| Port | Purpose | Tagged | Untagged | PVID | Connection |
| --- | --- | --- | --- | --- | --- |
| 1 | Trunk | 20,30,40,55,66,99 | 50 | 50 | Router `eth0` LAN |
| 2 | Trunk | 20,30,40,55,66,99 | 50 | 99 | Access Switch 1 (`10.10.99.8`) Uplink |
| 3 | Trunk | 20,30,40,55,66,99 | 50 | 99 | Proxmox VE (`pve`) Uplink |
| 4 | Trunk | 20,30,40,55,66,99 | 50 | 50 | Empty |
| 5 | Access | None | 55 | 55 | Workstation |
| 6 | Access | None | 55 | 55 | None |
| 7 | Access | None | 99 | 99 | None |
| 8 | Access | None | 99 | 99 | None |

#### Access Switch 1 — TP-Link TL-SG108E (`10.10.99.8`, Example Port Layout)

| Port | Purpose | Tagged | Untagged | PVID | Connection |
| --- | --- | --- | --- | --- | --- |
| 1 | Trunk | 20,30,40,55,66,99 | 50 | 50 | Uplink to Core Switch (`10.10.99.7` Port 2) |
| 2 | Trunk | 20,30,40,55,66,99 | 50 | 50 | Wireless Access Point (`10.10.50.2`) |
| 3 | Trunk | 20,30,40,55,66,99 | 50 | 50 | Access Switch (`10.10.99.9`) |
| 4 | Access | None | 55 | 55 | Trusted Drop |
| 5 | Access | None | 20 | 20 | IoT Hub |
| 6 | Access | None | 66 | 66 | Repair / Inspection Bench |
| 7 | Access | None | 40 | 40 | Guest Drop |
| 8 | Access | None | 99 | 99 | Admin Drop |

#### Access Switch 2 — TP-Link TL-SG108E (`10.10.99.9`, Example Port Layout)

| Port | Purpose | Tagged | Untagged | PVID | Connection |
| --- | --- | --- | --- | --- | --- |
| 1 | Trunk | 20,30,40,55,66,99 | 50 | 99 | Uplink to Access Switch (`10.10.99.8`} |
| 2 | Access | None | 55 | 55 | Trusted Device Drop |
| 3 | Access | None | 55 | 55 | Trusted Device Drop |
| 4 | Access | None | 99 | 99 | Admin Laptop Dock |
| 5 | Access | None | 99 | 99 | Network Printer (`10.10.99.132`) |
| 6 | Access | None | 99 | 99 | NAS (`10.10.99.5`) |
| 7 | Access | None | 30 | 30 | PS5 |
| 8 | Access | None | 30 | 30 | Office TV |
