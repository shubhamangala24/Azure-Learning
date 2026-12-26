# 🔥 What is Azure Firewall?
 
➡️ Next: [02 - Features](02-features.md)

## In one line
Azure Firewall is a **managed, cloud-based firewall** from Microsoft that protects
resources in your Azure Virtual Networks (VNets) by controlling and monitoring
the traffic going **in** and **out**.
- It's a fully **stateful** FWaaS (Firewall-as-a-Service): it remembers connections,
  so if traffic goes out, the reply is automatically allowed back in
- Inspects both **E-W** (between Azure VNets / on-premises) and **N-S**
  (to and from the internet) traffic
- **Built-in high availability** (all SKUs) and **autoscaling** (Standard & Premium)
- Provides **L3–L7 filtering** with threat intelligence

## Simple analogy
Think of your VNet as an office building. Azure Firewall is the **security desk
at the entrance**: every visitor (traffic) is checked against a list of rules
before being allowed in or out.

## Why use it?
- Control which traffic is **allowed or denied** (L3–L7 filtering):
  - **L3 (Network)** – filters by IP address and protocol. Eg: allow/block an IP, block ICMP
  - **L4 (Transport)** – filters by port and TCP/UDP. Eg: allow only 443
  - **L7 (Application)** – filters by domain name (FQDN), eg `www.google.com`,
    and by web categories (eg: block social media).
    Full URL filtering, eg `www.google.com/news`, needs **Premium**
- Block known **malicious IPs and domains** using Microsoft threat intelligence
- **Log** all traffic for monitoring and troubleshooting
- **Fully managed**: no VMs to patch, high availability is built in

## Where does it sit?
Usually in a **hub VNet** (hub-and-spoke design). Other VNets (spokes) send their
traffic through the firewall using **route tables (UDRs)** that point to the
firewall's private IP.

```text
Internet  ⇄  Azure Firewall (Hub VNet)  ⇄  Spoke VNets (VMs, apps)
```

## SKUs (quick view)
| SKU | Best for | Key point |
|---|---|---|
| **Basic** | Small businesses | Lower throughput, fewer features |
| **Standard** | Most workloads | L3–L7 filtering and threat intelligence |
| **Premium** | Sensitive / regulated environments | Adds IDPS and TLS inspection |

➡️ Detailed comparison in [03 - SKU Comparison](03-sku-comparison.md)

## Azure Firewall vs NSG
| | NSG | Azure Firewall |
|---|---|---|
| Scope | Subnet / NIC | Whole network (central) |
| Filters by | IP, port, protocol | IP, port, protocol **+ website names (FQDNs)** |
| Threat intelligence | ❌ | ✅ |
| Cost | Free | Paid (hourly + data processed) |

💡 They work **together**: NSGs for basic subnet-level rules, Firewall for
central, advanced control.

## Good to know
- It must be deployed in a subnet named exactly **`AzureFirewallSubnet`**
  (at least /26)
- It needs a **public IP** address
- It's billed per hour even when idle, so **delete lab resources** after practice,
  or **stop (deallocate) it with Azure PowerShell using below command**

```powershell
$azfw = Get-AzFirewall -Name "FW-Name" -ResourceGroupName "RG-Name"
$azfw.Deallocate()
Set-AzFirewall -AzureFirewall $azfw
```

> ⚠️ Note down the public IP name before stopping. You need it to start the
> firewall again with `$azfw.Allocate($vnet, $pip)`.

## 📖 References
- [What is Azure Firewall? – Microsoft Learn](https://learn.microsoft.com/azure/firewall/overview)
- [Introduction to Azure Firewall – Learn module](https://learn.microsoft.com/training/modules/introduction-azure-firewall/)
- [How to stop and start Azure Firewall – FAQ](https://learn.microsoft.com/azure/firewall/firewall-faq)
