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

Packet Tracer baseline: [Configuring Static Routes.pkt](topology/Configuring%20Static%20Routes.pkt)

**Note:** This baseline file is the replacement copy sourced from `Finished Configuring Static Routes.pkt`. Open it in Packet Tracer and verify the topology and PC1 ↔ PC2 connectivity before treating it as the final known-good baseline.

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

## Troubleshooting Scenarios

| Scenario | Fault | Result |
|---|---|---|
| Scenario 1 | Incorrect next-hop on R1 | Diagnosed and fixed |
| Scenario 2 | Incorrect return route on R2 (wrong exit interface) | Diagnosed and fixed |

Packet Tracer files:
- [Scenario 1 – Incorrect next-hop](scenarios/Scenario1%20Configuring%20Static%20Routes.pkt)
- [Scenario 2 – Incorrect return route](scenarios/Scenario2%20Configuring%20Static%20Routes.pkt)

Full investigation notes: [troubleshooting.txt](evidence/troubleshooting.txt)

## Results

- [x] Static routes configured.
- [x] End-to-end connectivity verified.
- [x] Incorrect next-hop diagnosed and fixed.
- [x] Incorrect return route diagnosed and fixed.

## References

- Jeremy's IT Lab – CCNA Day 11: Static Routing.
- Cisco IOS documentation.
