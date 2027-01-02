# VNet Features

| Feature | In simple words |
|---|---|
| VNet peering | Joins two VNets privately, in the same region or across regions |
| Gateway transit | Lets a spoke use the hub's VPN gateway to reach on-premises |
| Service endpoint | Lets a subnet reach an Azure service over Microsoft's network |
| Private endpoint | Gives an Azure service a private IP inside your VNet |
| NAT Gateway | Gives a subnet outbound internet through a fixed public IP |
| Private subnet | No automatic internet access; you must choose an outbound method |

## VNet peering

Connects VNets directly over Microsoft's private backbone network.

| Type | Connects |
|---|---|
| Local peering | VNets in the same Azure region |
| Global peering | VNets in different Azure regions |

## How traffic is decided

| Question | Answer |
|---|---|
| Which NSG rule wins? | The lowest priority number that matches |
| No custom NSG rule matches? | Default rules apply: allow inside the VNet, deny inbound from the internet |
| Which route wins? | The most specific one, so `/24` beats `/16` |
| Same prefix in two routes? | UDR first, then BGP, then system route |

## Common mistakes

| Mistake | Remember |
|---|---|
| Overlapping IP ranges | VNets with overlapping ranges cannot be peered, so plan IPs first |
| Expecting spokes to talk through peering | Peering is not transitive: A–B and B–C does not give A–C |
| Expecting internet access by default | VNets created with API versions after 31 March 2026 use private subnets by default |

---

[← What is a VNet?](01-what-is-virtual-network.md) | Next: [Comparison →](03-comparison.md)
