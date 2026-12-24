# Arch Server Baseline (2026-12-24)

- **OS / Kernel:** Arch Linux (`Linux 7.3.10-arch1-1`, x86-64)
- **Memory / Swap:** `1.7Gi` total (`926Mi` available), `zram0` swap `891Mi` (`32Ki` used)
- **Disks:** `/dev/sda2` `ext4` `457G` (`2%` used on `/`), `/dev/sda1` `vfat` `1022M` (`9%` used on `/boot`)
- **Failed Unit:** `systemd-networkd-wait-online.service` (timeout waiting for network)
- **Notable Sockets:** `22/tcp` (SSH), `41641/udp` (Tailscale), `8384/tcp` & `22000` (Syncthing, GUI on `*`), `9090/tcp` (`*` — needs owner check)
- **Log Findings:** Syncthing missing folder paths (including Obsidian Vault); `sysadmin` `sudo` denial at `05:38:57`; BIOS/ACPI messages (`VMX disabled`, `AE_NOT_FOUND`).

