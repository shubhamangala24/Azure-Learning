# 02 - Azure Firewall Features
 
> **Goal of this note:** understand what each Azure Firewall feature does, in simple words, and which SKU (Basic, Standard, Premium) you need for it.
>
> ⬅️ Previous: [01 - What is Azure Firewall?](01-what-is-azure-firewall.md) | ➡️ Next: [03 - SKU Comparison](03-sku-comparison.md)
 
---
 
## 🏢 The big picture (analogy)
 
Think of Azure Firewall as the **security desk at the entrance of an office building**:
 
| Office building | Azure Firewall |
|---|---|
| The building | Your virtual network (VNet) |
| Security guard at the front desk | Azure Firewall |
| Rule book the guard follows | Firewall rules (inside a Firewall Policy) |
| Receptionist who sends visitors to the right room | DNAT rules |
| List of known criminals at the desk | Threat intelligence |
| Guard who opens and checks parcels | TLS inspection + IDPS (Premium) |
 
**Default behaviour:** Azure Firewall **denies all traffic** until you create rules that allow it.
 
---
 
## 📋 Which SKU do I need?
 
Each feature below says which SKU it needs. For the full side-by-side table,
see [03 - SKU Comparison](03-sku-comparison.md).
 
---
 
## 1️⃣ Rule types
 
Azure Firewall has **three types of rules**. Rules are grouped into **rule collections**, and rule collections are grouped into **rule collection groups** inside a **Firewall Policy**.
 
| Rule type | What it checks | Direction | Analogy |
|---|---|---|---|
| **DNAT rule** | Traffic arriving at the firewall's public IP | Inbound (internet → VNet) | Receptionist: "You're here for room 204? I'll send you there." |
| **Network rule** | Source IP, destination IP, port, protocol (TCP, UDP, ICMP, Any) | Any direction | Guard checking your ID card and floor number |
| **Application rule** | Domain name (FQDN) for HTTP, HTTPS and SQL traffic | Outbound | Guard checking *which website* you want to visit |
 
### DNAT rules
- Let people on the internet reach a server inside your private VNet, **through** the firewall's public IP.
- **Analogy:** a company's main phone number. Callers dial one public number, and the receptionist transfers them to the right private extension.
**How it works (example: RDP to a VM):**
 
| Step | What happens | Address used |
|:---:|---|---|
| 1 | User connects to the firewall | Public IP `20.10.5.4:5000` |
| 2 | Firewall's DNAT rule swaps the destination | → Private IP `10.0.1.4:3389` |
| 3 | VM replies; firewall swaps it back | Reply comes from `20.10.5.4:5000` |
 
✅ The user only ever sees the **public IP**. The VM's **private IP stays hidden**.
 
> 🔐 Limit the rule's **Source** to your own IP. Never open RDP/SSH to the whole internet.
 
- If a DNAT rule matches, the traffic is **translated and allowed**.
- **SKU:** all SKUs.
- 🧪 You'll practise this in `labs/lab-04-dnat-rules`.
 
### Network rules
- Filter by **IP address, port and protocol**.
 
**How it works (example: on-premises → Azure spoke VM over VPN):**
 
| Step | What happens | Address used |
|:---:|---|---|
| 1 | On-prem PC sends traffic over VPN/ExpressRoute to the hub | From `192.168.10.0/24` → to `10.1.1.4:443` |
| 2 | Route table (UDR) on the GatewaySubnet sends it to the firewall | Next hop: firewall private IP `10.0.0.4` |
| 3 | Network rule matches (source, destination, port, protocol) → allowed | No change: still `192.168.10.x` → `10.1.1.4:443` |
| 4 | VM replies; spoke UDR sends it back through the firewall | Firewall is stateful, so the reply is allowed automatically |
 
✅ **No address translation.** Unlike DNAT, the IPs stay the same; the firewall only **allows or denies**.
 
> ⚠️ Both directions must go through the firewall (UDRs in the hub **and** the spoke), or replies get dropped.
- **SKU:** all SKUs.
- **Extra in Standard and Premium:** you can use **FQDNs inside network rules** (for any port or protocol, such as SSH, RDP or NTP). This needs **DNS proxy** turned on to work reliably.
 
