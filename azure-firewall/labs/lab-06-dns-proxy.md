# 🧪 Lab 06 - DNS Proxy

> **Goal:** make `spoke-vm` send its DNS lookups to the **firewall** instead of straight to Azure DNS.
>
> ⬅️ Previous: [Lab 05 - Threat intelligence](lab-05-threat-intelligence.md) | ⬆️ [Labs](README.md) | 📖 Theory: [DNS proxy](../02-features.md)

---

## 🎯 How it works
 
- VMs send their DNS questions to the **firewall**
- The firewall forwards them to Azure DNS (or your own DNS server) and returns the answer
 
**Why it's useful:**
 
- The VM and the firewall get the **same IP** for a name, so FQDN network rules work reliably
- **One place** to see every DNS lookup in the logs
- Change DNS settings **once**, for all VNets that use the firewall
 
---

## Step 1 - Turn on DNS proxy

Firewall Policy `hub-fwp` → **DNS** → **Enabled**

| Field | Value |
|---|---|
| DNS servers | Default (Azure provided) |
| DNS proxy | **Enabled** |

![DNS proxy settings](../images/lab06-dns-settings.png)

---

## Step 2 - Point the spoke at the firewall

`spoke-vnet` → **DNS servers** → **Custom** → `10.10.10.68` → **Save**, then restart `spoke-vm`

---

## Step 3 - Test from `spoke-vm`

```powershell
ipconfig /all
nslookup www.bing.com
```

| | DNS server | `nslookup www.bing.com` |
|---|---|---|
| Before | `168.63.129.16` (Azure DNS) | Answered by `168.63.129.16` |
| After | `10.10.10.68` (firewall) ✅ | Answered by `10.10.10.68` ✅ |

**Before:**

![DNS before: Azure DNS](../images/lab06-before.png)

**After:**

![DNS after: firewall](../images/lab06-after.png)

---

## 📝 What I learned

## 📝 What I learned

- DNS proxy makes the firewall the **DNS server** for the VNets that point to it
- No firewall rule is needed, because the VM is sending its DNS questions **to the firewall itself**, not to something behind it
- In this lab, the firewall forwards queries to `168.63.129.16`, Azure's built-in DNS
- Have your own DNS server (e.g. a domain controller)? Add its **private IP** under
  **Custom** DNS servers in the firewall policy, and the firewall forwards queries there instead
- Needs **Standard or Premium**
