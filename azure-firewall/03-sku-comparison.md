# 03 - Azure Firewall SKU Comparison
 
> **Goal of this note:** compare Basic, Standard and Premium side by side, and know which one to pick.
>
> ⬅️ Previous: [02 - Features](02-features.md)
 
---
 
## 🚗 Simple analogy
 
Think of the three SKUs like **security for three kinds of buildings**:
 
| SKU | Like... | Best for |
|---|---|---|
| **Basic** | A small shop with one guard | Small and medium businesses, low traffic |
| **Standard** | An office tower with a security team and a "known criminals" list | Most company workloads |
| **Premium** | A bank: guards also open and check every parcel | Sensitive and regulated environments (payments, healthcare) |
 
---
 
## 📝 Official one-line summary (Microsoft)
 
| SKU | In one line |
|---|---|
| **Basic** | Essential protection for small/medium businesses, throughput up to 250 Mbps |
| **Standard** | L3–L7 filtering with autoscaling up to 30 Gbps, plus threat intelligence, DNS proxy, custom DNS and web categories |
| **Premium** | For highly sensitive apps like payment processing; adds advanced threat protection such as TLS inspection and IDPS |
 
---
 
## 📋 Feature comparison

### 🧱 Core firewall capabilities
 
| Feature | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| Stateful firewall (5-tuple rules) | ✅ | ✅ | ✅ |
| Network address translation (SNAT + DNAT) | ✅ | ✅ | ✅ |
| Built-in high availability | ✅ | ✅ | ✅ |
| Availability zones | ✅ | ✅ | ✅ |
 
> 💡 **5-tuple** = the 5 things a network rule checks: source IP, source port,
> destination IP, destination port, protocol.
 
### 🔍 Filtering and inspection
 
| Feature | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| Application rules: filter by website name for HTTP/S and SQL | ✅ | ✅ | ✅ |
| Network rules (IP, port, protocol) | ✅ | ✅ | ✅ |
| Website names in network rules (all ports and protocols) | ❌ | ✅ | ✅ |
| Web categories (e.g. block social media) | ❌ | ✅ | ✅ |
| URL filtering (full path, e.g. `site.com/news`) | ❌ | ❌ | ✅ |
| TLS inspection for outbound traffic | ❌ | ❌ | ✅ |
| TLS inspection for inbound traffic | ❌ | ❌ | Use Application Gateway |
 
### 🛡️ Threat protection
 
| Feature | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| Threat intelligence (known bad IPs/domains) | Alert only | Alert and Deny | Alert and Deny |
| IDPS (intrusion detection and prevention) | ❌ | ❌ | ✅ |
 
### 🌐 DNS
 
| Feature | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| DNS proxy + custom DNS | ❌ | ✅ | ✅ |
 
### ⚡ Performance and scale
 
| Feature | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| Max throughput (autoscale as traffic grows) | 250 Mbps | 30 Gbps | 100 Gbps |
| Fat flow (one single connection) | N/A | 1 Gbps | 10 Gbps |
 
> 💡 **Fat flow** = the most traffic a *single* connection can carry
> (for example, one big file transfer).
 
### 🧑‍💼 Management and monitoring
 
| Feature | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| Central management with Firewall Manager | ✅ | ✅ | ✅ |
| Policy analytics (how rules are used over time) | ✅ | ✅ | ✅ |
| Full logging, incl. SIEM (e.g. Microsoft Sentinel) | ✅ | ✅ | ✅ |
| Service tags and FQDN tags | ✅ | ✅ | ✅ |
| DevOps (REST, PowerShell, CLI, templates, Terraform) | ✅ | ✅ | ✅ |
 
### 🔌 Advanced networking
 
| Feature | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| Multiple public IP addresses | ✅ | Up to 250 | Up to 250 |
| Forced tunneling | ✅ | ✅ | ✅ |
| Deploy without a public IP (forced tunnel mode) | ❌ | ✅ | ✅ |
 
### 📜 Compliance
 
| Feature | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| Certifications (PCI, SOC, ISO) | ✅ | ✅ | ✅ |
| Extra capabilities for PCI DSS payment environments | ❌ | ❌ | ✅ |
 
> 🆕 **Preview:** an optional **AI Security add-on** is available for **Premium**.
>
> 💡 For what each feature means, see [02 - Features](02-features.md).
 
