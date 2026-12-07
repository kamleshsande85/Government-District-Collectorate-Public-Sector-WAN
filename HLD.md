# Secure District Collectorate WAN — High-Level Design v2.0

**Status:** Approved direction; proposed design, not yet implemented or validated.  
**Date:** 2026-12-07 | **Platform:** GNS3 on Kali Linux  
**Scope:** Fictional public-sector enterprise lab; no real government systems or data.

## 1. Objectives and design decisions
Connect district HQ, two Tehsil offices, a Block office and a simulated State Data Center (SDC). Provide encrypted branch connectivity, least-privilege application access, redundant HQ switching, dual-provider WAN resilience and centralized operations. Use collapsed core rather than three-tier campus because of lab scale. Separate underlay from overlay. Do not claim government compliance, production throughput, or HA until tested.

## 2. Logical topology
```text
              ISP-A -------- ISP-B
               |  \          /  |
               |   simulated    |
               |   WAN fabric   |
               +-------+--------+
                       |
          HQ VPN/security edge (FW-HQ or IOS hub)
                       |
            HQ routed transit / zone trunks
                CORE-1 === CORE-2
                  | \       / |
                  |  ACCESS-1 |
                  |  ACCESS-2 |
                  +-- HQ users/services

   ISP fabric also connects:
     R-T1 -- SW-T1 -- Tehsil-1 clients
     R-T2 -- SW-T2 -- Tehsil-2 clients
     R-B1 -- SW-B1 -- Block clients
     R-SDC -- SDC application server

   Logical encrypted tunnels: each remote site <--> HQ hub
```
Physical dual ISP links are provisioned at HQ; remote sites start with one uplink each, then add a second uplink where feasible. Each ISP is an isolated simulated router, not a live Internet connection. SDC is a fourth remote site with its own encrypted tunnel. ISP routing carries only public test prefixes, never internal 10.30/16 routes. No cross-chassis EtherChannel unless actual stacking/MLAG support is demonstrated. Access uplinks are independent trunks controlled by STP; inter-core LACP bundle uses two links.

## 3. IP plan
Enterprise 10.30.0.0/16, RFC1918. Site reservations are not blanket permitted networks.

| Site | Reservation | Initial LAN |
|---|---|---|
| HQ | 10.30.0.0/20 | See VLAN table |
| Tehsil-1 | 10.30.16.0/20 | 10.30.16.0/24 |
| Tehsil-2 | 10.30.32.0/20 | 10.30.32.0/24 |
| Block | 10.30.48.0/20 | 10.30.48.0/24 |
| State DC | 10.30.64.0/20 | 10.30.64.0/24 |
| Internal transit | 10.30.240.0/24 | /30 links |
| Tunnel transit | 10.30.241.0/24 | /30 per tunnel |
| Loopbacks | 10.30.255.0/24 | /32 per router |

| VLAN | Function | Subnet | Gateway owner |
|---|---|---|---|
| 300 | Network management | 10.30.1.0/24 | Core HSRP |
| 310 | Administration | 10.30.2.0/24 | Core HSRP |
| 320 | Revenue | 10.30.3.0/24 | Core HSRP |
| 330 | Finance | 10.30.4.0/24 | Core HSRP |
| 340 | Citizen service | 10.30.5.0/24 | Firewall |
| 350 | Internal servers | 10.30.6.0/24 | Firewall |
| 360 | DMZ | 10.30.7.0/24 | Firewall |
| 370 | Guest | 10.30.8.0/23 | Firewall |
| 380 | CCTV/IoT | 10.30.10.0/24 | Firewall |
| 390 | Monitoring/audit | 10.30.11.0/24 | Core HSRP |
| 998 | Unused native | None | None |
| 999 | Parking | None | None |

For core-owned VLANs use .1 VIP, .2 CORE-1 and .3 CORE-2; firewall-owned VLANs use .1 on the firewall (HA virtual address only if supported and tested). Remote LAN gateway .1. Firewall-owned VLANs are L2-only on cores; no competing SVIs. Apply ingress ACLs on both core switches for core-routed traffic; firewall inspection is mandatory across firewall zones and WAN. If firewall license blocks this model, use OPNsense or explicitly redesign using IOS ACLs and document limitations; no silent bypass.

