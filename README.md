# Multi-Site Enterprise Network Lab (Cisco Packet Tracer)

A multi-site enterprise campus network simulated in Cisco Packet Tracer, built to demonstrate VLSM subnetting, collapsed-core switching, gateway and link redundancy, OSPF routing, NAT/PAT, SSHv2 hardening, and ACL policy enforcement.

![Network Topology](./topology.png)

## Network Topology

- **HQ Campus (Collapsed Core)**
  - **Distribution / Core (L3):** `DSW1`, `DSW2` — static EtherChannel `Po1` (`Fa0/23`–`Fa0/24`), HSRP active/standby gateways, Rapid PVST+
  - **Access (L2):** `ASW1`, `ASW2` — VLAN segmentation, 802.1Q trunks (Native VLAN 99), redundant uplinks
  - **Edge Router:** `R-HQ` — WAN, branch, and distribution routing; PAT to ISP; default route origination
- **Branch A:** `R-A` (802.1Q subinterfaces) and `SW-A` (`PC-A1`, `PC-A2`)
- **Branch B:** `R-B` (802.1Q subinterfaces) and `SW-B` (`PC-B1`, `PC-B2`)
- **ISP Edge:** `ISP` router and `INET-SRV` (`198.51.100.10`) for outbound internet and PAT testing

## Technologies Implemented

- **IP Addressing:** VLSM subnets across HQ VLANs (`10 MGMT`, `20 STAFF`, `30 IT`, `40 SERVERS`, `50 GUEST`, `99 NATIVE`), branch LANs, and `/30` point-to-point links.
- **Switching & Redundancy:** 802.1Q trunking (Native VLAN 99), static EtherChannel `Po1` (`mode on`), Rapid PVST+ loop prevention, and HSRP (`DSW1` Active with priority 110 and `preempt`; `DSW2` Standby with priority 100).
- **Routing:** Single-area OSPF (Area 0) across routers and HQ distribution switches, equal-cost paths to HQ subnets, and default route advertisement (`O*E2 0.0.0.0/0`).
- **Security & Edge:** PAT translation to `203.0.113.2` on `R-HQ`, SSHv2 enabled with Telnet disabled, and ACLs isolating guest, staff, server, and management traffic.

## Files in This Repository

- `README.md` — Project overview, topology summary, and documentation guide.
- `topology.png` — Visual topology with interfaces, `/30` subnets, and `Po1` bundle.
- `Addressing-Table.pdf` — VLSM addressing plan, VLANs, gateways, and subnet allocations.
- `Enterprise-Network-Lab.pkt` — Complete Cisco Packet Tracer lab file.
- `Verification-Guide.pdf` — Expected CLI outputs, ACL test matrix, and troubleshooting steps.

## Verification & Troubleshooting

`Verification-Guide.pdf` covers baseline checks, expected protocol states, and fault isolation across:

- **Interfaces & Routing:** `show ip interface brief`, `show ip ospf neighbor`, `show ip route ospf`, `show ip route static`
- **Switching & Redundancy:** `show standby brief`, `show etherchannel summary`, `show interfaces trunk`, `show vlan brief`, `show spanning-tree vlan 10`
- **Services & Security:** `show ip nat translations`, `show ip ssh`, DHCP address assignments, and ping / ACL `PASS` & `FAIL` tests
