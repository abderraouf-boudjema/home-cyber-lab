# Network Topology

- **Ethernet (`192.168.1.0/24`):** Wired lab path via the second router (`enp0s31f6` on Parrot, `enp2s0` on Arch). Link speed is capped at 100 Mbps by Arch's Fast Ethernet port, and the lower DHCP route metric currently gives it priority over Wi-Fi.
- **Wi-Fi (`192.168.100.0/24`):** Wireless path via the fibre router (`wlp2s0` on Parrot, `wlan1` on Arch) with a higher route metric.
- **Internet on the wired side:** on 2026-12-27 the workstation reached `192.168.1.1` but not `1.1.1.1` over Ethernet, although the wired default route is preferred.
- **Remote Access:** `tailscale0` provides encrypted overlay connectivity across networks for SSH administration.

| Interface | Arch Linux Server | Parrot Security Workstation |
| --- | --- | --- |
| **Ethernet** | `enp2s0` (100 Mbps, DHCP on `192.168.1.0/24`) | `enp0s31f6` (1 Gbps, DHCP on `192.168.1.0/24`, gw `192.168.1.1`) |
| **Wi-Fi** | `wlan1` (DHCP on `192.168.100.0/24`) | `wlp2s0` (DHCP on `192.168.100.0/24`, gw `192.168.100.1`) |
| **Overlay** | `tailscale0` (CGNAT range, host IP omitted) | `tailscale0` (CGNAT range, host IP omitted) |

Captured via `ip -br addr` and `ip route`; raw command outputs, exact host/tailnet IPs, MAC addresses, and any public/WAN IP stay outside Git.
