# E1-P3 – Static Routing

## Overview

**Objective:** Configure static routing between multiple networks using Cisco routers.

**Tools:** Cisco Packet Tracer, Cisco IOS CLI.

**Skills:**
- Static routing and next-hop configuration.
- Routing table analysis.
- Longest Prefix Match.
- Network connectivity testing.
- Troubleshooting routing problems.

## Topology

![Network topology](assets/topology.png)

Packet Tracer file: `topology/static-routing.pkt`

## Configuration

Router configurations are available in the `configs/` directory.

| Router | Configuration |
|---|---|
| R1 | [R1-config.txt](configs/R1-config.txt) |
| R2 | [R2-config.txt](configs/R2-config.txt) |
| R3 | [R3-config.txt](configs/R3-config.txt) |

## Verification

Commands used:

```cisco
show ip interface brief
show ip route
ping
traceroute
```

Test results: see the `evidence/` directory.

## Troubleshooting

| Problem | Root Cause | Solution |
|---|---|---|
| Incorrect next hop | completed | completed |
| Missing return route | completed | completed |


Sceniario: [troubleshooting.txt](evidence/troubleshooting.txt)


## Results

- [x] Static routes configured.
- [x] End-to-end connectivity verified.
- [x] Incorrect next hop diagnosed and fixed.
- [x] Missing return route diagnosed and fixed.


## References

- Jeremy's IT Lab – CCNA Day 11: Static Routing.
- Cisco IOS documentation.

