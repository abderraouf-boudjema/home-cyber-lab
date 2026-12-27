# Infrastructure Architecture

## Objective

Describe how my lab is put together today, why, and what still has to change before I run vulnerable targets in it.

## Machines and roles

| Machine | OS | Role |
| --- | --- | --- |
| Toshiba Portege Z30-C (8 GiB RAM) | Parrot Security 7.5 | Administration and security testing |
| Desktop, Core i3-2120 (2 GiB RAM) | Arch Linux | Headless server for lightweight services and monitoring |

With only 2 GiB of RAM, the server stays without heavy stacks or large virtual machines.

## Network layout

```mermaid
flowchart TB
    internet((Internet))
    r1[Fibre router<br/>192.168.100.0/24]
    r2[Second router<br/>192.168.1.0/24]
    laptop[Parrot workstation]
    server[Arch server]

    internet --- r1
    laptop -. Wi-Fi .- r1
    server -. Wi-Fi .- r1
    laptop -- Ethernet --- r2
    server -- Ethernet --- r2
```

- **Wired segment:** local traffic between the two machines, up to 100 Mbps (server NIC limit).
- **Wi-Fi:** shared home network, the path to the internet.
- **Tailscale:** encrypted overlay used for SSH administration, including from other networks.

## Validation (2026-12-27, from the workstation)

| Test | Result |
| --- | --- |
| Both wired and Wi-Fi interfaces up on both machines | Yes |
| Ping the second router (`192.168.1.1`) | 3/3 replies |
| Ping `1.1.1.1` through Ethernet | 0/3 replies |

The wired segment appears to have no internet access.

## Known limitations

- **The lab is not isolated.** Both machines are on the wired segment and the home Wi-Fi at the same time.
- **The wired default route is preferred (metric 100)** although it did not reach the internet in the test. This can break normal internet access while the cable is plugged in.
- The server side of the internet test has not been run.

## Planned changes

1. Stop the wired connection from providing a default route on both machines.
2. Before any vulnerable target is deployed, disconnect lab targets from Wi-Fi and Tailscale and keep them on the wired segment only.
3. Re-test and record the results here.