# What is Azure Virtual Network (VNet)?

A VNet is your own private network in Azure. It lets Azure resources communicate securely with each other, with on-premises networks, and with the internet.

> **Think of it like this:** A VNet is an office building. Subnets are the floors, NSGs are the guards on each floor, and route tables are the signboards showing which way to go.

- **One region:** a VNet lives in one region, but covers all its availability zones
- **Isolated:** two VNets cannot talk until you connect them
- **Layer 3:** a VNet works at the network layer, so it uses IP addresses to send traffic to the right place
- **Free:** the VNet costs nothing; peering traffic, gateways and NAT Gateway are charged

## Building blocks

| Part | What it does | Example |
|---|---|---|
| Address space | The VNet's private IP range, written as a CIDR block | `10.10.20.0/24` |
| Subnet | A range of IPs inside the VNet; divides it into smaller parts | `10.10.20.0/26` |
| NIC | Connects a VM to a subnet | Gives the VM `10.10.20.4` |
| NSG | Allows or denies traffic by IP, port and protocol | Allow RDP only from the hub |
| Route table (UDR) | Changes the path traffic takes | Send `0.0.0.0/0` to the firewall |

## IP ranges for a VNet

Each VNet has its own **CIDR** (Classless Inter-Domain Routing) block. Use the private ranges from RFC 1918 and RFC 6598.

**Ranges to use**

| Range | CIDR | Defined in |
|---|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | RFC 1918 |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | RFC 1918 |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | RFC 1918 |
| `100.64.0.0` – `100.127.255.255` | `100.64.0.0/10` | RFC 6598 (shared address space / CGNAT) |

**Ranges you cannot use**

| CIDR | Reserved for |
|---|---|
| `224.0.0.0/4` | Multicast |
| `255.255.255.255/32` | Broadcast |
| `127.0.0.0/8` | Loopback |
| `169.254.0.0/16` | Link-local |
| `168.63.129.16/32` | Azure internal DNS |

## Reserved IPs in each subnet

Azure reserves **5 IPs in every subnet**: the first 4 and the last 1. Example for `10.10.20.0/24`:

| IP | Reserved for | What it is |
|---|---|---|
| `.0` | Network address | Identifies the subnet itself, like the name of a street |
| `.1` | Default gateway | The exit door: traffic leaving the subnet goes through it |
| `.2`, `.3` | Azure DNS | Maps Azure DNS IPs to the VNet space; DNS turns names into IPs |
| `.255` | Broadcast address | Normally used to message every device at once; reserved, but VNets don't support broadcast |

So the first usable IP is `.4`, and a `/24` gives 251 usable IPs (256 − 5). The smallest subnet allowed is `/29`, with 3 usable IPs.

## Quick summary

- VNet = private network, subnet = a slice of it
- NSG decides **if** traffic is allowed; route table decides **where** it goes
- Peering joins VNets, VPN Gateway joins on-premises
- Plan IP ranges early and never overlap them

## Resources

- [Virtual Network overview](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview)
- [Virtual Network FAQ](https://learn.microsoft.com/azure/virtual-network/virtual-networks-faq)
- [VNet peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
- [Default outbound access](https://learn.microsoft.com/azure/virtual-network/ip-services/default-outbound-access)

---

Next: [Features →](02-features.md)