### Application rules
- Filter outbound web traffic by **domain name**, for example `*.microsoft.com`.
- Wildcards are allowed.
- For HTTPS, the firewall can't read the page (it's encrypted), but it **can** read the website name, which the browser sends openly at the start of the connection (called **SNI-Server Name Indication**). So it checks the name **without decrypting** anything.
 
  📨 Like a sealed envelope: the letter is hidden, but the address on the outside is visible.
 
**How it works (example: spoke VM → `www.microsoft.com`):**
 
| Step | What happens | Address used |
|:---:|---|---|
| 1 | VM opens `https://www.microsoft.com` | From `10.1.1.4` → to `www.microsoft.com:443` |
| 2 | Spoke UDR (`0.0.0.0/0`) sends it to the firewall | Next hop: firewall private IP `10.0.0.4` |
| 3 | Firewall reads the website name and matches rule `*.microsoft.com` → allowed | Name checked: `www.microsoft.com` |
| 4 | Firewall sends it out with SNAT | Source becomes firewall public IP `20.10.5.4` |
| 5 | Website replies to the firewall, which passes it back to the VM | Reply reaches `10.1.1.4` |
 
✅ The rule checks the **website name**, not its IP. The internet only sees the **firewall's public IP**.
 
> ⚠️ Network rules are checked first. If a network rule already allows port 443 to any IP, this application rule is never reached.
- **SKU:** all SKUs

### 🔄 Rule processing order (important!)
 
```text
Incoming packet
   │
   ▼
1. Threat intelligence  (if enabled: checked first, can block before any rule)
   │
   ▼
2. DNAT rules
   │
   ▼
3. Network rules
   │
   ▼
4. Application rules
   │
   ▼
5. Built-in infrastructure rules (a few Azure platform domains)
   │
   ▼
6. No match? → DENIED by default
```
 
Key points:
- **Rules are terminating**: once a rule matches, processing stops.
- Within each rule type, lower priority number = processed first (**100** is highest, **65,000** is lowest).
- Network rules are **always** processed before application rules, whatever their priority numbers.
- 💡 Tip: space priorities in steps of 100 (100, 200, 300) so you can add rules in between later.
 
---
 
## 2️⃣ SNAT (Source Network Address Translation)

**What it is:** when your VMs go out to the internet, their private IPs are replaced with the **firewall's public IP**.

**Analogy:** all employees' letters leave with the **company's return address**, not their home address.