---
 
## ⚙️ Scaling at a glance
 
| | Basic | Standard | Premium |
|---|:---:|:---:|:---:|
| Scaling | Fixed (2 instances) | Autoscale | Autoscale |
| Max throughput | 250 Mbps | 30 Gbps | 100 Gbps |
 
---
 
## 🛠️ Deployment differences
 
| | Basic | Standard | Premium |
|---|---|---|---|
| Subnets needed | `AzureFirewallSubnet` **+** `AzureFirewallManagementSubnet` | `AzureFirewallSubnet` | `AzureFirewallSubnet` |
| Rules managed with | Firewall Policy | Firewall Policy or classic rules | Firewall Policy |
| Extra setup | Management public IP | - | CA certificate in Key Vault (for TLS inspection) |
 
> 💡 Microsoft recommends **Firewall Policy** for all new deployments. Classic rules are the older way.
 
---
 
## 💰 Cost
 
Every SKU has **two charges**:
 
| Charge | What it means | Analogy |
|---|---|---|
| **Deployment** | Fixed price per firewall, per hour (even when idle) | Rent for the guard's desk |
| **Data processing** | Price per GB of traffic the firewall processes | Paying the guard per visitor checked |
 
Cost goes up from **Basic → Standard → Premium**, and rates vary by region.
 
✅ **Microsoft's advice:** choose the **lowest SKU that meets your security and throughput needs**.
 
- 💲 Exact prices: [Azure Firewall pricing](https://azure.microsoft.com/pricing/details/azure-firewall/)
- 🧮 Estimate your own cost: [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)
 
> 🧪 **For labs:** delete the firewall after practice, or stop (deallocate) it.
> See [01 - What is Azure Firewall?](01-what-is-azure-firewall.md#good-to-know).
 
---
 
## 🔄 Changing SKU later
 
| Change | Supported? | How |
|---|---|---|
| Standard → Premium | ✅ | **Change SKU** in the portal, PowerShell or Terraform. No downtime. |
| Premium → Standard | ✅ | Same, but first remove Premium-only features (TLS inspection, IDPS deny mode, URL filtering) |
| Standard or Premium → Basic | ⚠️ | PowerShell or Terraform only |
| Basic → Standard or Premium | ⚠️ | Not with Change SKU. Needs a migration (redeploy, or stop/start). |
 
> 💡 **Tip:** if you might grow, start with **Standard**, not Basic. Moving up from Basic is harder.
 
---
 
## 🤔 Which one should I choose?
 
Microsoft has an official flow chart in the
[Choose the right SKU](https://learn.microsoft.com/azure/firewall/choose-firewall-sku#flow-chart)
article. Here's a simple text version:
 
```text
Do you need TLS inspection, IDPS or full URL filtering?
 ├── Yes → Premium
 └── No
      │
      Do you need DNS proxy, FQDNs in network rules, web categories,
      threat intel blocking, or more than 250 Mbps?
       ├── Yes → Standard
       └── No → Basic
```
 
| Scenario | Pick |
|---|---|
| Small dev/test environment, low traffic | Basic |
| Typical company hub-and-spoke network | Standard |
| Payment, banking or healthcare workloads | Premium |
| Need to inspect encrypted (HTTPS) traffic | Premium |
 
---
 
## ✅ Key takeaways
 
1. **Basic:** essentials only, fixed 250 Mbps, threat intel alerts but can't block.
2. **Standard:** the usual choice; adds DNS proxy, web categories, threat intel blocking, up to 30 Gbps.
3. **Premium:** adds TLS inspection, IDPS and URL filtering, up to 100 Gbps.
4. Standard ↔ Premium switch is easy; moving up from Basic is not.
 
---
 
## 📚 References (Microsoft Learn)
 
- [Choose the right Azure Firewall SKU](https://learn.microsoft.com/azure/firewall/choose-firewall-sku)
- [Azure Firewall features by SKU](https://learn.microsoft.com/azure/firewall/features-by-sku)
- [Change Azure Firewall SKU](https://learn.microsoft.com/azure/firewall/change-sku)
- [Azure Firewall Basic features](https://learn.microsoft.com/azure/firewall/basic-features)
- [Azure Firewall pricing](https://azure.microsoft.com/pricing/details/azure-firewall/)
- [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)
 
---
