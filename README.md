Multi-Site Enterprise Network Lab (Cisco Packet Tracer)

A multi-site enterprise campus network lab designed and simulated in Cisco Packet Tracer to demonstrate structured VLSM subnetting, collapsed-core campus switching, gateway and link redundancy, OSPF dynamic routing, NAT/PAT, SSH hardening, and ACL policy enforcement.

Architecture Overview

The topology models an enterprise environment spanning HQ, Branch A, and Branch B, connected to a simulated ISP edge:

HQ Campus (Collapsed Core):

Distribution / Core Layer 3 switches: DSW1, DSW2 (static EtherChannel Po1 across Fa0/23–Fa0/24, HSRP active/standby gateways, Rapid PVST+)

Access Layer 2 switches: ASW1, ASW2 (VLAN segmentation, 802.1Q trunking with Native VLAN 99, redundant uplinks)

Core edge router: R-HQ (WAN/branch/distribution routing, PAT to ISP, default route origination)

Branch Sites:

Branch A: R-A (router-on-a-stick subinterfaces) and SW-A serving PC-A1 and PC-A2

Branch B: R-B (router-on-a-stick subinterfaces) and SW-B serving PC-B1 and PC-B2

External / Edge Simulation:

ISP router and INET-SRV (198.51.100.10) for outbound internet/PAT testing

Key Technologies & Design Highlights

Addressing & Segmentation: VLSM subnetting across HQ VLANs (10 MGMT, 20 STAFF, 30 IT, 40 SERVERS, 50 GUEST, 99 NATIVE), branch subnets, and /30 point-to-point links (Addressing-Table.pdf).

Switching, Trunking & Redundancy: 802.1Q trunks with Native VLAN 99, static EtherChannel Po1 (mode on) between DSW1 and DSW2, Rapid PVST+ loop prevention, and HSRP (DSW1 Active with preempt and priority 110; DSW2 Standby with priority 100).

Dynamic Routing: Single-area OSPF (Area 0) across routers and HQ distribution switches, equal-cost paths to HQ subnets, and default route propagation (O*E2 0.0.0.0/0).

Security & Edge Services: PAT translation to 203.0.113.2 on R-HQ, SSHv2 remote management with Telnet disabled, and ACLs enforcing guest/staff/server/management isolation.

Repository Structure

README.md — Project overview, topology summary, and documentation index.

topology.png — Visual network topology diagram with interfaces, /30 links, and Po1 bundle details.

Addressing-Table.pdf — VLSM addressing plan, VLANs, gateways, and subnet allocations.

Enterprise-Network-Lab.pkt — Complete Cisco Packet Tracer simulation file.

Verification-Guide.pdf — Expected CLI outputs, ACL test matrix, and Layer 1–7 troubleshooting guide.

Verification & Troubleshooting

Baseline commands, expected protocol states, and fault-isolation steps are documented in Verification-Guide.pdf, covering:

Interface status (show ip interface brief)

OSPF adjacencies and routing tables (show ip ospf neighbor, show ip route ospf, show ip route static)

HSRP states and failover behavior (show standby brief)

EtherChannel bundling (show etherchannel summary), 802.1Q trunks (show interfaces trunk), VLANs (show vlan brief), and Rapid PVST+ (show spanning-tree vlan 10)

NAT/PAT translations (show ip nat translations), SSHv2 access (show ip ssh), DHCP leases, and end-to-end ping / ACL PASS & FAIL checks
