# BGP EVPN-VXLAN Data Center Fabric Lab (EVE-NG)

A working spine-leaf BGP EVPN-VXLAN fabric built on EVE-NG, running on GCP. I built it to put what I'd learned from courses and reading into practice, and I'm sharing it in case it helps someone else who is learning. Everything here is a lab, so feedback and better ideas are very welcome.

![Topology](topology.png)

## What's in the lab

- 2 spines and 4 leaves (two MLAG pairs), plus 1 colo/border leaf
- eBGP IPv4 underlay with BFD and ECMP
- iBGP EVPN overlay with the spines acting as route reflectors
- VXLAN with symmetric IRB: L2VNIs plus one L3VNI in a single VRF
- Anycast gateway (`.254`) on the leaves
- Two customer handoff types on the border leaf: L2-only and L3 with BGP

## Lab environment

| Component | Platform |
|---|---|
| Hypervisor | EVE-NG hosted in GCP |
| Spines, leaves, colo leaf | Arista vEOS-lab, EOS 4.33.1.1F |
| SERVER-1, SERVER-2, CUSTOMER-2 | Cisco IOL (IOS 15.2) |
| PC-1, PC-2, CUSTOMER-1 | VPCS |

Vendor images are licensed and are not included in this repo.

## Repo layout

```
.
├── README.md
├── topology.png
├── configs/
│   ├── SPINE-1.txt
│   ├── SPINE-2.txt
│   ├── LEAF-3.txt
│   ├── LEAF-4.txt
│   ├── LEAF-5.txt
│   ├── LEAF-6.txt
│   ├── COLO-LEAF.txt
│   ├── SERVER-1.txt
│   ├── SERVER-2.txt
│   └── CUSTOMER-2.txt
└── eve-ng/            (optional: exported lab file)
```

## Design

### Underlay (eBGP)

Both spines share AS 65000. Every leaf has its own AS, including the members of each MLAG pair.

| Device | Role | BGP AS | Loopback0 | VTEP source |
|---|---|---|---|---|
| SPINE-1 | Spine | 65000 | 1.1.1.1 | n/a |
| SPINE-2 | Spine | 65000 | 2.2.2.2 | n/a |
| LEAF-3 | Leaf (MLAG pair A) | 65003 | 3.3.3.3 | Loopback1 10.34.34.254 (shared with LEAF-4) |
| LEAF-4 | Leaf (MLAG pair A) | 65004 | 4.4.4.4 | Loopback1 10.34.34.254 (shared with LEAF-3) |
| LEAF-5 | Leaf (MLAG pair B) | 65005 | 5.5.5.5 | Loopback1 10.56.56.254 (shared with LEAF-6) |
| LEAF-6 | Leaf (MLAG pair B) | 65006 | 6.6.6.6 | Loopback1 10.56.56.254 (shared with LEAF-5) |
| COLO-LEAF | Border leaf | 65010 | 10.10.10.10 | Loopback0 10.10.10.10 |

Point-to-point /31 links:

| Link | Spine side | Leaf side |
|---|---|---|
| SPINE-1 Eth1 to LEAF-3 Eth1 | 10.13.13.0/31 | 10.13.13.1/31 |
| SPINE-1 Eth2 to LEAF-4 Eth1 | 10.14.14.0/31 | 10.14.14.1/31 |
| SPINE-1 Eth3 to LEAF-5 Eth1 | 10.15.15.0/31 | 10.15.15.1/31 |
| SPINE-1 Eth4 to LEAF-6 Eth1 | 10.16.16.0/31 | 10.16.16.1/31 |
| SPINE-1 Eth5 to COLO-LEAF Eth1 | 10.100.100.0/31 | 10.100.100.1/31 |
| SPINE-2 Eth1 to LEAF-3 Eth2 | 10.23.23.0/31 | 10.23.23.1/31 |
| SPINE-2 Eth2 to LEAF-4 Eth2 | 10.24.24.0/31 | 10.24.24.1/31 |
| SPINE-2 Eth3 to LEAF-5 Eth2 | 10.25.25.0/31 | 10.25.25.1/31 |
| SPINE-2 Eth4 to LEAF-6 Eth2 | 10.26.26.0/31 | 10.26.26.1/31 |
| SPINE-2 Eth5 to COLO-LEAF Eth2 | 10.200.200.0/31 | 10.200.200.1/31 |

Loopbacks and VTEP loopbacks are advertised into the underlay with `network` statements. BFD runs at 1000 ms x 3 on both underlay and overlay sessions, and `maximum-paths 2` gives ECMP across both spines.

### Overlay (iBGP EVPN)

- Overlay AS is 65530. Each device uses `local-as 65530 no-prepend replace-as` on the overlay peer group, so EVPN sessions look like iBGP while the underlay keeps unique per-device ASNs.
- Sessions are loopback to loopback (`update-source Loopback0`) with `send-community extended`.
- The spines are route reflectors for every leaf and the colo leaf. Each leaf peers with 1.1.1.1 and 2.2.2.2.

### MLAG

| Pair | Members | Domain | Peer-link | MLAG VLAN 999 addressing |
|---|---|---|---|---|
| A | LEAF-3, LEAF-4 | 1 | Port-Channel999 (Eth3-4) | 169.254.254.0/31 and 169.254.254.1/31 |
| B | LEAF-5, LEAF-6 | 1 | Port-Channel999 (Eth3-4) | 10.254.254.2/31 and 10.254.254.3/31 |

Each server connects with an LACP port-channel to both leaves in its pair (Port-Channel10, `mlag 10`, on Eth7). Each pair shares one VTEP address on Loopback1.

### VLANs, VNIs and subnets

