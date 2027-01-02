# VNet Comparisons

## VNet vs VLAN

| | VNet | VLAN |
|---|---|---|
| Where | Azure cloud | Physical on-premises switches |
| Layer | Layer 3 (software-defined network) | Layer 2 (logical broadcast domain) |
| Broadcast | Not supported | Supported |

## VNet peering vs VPN Gateway

| | VNet peering | VPN Gateway |
|---|---|---|
| Connects | VNet to VNet | On-premises to Azure, or VNet to VNet |
| Path | Microsoft network | Encrypted tunnel, usually over the internet |
| Speed | Fast, low delay | Limited by the gateway SKU |
| Use when | Both sides are in Azure | One side is outside Azure |

## NSG vs Azure Firewall

| | NSG | Azure Firewall |
|---|---|---|
| Protects | A subnet or NIC | The whole network, from a hub |
| Filters by | IP, port, protocol | Those, plus website names and threat intelligence |
| Cost | Free | Paid |
| Use when | Basic control on each subnet | Central control and inspection |

Use both together: see [Azure Firewall](../azure-firewall/01-what-is-azure-firewall.md).

## Service endpoint vs Private endpoint

| | Service endpoint | Private endpoint |
|---|---|---|
| Service is reached on | Its public IP | A private IP in your VNet |
| Works from on-premises | Not by default | Yes, over VPN or ExpressRoute |
| Cost | Free | Paid |

---

[← Features](02-features.md) | Next: [Labs →](labs/README.md)
