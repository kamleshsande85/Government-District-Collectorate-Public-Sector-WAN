# Implementation plan and validation gates

Status: all implementation modules pending. Build in GNS3 on local host.

## Module 00 — Preflight
Check KVM permissions, actual image format, router/switch boot, interface inventory, supported CLI features and firewall license. Capture show version and show interfaces outputs; redact identifiers. Preserve existing working templates. Create new templates for repairs. Do not download proprietary images from unauthorized sources.

## Module 01 — HQ L2 first build
Place CORE-1, CORE-2, ACCESS-1 and three VPCS clients. Confirm actual interface names before assigning cables. Two inter-core links form LACP trunk; independent access-to-core trunks; endpoint access ports mapped to VLANs 310, 320, 340. Create VLANs and explicit allowed/native VLANs; Rapid PVST+ where supported; edge PortFast and BPDU Guard. Verify VLAN membership, trunk state, LACP, STP and MAC learning. No gateway or inter-VLAN routing yet. Same-VLAN test requires two endpoints in the same VLAN; temporarily move PC-REV to VLAN 310 or add a test VPCS, then restore. Cross-VLAN traffic must not pass. Stop for user confirmation.

## Subsequent modules
2. Complete HQ L2 redundancy and add ACCESS-2.
3. Core L3 SVIs, HSRP, ACLs and tracking; verify ARP, RIB/FIB, gateway failover.
4. Build WAN underlay and IP plan; validate public test-prefix reachability.
5. Install firewall and zone gateways; test routing and policy before VPN.
6. Establish one tunnel, then scale to branches/SDC; routing and NAT exemption; verify packet capture.
7. Add ISP redundancy and failure measurement.
8. Linux infrastructure/app/audit services, NTP, monitoring, AAA where supported.
9. Full acceptance test matrix, packet journeys, break-fix/RCA and interview questions.
10. Publish sanitized configs, topology, tests and captures; only claim verified features.

Per module record device versions, interface mapping, commands with purpose, observed outputs, deviations and pass/fail. No full configuration dump. LLD interface assignments remain provisional until preflight.