All tenant SVIs live in `CUSTOMER_VRF` (L3VNI 100001, route-target 65530:100, RD = Loopback0 address:100).

| VLAN | Purpose | VNI | Subnet | Present on |
|---|---|---|---|---|
| 10 | Servers (stretched L2, anycast gateway) | 100010 | 192.168.10.0/24, gateway .254 | LEAF-3, 4, 5, 6 |
| 20 | PC-1 | none (routed via the VRF) | 192.168.20.0/24, gateway .254 | LEAF-3, 4 |
| 30 | PC-2 | none (routed via the VRF) | 192.168.30.0/24, gateway .254 | LEAF-5, 6 |
| 2030 | CUSTOMER-1, L2 only | 102030 | 172.16.100.0/24 | LEAF-3, 4, 5, 6 and COLO-LEAF |
| 3030 | CUSTOMER-2, L3 handoff | local to COLO-LEAF | 172.16.200.0/30 | COLO-LEAF |

Leaf SVI addresses (the anycast gateway is `.254` in each subnet):

| SVI | LEAF-3 | LEAF-4 | LEAF-5 | LEAF-6 |
|---|---|---|---|---|
| Vlan10 | 192.168.10.1 | 192.168.10.2 | 192.168.10.3 | 192.168.10.4 |
| Vlan20 | 192.168.20.1 | 192.168.20.2 | n/a | n/a |
| Vlan30 | n/a | n/a | 192.168.30.1 | 192.168.30.2 |

### Border leaf (COLO-LEAF)

- **Customer-1, L2 only:** Eth3 is an access port in VLAN 2030 (VNI 102030). The VLAN is stretched to the servers' VLAN 2030 interfaces, so CUSTOMER-1 and the servers share 172.16.100.0/24 with no gateway on the fabric.
- **Customer-2, L3 with BGP:** Eth4 is an access port in VLAN 3030. COLO-LEAF has an SVI in `CUSTOMER_VRF` (172.16.200.1/30) and peers eBGP with CUSTOMER-2 (AS 3030, 172.16.200.2). CUSTOMER-2 peers with AS 65530 on the fabric side and advertises 200.10.10.1/32, 200.20.20.1/32 and 200.30.30.1/32.

## Endpoints

| Node | Attached to | Addressing |
|---|---|---|
| SERVER-1 | LEAF-3 Eth7 (e0/0) and LEAF-4 Eth7 (e0/1), LACP trunk | Vlan10 192.168.10.100/24 (gateway .254), Vlan2030 172.16.100.1/24 |
| SERVER-2 | LEAF-5 Eth7 (e0/0) and LEAF-6 Eth7 (e0/1), LACP trunk | Vlan10 192.168.10.200/24 (gateway .254), Vlan2030 172.16.100.2/24 |
| PC-1 (VPCS) | LEAF-4 Eth8, VLAN 20 | 192.168.20.100/24, gateway 192.168.20.254 |
| PC-2 (VPCS) | LEAF-6 Eth8, VLAN 30 | 192.168.30.100/24, gateway 192.168.30.254 |
| CUSTOMER-1 (VPCS) | COLO-LEAF Eth3, VLAN 2030 | 172.16.100.100/24, no gateway |
| CUSTOMER-2 (IOL) | COLO-LEAF Eth4, VLAN 3030 | 172.16.200.2/30, BGP AS 3030 |

The VPCS nodes have no config file. Set them up from their consoles:

```
PC-1> ip 192.168.20.100/24 192.168.20.254
PC-1> save

PC-2> ip 192.168.30.100/24 192.168.30.254
PC-2> save

CUSTOMER-1> ip 172.16.100.100/24
CUSTOMER-1> save
```

## Getting started

1. Build the topology in EVE-NG and wire it as shown in the diagram (or import the lab file from `eve-ng/` if included).
2. Start the nodes and paste each file from `configs/` into the matching device. On the Arista nodes, paste in configuration mode (the `show run` header lines are comments). On the IOL nodes, drop the first few header lines (`Building configuration...`, `Current configuration...`) before pasting.
3. Configure the VPCS nodes as shown above.
4. Give BGP a minute to converge, then verify.

## Verification

Underlay and overlay sessions:

```
show ip bgp summary
show bgp evpn summary
show bfd peers
```

VXLAN state:

```
show interfaces vxlan 1
show vxlan vtep
show vxlan vni
show vxlan address-table
```

EVPN routes:

```
show bgp evpn route-type imet
show bgp evpn route-type mac-ip
show bgp evpn route-type ip-prefix ipv4
```

MLAG and routing:

```
show mlag
show mlag interfaces
show ip route vrf CUSTOMER_VRF
```

## Things to try

- Ping SERVER-1 to SERVER-2 on VLAN 10 (`192.168.10.200`) to see L2 stretched across racks.
- Ping between the servers on VLAN 2030 (`172.16.100.2`) and from CUSTOMER-1 to the servers.
- Ping PC-1 to PC-2 to see inter-VLAN routing through the VRF.
- On a leaf, run `show ip route vrf CUSTOMER_VRF` and look for CUSTOMER-2's 200.x.x.x prefixes. On CUSTOMER-2, run `show ip bgp` to see what it receives from the fabric.
- Shut a spine uplink, a whole spine, or one MLAG peer and watch BFD, ECMP and the EVPN tables react.

## Ideas to extend the lab

- EVPN multihoming (ESI-LAG) in place of MLAG
- Multi-site / DCI
- A firewall in the path

## Credits

Thanks to Brian McGahan (INE) and Knox Hutchinson (CBT Nuggets) for their VXLAN EVPN courses.

## Feedback

I'm still learning. If you spot something that could be cleaner, or you've solved something a better way, please open an issue or a pull request.
