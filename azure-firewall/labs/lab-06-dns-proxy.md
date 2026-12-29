# 🧪 Lab 06 - DNS Proxy

> **Goal:** make `spoke-vm` send its DNS lookups to the **firewall** instead of straight to Azure DNS.
>
> ⬅️ Previous: [Lab 05 - Threat intelligence](lab-05-threat-intelligence.md) | ⬆️ [Labs](README.md) | 📖 Theory: [DNS proxy](../02-features.md)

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

- DNS proxy makes the firewall the **DNS server** for the VNets that point to it
- VMs and the firewall get the **same answer**, so FQDNs in network rules work reliably
- No rule is needed: the VM talks **to** the firewall, not through it
- `168.63.129.16` is Azure's built-in DNS; the firewall still uses it behind the scenes
- Needs **Standard or Premium**
