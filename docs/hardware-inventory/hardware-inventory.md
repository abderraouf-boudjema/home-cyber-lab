# Hardware Inventory

- **Arch Linux Server:** Dedicated lab server for lightweight services, monitoring, and defensive testing. Constrained by 2 GiB RAM (~1.74 GiB available, 892 MiB `zram0`), a 465.76 GiB Seagate HDD (`ext4`), and 100 Mbps Fast Ethernet (`enp2s0`), so heavy stacks stay off it.
- **Parrot Security Workstation:** Primary administration and security testing workstation. Runs KDE Plasma 6.3.6 (Wayland) on 8 GiB RAM (no swap configured) and a 119.24 GiB SanDisk SSD (`btrfs`), with Gigabit Ethernet (`enp0s31f6`).

| Field                  | Arch Linux Server                                                                                   | Parrot Security Workstation                                                                |
| ---------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Role**               | Lab Server                                                                                          | Workstation                                                                                |
| **Machine**            | Desktop (UEFI, AMI 4.6.5)                                                                           | Toshiba Portege Z30-C (UEFI 5.90)                                                          |
| **CPU**                | Intel Core i3-2120 (2C/4T, Sandy Bridge, x86_64)                                                    | Intel Core i7-6600U (2C/4T, Skylake, x86_64)                                               |
| **RAM**                | 2 GiB (~1.74 GiB est. avail.) + 892 MiB `zram0`                                                     | 8 GiB (no swap configured)                                                                 |
| **Storage**            | 465.76 GiB Seagate ST3500414CS HDD (ext4 `/`, 3.3% used)                                            | 119.24 GiB SanDisk SD9SN8W128G1001 SSD (btrfs `/`, 24.8% used)                             |
| **Network Interfaces** | `enp2s0` (Realtek RTL810xE Fast Ethernet, up), `wlan1` (Ralink MT7601U USB Wi-Fi, up), `tailscale0` | `enp0s31f6` (Intel I219-LM Ethernet, up), `wlp2s0` (Intel Wireless 8260, up), `tailscale0` |

Both hosts currently expose `tailscale0`, and direct Ethernet between them caps at 100 Mbps due to `enp2s0`. Graphics adapters, serial numbers, UUIDs, and MAC addresses are omitted.
