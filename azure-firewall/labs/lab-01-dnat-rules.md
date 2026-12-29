# 🧪 Lab 01 - DNAT Rules
 
> **Goal:** reach a VM that has **no public IP** from the internet, using the firewall's
> public IP and a DNAT rule.
>
> ⬅️ Back to [Labs](README.md) | 📖 Theory: [DNAT rules](../02-features.md#dnat-rules)
 
---
 
## 🎯 How it works
 
| Step | What happens | Address used |
|:---:|---|---|
| 1 | My laptop connects to the firewall | Firewall public IP, port `5000` |
| 2 | DNAT rule swaps the destination | → `spoke-vm` private IP `10.10.20.4:3389` |
| 3 | VM replies; firewall swaps it back | Reply comes from the firewall public IP |
 
✅ I connect using only the **firewall's public IP**. The VM's **private IP stays hidden**.
 
---
 
## Step 1 - Create the DNAT rule
 
Firewall Policy `hub-fwp` → **DNAT rules** → **Add a rule collection**
 
| Field | Value |
|---|---|
| Rule collection group | `DefaultDnatRuleCollectionGroup` |
| Rule collection name | `DNAT-Rules` |
| Rule collection priority | `1000` |
| Rule name | `spoke1-vm-rdp` |
| Source | My laptop's public IP (only my IP is allowed) |
| Protocol | TCP |
| Destination | Firewall public IP |
| Destination port | `5000` |
| Translated address | `10.10.20.4` (`spoke-vm` private IP) |
| Translated port | `3389` (RDP) |
 
![DNAT rule in the Firewall Policy](../images/lab01-dnat-rule.png)
 
---
 
## Step 2 - Access the VM with RDP over port 5000
 
1. On my laptop, open **Remote Desktop Connection** (`mstsc`)
2. Computer: `<firewall-public-ip>:5000` → **Connect**
 
> 💡 I connect to the **firewall**, not the VM. The VM has no public IP.
 
---
 
## Step 3 - Log in and validate
 
1. Sign in with the VM's username and password
2. Open PowerShell and run:
 
```powershell
hostname
ipconfig
```
 
| Check | Result |
|---|---|
| `hostname` | `spoke-vm` ✅ |
| IPv4 address | `10.10.20.4` ✅ (the private IP) |
| RDP window title | `<firewall-public-ip>:5000` ✅ |
 
![Logged in to spoke-vm through the firewall](../images/lab01-rdp-validate.png)
 
✅ **DNAT works:** I connected to the firewall's public IP on port `5000`, and landed on
`spoke-vm` (`10.10.20.4`) on port `3389`.
 
---
 
## 📝 What I learned
 
- A DNAT rule changes the **destination** from the firewall's public IP to the VM's private IP
- The **port can change too** (`5000` → `3389`)
- A matching DNAT rule **allows** the traffic; no extra network rule is needed
- The VM needs **no public IP**; the firewall is the only way in
- Always limit **Source** to known IPs; never open RDP to the whole internet
 
---
 
## 📚 Reference
 
- [Filter inbound Internet traffic with DNAT using the Azure portal](https://learn.microsoft.com/azure/firewall/tutorial-firewall-dnat-policy)
 
