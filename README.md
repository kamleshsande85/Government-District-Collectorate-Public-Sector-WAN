# Secure District Collectorate WAN Infrastructure

A fictional five-site public-sector enterprise networking lab designed for GNS3. The objective is to demonstrate secure multi-site connectivity, resilient switching, application-level access control and operational troubleshooting.

**Current status:** HLD v2.0 published; implementation and acceptance testing pending.

## Design scope
- District HQ, two Tehsil offices, Block office and simulated State Data Center.
- Redundant collapsed-core switching, VLANs, LACP, STP and HSRP.
- Dual-provider WAN, encrypted site-to-site VPN, dynamic routing where supported.
- Firewall zones, least-privilege ACLs, NAT and guest isolation.
- Centralized logging, time synchronization and monitoring.
- Packet captures, failure scenarios and documented test evidence.

Features are design targets, not claims of completed implementation. Firewall/VPN choice depends on available images, licenses and measured host resources.

## Documentation
| Document | Purpose |
|---|---|
| [HLD v2.0](HLD.md) | Architecture, addressing, security and acceptance criteria |
| [Device and image inventory](docs/DEVICE-INVENTORY.md) | Appliance requirements, device names and memory budget |
| [Implementation plan](docs/IMPLEMENTATION-PLAN.md) | Staged build and verification gates |

## Environment
GNS3 on Kali Linux; AMD Ryzen 5 5500U, 13 GiB usable RAM. Existing C7200 and vIOS-L2 templates reported working. Firewall and Linux appliance preflight pending.

## Next milestone
HQ Layer 2 lab: validate image capabilities and interface names, then build redundant core links, VLANs, trunks and STP before moving to routing.

## Evidence and repository policy
Publish sanitized configurations, topology files, test outputs and packet captures as implementation progresses. Never publish proprietary images, licenses, passwords or real government data. This is a simulated portfolio project, not a deployed or certified government network.