## 4. Routing and resilience
- Campus: HSRPv2 where supported; align STP root and active gateway, track upstream reachability and validate preemption. LACP inter-core. PortFast/BPDU Guard on endpoint ports only; unused ports shutdown.
- Initial overlay: route-based IKEv2 IPsec with compatible endpoints; test VTI support before selection. If incompatible, use GRE over IPsec on supported IOS endpoints; if only policy-based IPsec is available, use static routes and do not claim OSPF adjacency over crypto maps.
- OSPF area 0 across actual routed transit/tunnels; passive LAN interfaces, explicit router IDs. Optional multi-area branch LANs after base succeeds, with summaries only at appropriate ABRs. No remote subnet network statements on HQ unless locally present.
- Dual ISP: monitored primary route and secondary route; IP SLA/track or firewall link monitor subject to support. Validate tunnel re-establishment and recovery, not just route change. No claim of zero downtime.
- Use TEST-NET documentation addresses (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24) for simulated public links.
- NAT/PAT only for simulated Internet egress; private VPN traffic excluded. Check MTU/MSS and return routing.
- Firewall HA optional stretch goal requiring two licensed compatible instances, heartbeat/state sync, equivalent interfaces and sufficient memory. Baseline single firewall is a documented SPOF.

## 5. Security policy
Default deny between zones; allow explicitly required sources, destinations and ports; stateful return traffic where supported.
| Source | Destination | Service | Decision |
|---|---|---|---|
| Citizen service | DMZ portal | TCP 443 | Allow |
| Citizen/guest | Admin, finance, database, management | Any | Deny/log |
| Guest | Simulated Internet | DNS to approved resolver, HTTP/S | Allow |
| Revenue and authorized branches | SDC application | TCP 443 | Allow |
| Branch | Other branches | Any | Deny/log at hub |
| Admin | Authorized internal app | TCP 443 | Allow |
| Management jump host | Managed devices | SSH/HTTPS, approved SNMP polling | Allow |
| Devices | Audit/NTP services | Syslog, NTP, SNMP traps as configured | Allow |
| CCTV/IoT | Designated collector | Explicit service only | Allow |
| Other flows | Any | Any | Deny |

No direct public database access. Application-to-database rules only if a separate backend is built. Use SSHv2, unique lab credentials, SNMPv3 authPriv where supported, NTP, centralized Syslog and optional AAA. Do not publish secrets or actual credentials; sanitize configs and captures. Prior v1 sample credential must not be reused; if ever used, rotate it. IDS/IPS/web filtering only claim when licensed and validated.

## 6. Resource envelope
Host: Ryzen 5 5500U, 6 cores/12 threads, 13 GiB usable RAM, 6.7 GiB available at measurement, 118 GiB free storage, /dev/kvm present. KVM permission and appliance boot remain unverified. Start with 2 routers + 3 switches + VPCS (~2 GiB configured allocation); activate only necessary nodes. Full baseline estimated 7.75 GiB nominal guest allocation plus overhead; not safe to assume simultaneous operation with current available RAM. See [inventory](docs/DEVICE-INVENTORY.md) for alternatives and staged activation.

## 7. Acceptance tests
| ID | Test | Expected evidence |
|---|---|---|
| T01 | VLAN/trunk and LACP | show vlan, interfaces trunk, etherchannel summary |
| T02 | Gateway/core failure | HSRP state, STP topology, timed packet loss |
| T03 | WAN underlay | neighbor reachability, route tables, traceroute |
| T04 | VPN establishment | IKE/IPsec SA, encaps/decaps, capture shows ESP or UDP4500 |
| T05 | Authorized branch HTTPS | curl response and application/firewall log |
| T06 | Branch-to-branch denied | failed connection plus deny counter/log |
| T07 | Guest/citizen isolation | positive and negative service tests |
| T08 | Primary ISP failure | route/tunnel recovery and measured interruption |
| T09 | NAT exclusion | translation table and VPN capture |
| T10 | Audit/monitoring | timestamped syslog, SNMPv3 poll if supported |
| T11 | MTU troubleshooting | packet size tests and captures |
| T12 | Configuration persistence | save/reload and retest |

Record actual results, date, evidence and pass/fail. Negative tests require logs or counters; ping failure alone is not proof of security. No test currently marked passed.

## 8. Delivery gates
0. Image boot, feature and license preflight.
1. LLD (interface mapping and addressing), physical topology.
2. L2 campus; verify before proceeding.
3. L3 and first-hop redundancy.
4. WAN underlay.
5. Firewall zones and routing.
6. IPsec overlay and failover.
7. Services, monitoring and hardening.
8. Packet journeys, break/fix, evidence and interview Q&A.
9. Optional scale/HA extensions.

Every module: objective, commands with rationale, RIB/FIB/MAC behavior, verification, checkpoint. See [implementation plan](docs/IMPLEMENTATION-PLAN.md). Original v1 remains in Git history.
