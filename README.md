# District Connect | Secure District Collectorate WAN

![District Connect banner](assets/branding/banner.svg)

**Network Engineering Portfolio • Project 03 • Kamlesh Kumar**

A fictional five-site public-sector WAN case study combining enterprise routing, security segmentation, physical infrastructure planning and evidence-driven troubleshooting.

**Status: Design foundation published · GNS3 implementation pending.**

## Architecture at a glance

| Planned sites | Baseline nodes | WAN providers | Platform |
|---:|---:|---:|---|
| 5 | 27 | 2 | GNS3 / Kali Linux |

![District map](diagrams/01-district-map.svg)

![Logical architecture](diagrams/02-logical-architecture.svg)

## Explore the project
| Area | Documentation |
|---|---|
| Architecture | [HLD v2.0](HLD.md) · [Security zones](diagrams/03-security-zones.svg) |
| Physical infrastructure | [Ground floor](diagrams/physical/hq-floor-0.svg) · [First floor](diagrams/physical/hq-floor-1.svg) · [Second floor](diagrams/physical/hq-floor-2.svg) · [MDF rack](diagrams/physical/hq-mdf-rack.svg) |
| Remote sites | [Tehsil 1](diagrams/physical/tehsil-1-site.svg) · [Tehsil 2](diagrams/physical/tehsil-2-site.svg) · [Block](diagrams/physical/block-site.svg) · [State DC](diagrams/physical/state-dc-site.svg) |
| Addressing | [Site plan](addressing/site-plan.csv) · [VLAN matrix](addressing/vlan-matrix.csv) |
| Lab setup | [Image and device inventory](docs/DEVICE-INVENTORY.md) · [Module 00](implementation/module-00-preflight.md) |
| Build | [Implementation plan](docs/IMPLEMENTATION-PLAN.md) · [Module 01](implementation/module-01-layer2.md) |
| Evidence | [Test matrix](verification/test-matrix.md) · [Incident register](troubleshooting/incident-register.md) |
| Presentation | [Visual strategy](docs/VISUAL-DESIGN.md) · [Showcase source](showcase/index.html) |

## Engineering goals
- Redundant collapsed-core campus with VLANs, LACP, STP and HSRP.
- Secure hub-and-spoke VPN, routing and monitored WAN failover.
- Least-privilege firewall zones, ACLs, NAT and guest isolation.
- Centralized services, logging, monitoring, packet analysis and break-fix.

## Current milestone
Collect and validate appliance images, then begin Module 01. Actual interface mappings, configurations, captures, screenshots, recovery measurements and final report follow implementation. All drawings are original conceptual designs, not as-built evidence or construction plans. Firewall HA remains an optional extension subject to resources and licensing.

## Repository policy
No proprietary images, credentials or real government data. No claim of government deployment, certification or passed tests. [Change history](CHANGELOG.md).
