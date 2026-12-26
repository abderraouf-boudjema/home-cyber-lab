# Operating Systems

- **Arch Linux Server:** Rolling release (`7.3.10-arch1-1`, `x86_64`), headless TTY with `systemd`, 447 packages managed via `pacman`, 2 GiB RAM with `zram0` (892 MiB), and `tailscale0`.
- **Parrot Security Workstation:** Parrot Security 7.5 Echo / Debian 13.6 base (`7.2.11+parrot7.1-amd64`, `x86_64`), KDE Plasma 6.3.6 (Wayland) with `systemd`, 3594 packages managed via `apt`, 8 GiB RAM with no swap configured, and `tailscale0`.

| Field | Arch Linux Server | Parrot Security Workstation |
| --- | --- | --- |
| **Distro / Base** | Arch Linux (rolling) | Parrot Security 7.5 Echo (Debian 13.6) |
| **Kernel** | `7.3.10-arch1-1` (`x86_64`) | `7.2.11+parrot7.1-amd64` (`x86_64`) |
| **Session / Init** | Console / TTY, `systemd` | KDE Plasma 6.3.6 (Wayland), `systemd` |
| **Packages** | 447 (`pacman`) | 3594 (`apt`) |
| **Swap / Memory Policy** | 2 GiB + `zram0` (892 MiB) | 8 GiB, no swap configured |
| **Overlay** | `tailscale0` | `tailscale0` |

Baseline collected via `inxi` and `uname -a`; raw captures remain local outside Git.
