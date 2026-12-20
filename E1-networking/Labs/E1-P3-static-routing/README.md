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

![Network topology](noc-to-cloud-labs\E1-networking\labs\E1-P3-static-routing\assets\topology.png)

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
| Incorrect next hop | To be completed | To be completed |
| Missing return route | To be completed | To be completed |

## Results

- [ ] Static routes configured.
- [ ] End-to-end connectivity verified.
- [ ] Incorrect next hop diagnosed and fixed.
- [ ] Missing return route diagnosed and fixed.

## Key Takeaways

[Briefly describe what I learned about static routing and troubleshooting.]

## References

- Jeremy's IT Lab – CCNA Day 11: Static Routing.
- Cisco IOS documentation.

