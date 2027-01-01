# 🧪 Azure Firewall Labs
 
⬅️ Back to [Azure Firewall notes](../01-what-is-azure-firewall.md)
 
Each lab tests **one feature** and shows how it works, with screenshots.
The environment below is already in place.
 
## 🗺️ Lab environment
 
![Lab environment: on-prem, hub with Azure Firewall, and spoke](../images/lab-environment.png)
 
| Network | Address space | Subnets | What's inside |
|---|---|---|---|
| **On-prem** `onprem-vnet` | `192.168.10.0/24` | `GatewaySubnet` 192.168.10.0/26 · `vm-subnet` 192.168.10.64/26 | `onprem-vpn` gateway · `onprem-vm` **192.168.10.68** |
| **Hub** `hub-vnet` | `10.10.10.0/24` | `GatewaySubnet` 10.10.10.0/26 · `AzureFirewallSubnet` 10.10.10.64/26 | `hub-vpn` gateway · **Azure Firewall (Premium) 10.10.10.68** |
| **Spoke** `spoke-vnet` | `10.10.20.0/24` | `vm-subnet` 10.10.20.0/26 | `spoke-vm`: Windows, **10.10.20.4**, no public IP |
 
**How they connect:**
- On-prem ⇄ Hub: **site-to-site VPN**
- Hub ⇄ Spoke: **VNet peering**
- Route tables send all traffic **through the firewall**

### 🛣️ Route tables
 
| Route table on | Destination | Next hop |
|---|---|---|
| Spoke `vm-subnet` | `0.0.0.0/0` (internet) | Virtual appliance → `10.10.10.68` |
| Spoke `vm-subnet` | `192.168.10.0/24` (on-prem) | Virtual appliance → `10.10.10.68` |
| Hub `GatewaySubnet` | `10.10.20.0/24` (spoke) | Virtual appliance → `10.10.10.68` |

## 📋 Labs
 
| # | Lab | What you'll prove | SKU |
|---|---|---|---|
| 01 | [DNAT rules](lab-01-dnat-rules.md) | RDP to a private VM through the firewall's public IP | All |
| 02 | [Network rules](lab-02-network-rules.md) | Allow on-prem ⇄ spoke traffic over VPN, through the firewall | All |
| 03 | [Application rules](lab-03-application-rules.md) | Allow `*.microsoft.com`, everything else blocked | All |
| 04 | [Web categories](lab-04-web-categories.md) | Block a whole category (Social networking) | Standard+ |
| 05 | [Threat intelligence](lab-05-threat-intelligence.md) | Block a known malicious domain | Deny: Standard+ |
| 06 | [DNS proxy](lab-06-dns-proxy.md) | VM uses the firewall for DNS; see DNS logs | Standard+ |
| 07 | [TLS inspection](lab-07-tls-inspection.md) | Firewall decrypts HTTPS and sees the full URL | Premium |
| 08 | [IDPS](lab-08-idps.md) | Firewall detects and blocks an attack pattern | Premium |

---
