# Home Cyber Lab

My first hands-on project as a cybersecurity enthusiast.

I built this home cybersecurity lab using the limited hardware resources available to me. The goal is to create a practical environment where I can learn, experiment, develop technical skills, and document my journey toward becoming a cybersecurity engineer.

## Hardware & Software

### 1. Main Workstation

My primary machine is a laptop running Parrot Security OS.

| Component | Specification |
|---|---|
| Operating System | Parrot Security 7.5 |
| CPU | Intel Core i7 |
| RAM | 8 GB |
| Storage | 128 GB SSD |
| Role | Main workstation |

### 2. Server

I use a second computer as a dedicated server, running Arch Linux.

| Component        | Specification                        |
| ---------------- | ------------------------------------ |
| Operating System | Arch Linux                           |
| CPU              | Intel Core i3                        |
| RAM              | 2 GB                                 |
| Storage          | 500 GB HDD                           |
| Role             | Server and remote-access environment |

## Network Topology

The lab uses two separate network connections:

- **Wi-Fi Network:** Both machines connect wirelessly through a fibre internet router.
- **Ethernet Network:** Both machines are also connected through a secondary router using Ethernet cables.

The following diagram illustrates the network infrastructure:

```mermaid
flowchart TB
    internet((Internet))
    r1[Fibre router]
    r2[Second router]
    laptop[Laptop<br/>Parrot Security]
    server[Server<br/>Arch Linux]

    internet --- r1
    laptop -. Wi-Fi .- r1
    server -. Wi-Fi .- r1
    laptop -- Ethernet --- r2
    server -- Ethernet --- r2
    laptop -. SSH over Tailscale .-> server
```

## Remote Access

I use [Tailscale](https://tailscale.com/) on both machines to establish secure remote connectivity.

Combined with SSH, this allows me to remotely access and manage the server even when my workstation and server are connected to different networks.

## Documentation

- [Hardware inventory](docs/hardware-inventory/hardware-inventory.md)
- [Operating systems](docs/operating-systems/operating-systems.md)
- [Network topology](docs/network/network.md)
- [Infrastructure architecture](docs/architecture/architecture.md)
## Project Goals

This laboratory is a starting point for my cybersecurity learning journey.

My objectives include:

- Learning Linux system administration.
- Understanding computer networks and network protocols.
- Practicing defensive security and system monitoring.
- Learning penetration testing in authorized environments.
- Exploring security tools and open-source technologies.
- Documenting experiments, configurations, and lessons learned.

## Philosophy

I believe that limited resources should not prevent anyone from learning technology.

This project is built with the hardware I already have, using free and open-source software.

**Start small. Learn deeply. Build continuously.**

More experiments and improvements will be documented here as the lab evolves.
