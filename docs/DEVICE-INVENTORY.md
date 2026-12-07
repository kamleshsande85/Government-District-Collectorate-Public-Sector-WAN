# Device and image inventory — v2.0

## Installed templates and required action
| Template | Existing configuration | Action |
|---|---|---|
| Cisco C7200 | IOS 15.3(3)XB12, 256 MiB, Dynamips, Idle-PC configured | Reuse; verify interface names and VPN/OSPF/IP SLA features |
| vIOS-L2 | 512 MB, 1 vCPU, 16 e1000 NICs | Reuse; verify ip routing, HSRP, LACP, STP and ACL support |
| FortiGate VM | Template named 8.0.1, fortios.qcow2, 2048 MB, 1 NIC | Repair or import official KVM appliance; verify actual version, license, NIC count, crypto and route/policy limits |
| Ubuntu Cloud | 20.04 OVA configured as HDA, 1024 MB | Optional; inspect format, extract/convert disk if needed; prefer supported Ubuntu cloud QCOW2 plus cloud-init or containers |
| VPCS | Built-in | No image download; test IP configuration |

## Required downloads (conditional)
- FortiGate KVM QCOW2 from authorized Fortinet source if existing disk is invalid. Use vendor/appliance-specific disk/NIC settings; do not assume trial supports full topology.
- OPNsense official amd64 installation image as fallback; install into a new QCOW2 disk in QEMU. Check RAM and interface requirements before deployment.
- Linux container images: Ubuntu LTS or Debian slim (utility/monitoring), nginx (web), or a single custom Linux lab services image. Docker daemon and GNS3 integration must work; pin versions at implementation. Use one or two containers initially.
- Optional Ubuntu supported LTS cloud image and cloud-init seed only if VM needed.
- Optional Cisco IOSv router image legally obtained, only if C7200 lacks necessary features. No need to download Cisco images that already work.

Official starting points: https://github.com/GNS3/gns3-registry/tree/master/appliances ; https://support.fortinet.com/ ; https://opnsense.org/download/ ; https://cloud-images.ubuntu.com/ ; https://hub.docker.com/ . Proprietary images and licenses must not be committed.

## Baseline target nodes
| Names | Type | Qty | Nominal allocation |
|---|---|---:|---:|
| ISP-A, ISP-B, R-T1, R-T2, R-B1, R-SDC | C7200 | 6 | 1536 MiB |
| CORE-1, CORE-2, ACCESS-1, ACCESS-2, SW-T1, SW-T2, SW-B1 | vIOS-L2 | 7 | 3584 MB |
| FW-HQ | FortiGate or suitable alternative | 1 | 2048 MB assumed for existing template |
| SRV-APP, SRV-INFRA, SRV-AUDIT | Linux containers | 3 | 768 MB planning estimate |
| PC-ADMIN, PC-REV, PC-FIN, PC-CITIZEN, PC-GUEST, PC-MGMT, PC-IOT, PC-T1, PC-T2, PC-B1 | VPCS | 10 | Minimal |

27 nodes, nominal ~7.75 GiB using 1024-unit planning approximation, excluding overhead. Optional IOS VPN hub if firewall cannot terminate compatible tunnels: +1 router. Optional second firewall: additional vendor-required memory. SDC server attaches to R-SDC or optional switch; SRV-APP is initially SDC app, local HQ DMZ test service can be an extra container or separate staged instance. VPCS cannot test HTTPS; use Linux client container for application tests. Do not run full topology until measured RAM permits.

## First activation
CORE-1, CORE-2, ACCESS-1, PC-ADMIN, PC-REV, PC-CITIZEN (6 nodes; ~1.5 GiB configured switch memory). Add ACCESS-2 for redundancy testing. Start routers in WAN module. No firewall or Linux image required for first L2 module. Save and stop idle groups.
