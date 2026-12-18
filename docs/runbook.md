# Operational Runbook

Standard checklists for onboarding devices, validating DNS policy enforcement, and rolling back configuration changes. All addresses use the repository's `10.10.<vlan>.x` placeholder scheme.

## 1. Onboarding or Repairing an Untrusted Device (VLAN 66 Quarantine)
1. Connect the device to a switch port configured with untagged/PVID `66` (`quarantine`).
2. Confirm the device pulls a lease in `10.10.66.0/24` with DNS option `6` set to `1.1.1.2` (external malware-filtering resolver rather than internal Pi-hole).
3. Verify the `quarantine` zone policy (`forward REJECT`) prevents access to internal subnets (`10.10.20.0/24`, `10.10.30.0/24`, `10.10.50.0/24`, `10.10.55.0/24`, and `10.10.99.0/24`).
4. Complete inspection, firmware updates, or OS recovery.
5. Reassign the switch port's untagged VLAN and PVID to the target zone (`20`, `30`, `40`, `55`, or `99`) and renew the DHCP lease.

## 2. Verifying DNS Enforcement & Leak Prevention
1. From a client on VLAN 55 (`trusted`) or VLAN 20 (`iot`), query a hard-coded external resolver:
   ```bash
   dig @1.1.1.1 example.com
   ```
2. Confirm the query appears in the Pi-hole query log on `10.10.99.11` (verifying `Force-DNS-*` DNAT redirection and `Masquerade-Redirected-DNS` hairpin handling).
3. Test outbound DNS-over-TLS (`853/tcp`) from any non-Pi-hole client and confirm immediate rejection by `Block-External-DoT`.
4. Confirm direct outbound port `53` traffic is rejected for all sources except `10.10.99.11` (`Block-Direct-WAN-DNS`).

## 3. Change & Rollback Workflow
1. Capture a pre-change backup of OpenWrt UCI configs (`/etc/config/network`, `dhcp`, `firewall`) or take a Proxmox VE snapshot of the affected VM/container.
2. Apply changes from the authorized management laptop on VLAN 99 (`10.10.99.50` wired or `10.10.99.51` wireless).
3. Validate inter-zone rules against affected dependencies (for example, Home Assistant `10.10.55.71` reaching NFS on `10.10.99.3:2049` and MQTT on `10.10.99.6:1883`).
4. If connectivity or DNS resolution degrades, restore the prior UCI backup and reload firewall/network services, or roll back the PVE snapshot.