- **It's not a rule you create.** The firewall does it automatically for outbound internet traffic.
- Traffic to **private IP ranges** (VNet to VNet, or to on-premises):
  - **Network rules:** not SNATed by default; the original source IP is kept.
  - **Application rules:** always SNATed (to the firewall's private IP).
- Useful because external partners only need to allow **one IP** (the firewall's).
- **Need more outbound capacity?** Attach a **NAT Gateway** to `AzureFirewallSubnet`.
  Outbound traffic then uses the **NAT Gateway's public IP or IP prefix**, with many more
  SNAT ports. Inbound (DNAT) traffic still uses the firewall's own public IP.
- **SKU:** all SKUs.                                        
 
### DNAT vs SNAT
 
| | DNAT | SNAT |
|---|---|---|
| Direction | Inbound (internet → VNet) | Outbound (VNet → internet) |
| What changes | **Destination** IP (public → private) | **Source** IP (private → public) |
| How you set it up | You create **DNAT rules** | Automatic, no rule needed |
| Analogy | Receptionist forwarding a call | Company return address on letters |
 
---

## 3️⃣ Threat intelligence
 
**What it is:** Microsoft keeps a constantly updated list of **known bad IP addresses and domains** (from the Microsoft Threat Intelligence feed). The firewall compares traffic against this list.
 
**Analogy:** a "known criminals" photo board at the security desk.
 
| Mode | What happens |
|---|---|
| Off | Feature disabled |
| Alert only | Traffic is allowed, but an alert is logged |
| Alert and deny | Traffic is blocked **and** logged |
 
- It runs **before** your normal rules.
- **SKU:**
  - Basic → **Alert only** (cannot block)
  - Standard and Premium → **Alert and deny**
 
---
 
## 4️⃣ FQDN tags vs Service tags
 
Both are **ready-made groups that Microsoft keeps up to date**, so you write one tag
instead of dozens of names or IPs. The difference is what's inside them.
 
| | FQDN tag | Service tag |
|---|---|---|
| What's inside | Website names (domains) | **Public** IP ranges of an Azure service |
| Example | `WindowsUpdate` = all Windows Update websites | `Storage` = all public IPs of Azure Storage |
| Used in | Application rules | Network rules |
| Kind of traffic | Web traffic (HTTP/HTTPS) | Any traffic: any port, any protocol |
| Who updates it | Microsoft | Microsoft |
| SKU | All SKUs | All SKUs |
 
📇 **Analogy:** an FQDN tag is a list of **names** ("let the Windows Update team in");
a service tag is a list of **street addresses** ("let anyone from the Azure Storage buildings in").
 
**Key points:**
- **You can't create your own tags** or change what's inside them. Microsoft manages both.
- **Service tags only hold public IPs.** They don't cover **private endpoints** (e.g. `10.1.2.5`);
  use the private endpoint's IP or subnet for those.
- **Service tags can be narrowed to a region**, e.g. `Storage.CentralIndia`.
- **When to use which:**
  - Allowing a Microsoft service by its **websites** (Windows Update, Azure Backup) → **FQDN tag**
  - Allowing an Azure service by its **IPs**, especially on non-web ports → **Service tag**
 
> ⚠️ **Common mistake:** a service tag allows the **whole service**, not just your resources.
> `Storage` + TCP 443 allows **every storage account in Azure**, not only yours, so a
> compromised VM could upload data to someone else's account.
>
> ✅ To allow only your accounts, use an **application rule** with their names, e.g.
> `abc.blob.core.windows.net`, `xyz.blob.core.windows.net`. And remove any broad `Storage`
> network rule: network rules are checked **first**, so it would allow everything anyway.
 
--- 
 
## 5️⃣ DNS proxy and custom DNS
 
**DNS proxy - what it is:** the firewall acts as a **middleman for DNS lookups**. Your VMs send DNS queries to the firewall, and the firewall forwards them to the DNS server.
 
**Analogy:** instead of each employee looking up phone numbers in their own (maybe outdated) phone book, everyone asks the front desk, so everyone gets the **same answer**.
 
**Why it matters:** when you use FQDNs in **network rules**, the firewall and your VMs must resolve the domain to the **same IP**. DNS proxy guarantees this.
 
**Custom DNS - what it is:** lets the firewall use **your own DNS server(s)** (one or several) instead of Azure DNS. The firewall's own internal dependencies still use Azure DNS.
 
- To use DNS proxy, set your VNet's DNS server to the **firewall's private IP**.
- **SKU:** Standard and Premium only. Basic uses Azure DNS only.

### Use cases

**DNS proxy** (VMs send DNS queries to the firewall):

| Use case | Why it helps |
|---|---|
| FQDNs in network rules | VM and firewall get the **same IP** for a name, so rules match reliably |
| See every DNS lookup | Firewall logs all queries, so you can spot a VM looking up a suspicious domain |
| One DNS for all spokes | Set every spoke VNet's DNS to the firewall IP; change DNS in one place |
| On-prem → Azure private endpoints | On-prem DNS forwards `privatelink` names to the firewall, which asks Azure DNS. On-prem can't reach Azure DNS (`168.63.129.16`) directly |

**Custom DNS** (the firewall forwards queries to your own DNS servers instead of Azure DNS):

| Use case | Example |
|---|---|
| Active Directory | VMs must resolve `corp.contoso.local` through your **domain controllers** |
| Hybrid / on-premises names | Resolve `server01.company.internal` using **on-prem DNS servers** |
| Azure DNS Private Resolver | Forward to the resolver's inbound endpoint for central hybrid DNS |
| Company DNS filtering | Send all lookups through the company's security DNS service |

📞 **Analogy:** DNS proxy = everyone asks the **front desk** for phone numbers.
Custom DNS = the front desk looks them up in the **company directory** instead of the public phone book.

> 💡 To use DNS proxy, set the VNet's DNS server to the **firewall's private IP**.
> Both features need **Standard or Premium**.

---
 
## 6️⃣ Web categories
 
**What it is:** allow or block websites by **category** (gambling, social media, news, etc.) instead of listing every site.
 
**Analogy:** a school saying "no gaming sites" rather than listing every gaming website.
 
| SKU | How the category is decided | Example: `www.google.com/news` |
|---|---|---|
| Basic | ❌ Not available | - |
| Standard | Domain name only | Seen as `www.google.com` → *Search Engine* |
| Premium | Full URL | Seen as `www.google.com/news` → *News* |
 
---
 
## 7️⃣ Premium-only features
 
### TLS inspection
**What it is:** the firewall **decrypts** HTTPS traffic, inspects it, then **re-encrypts** it and sends it on.
 
**Analogy:** a guard who opens sealed parcels, checks inside, and reseals them.
 
- Needs a **certificate authority (CA) certificate** that you provide.
- Works for outbound traffic and east-west traffic (between Azure workloads, or to/from on-premises).
- Inbound TLS inspection is done with **Azure Application Gateway**, not Azure Firewall.
 
### IDPS (Intrusion Detection and Prevention System)
**What it is:** watches traffic for **known attack patterns (signatures)** like malware, phishing or coin mining. It can alert, or alert and block.
 
- 67,000+ signatures in 50+ categories, with new ones added daily.
- You can customise up to 10,000 signature rules (Disabled / Alert / Alert and Deny).
- Works best together with TLS inspection, because it can then see inside HTTPS.
 
### URL filtering
**What it is:** filter by the **full URL path**, not just the domain.
 
| Standard can filter | Premium can also filter |
|---|---|
| `www.contoso.com` | `www.contoso.com/a/c` |
 
- For HTTPS, this needs **TLS inspection** enabled.
 
---
 
## 8️⃣ Platform features (all SKUs)
 
| Feature | Simple explanation |
|---|---|
| **Built-in high availability** | No extra load balancers needed; Azure handles it. |
| **Availability zones** | Runs across multiple datacentres in a region. For new deployments, Microsoft now recommends *not* picking zones yourself and letting Azure manage zone redundancy. |
| **Autoscaling** | Scales with traffic: up to 250 Mbps (Basic), 30 Gbps (Standard), 100 Gbps (Premium). |
| **Multiple public IPs** | Up to 250 public IPs in a VNet (80 in a secured virtual hub). |
| **Forced tunneling** | Send all internet-bound traffic to another device (e.g. an on-premises firewall) instead of directly to the internet. |
| **Azure Monitor logging** | Send logs to Log Analytics, a storage account or Event Hubs. |
| **Firewall Manager** | Manage many firewalls and policies from one place. |
| **Policy analytics** | Insights into how your rules are used over time. |
 
---

## ✅ Key takeaways
 
1. Three rule types: **DNAT → Network → Application** (processed in that order).
2. Threat intelligence runs **first**; Basic can only **alert**, not block.
3. **FQDN tags** = domain groups (application rules); **service tags** = IP groups (network rules).
4. **DNS proxy** is needed for reliable FQDNs in network rules (**Standard+**).
5. **TLS inspection, IDPS and URL filtering** are **Premium only**.
 
---
 
## 📚 References (Microsoft Learn)
 
- [Azure Firewall features by SKU](https://learn.microsoft.com/azure/firewall/features-by-sku)
- [Azure Firewall rule processing logic](https://learn.microsoft.com/azure/firewall/rule-processing)
- [FQDN tags overview](https://learn.microsoft.com/azure/firewall/fqdn-tags)
- [Service tags](https://learn.microsoft.com/azure/firewall/service-tags)
- [Threat intelligence-based filtering](https://learn.microsoft.com/azure/firewall/threat-intel)
- [Azure Firewall DNS settings](https://learn.microsoft.com/azure/firewall/dns-settings)
- [Azure Firewall Premium features](https://learn.microsoft.com/azure/firewall/premium-features)
 
*Last checked against Microsoft Learn: December 2026*
 
