# 🧪 Lab 01 - DNAT Rules

> **Goal:** reach `spoke-vm` (no public IP) from the internet, through the firewall's public IP.
>
> ⬆️ [Labs](README.md) | ➡️ Next: [Lab 02 - Network rules](lab-02-network-rules.md) | 📖 Theory: [DNAT rules](../02-features.md#dnat-rules)

---

## 🎯 How it works
 
```text
My laptop  ── RDP ──►  Firewall public IP :5000  ── DNAT ──►  spoke-vm 10.10.20.4 :3389
```
 
✅ I connect only to the **firewall's public IP**. The VM's **private IP stays hidden**.
 
- Users connect to the **firewall's public IP**, not the VM
- The DNAT rule swaps the destination to the VM's **private IP** (and port); replies go back through the firewall
 
**Why it's useful:**
 
- VMs need **no public IP**, so attackers can't reach them directly
- One place to **control and log** all inbound access
- One public IP can serve **many VMs**, using different ports
 
---

## Step 1 - Create the DNAT rule

Firewall Policy `hub-fwp` → **DNAT rules** → **Add a rule collection**
(`DNAT-Rules`, priority `1000`)

| Rule name | Source | Protocol | Destination | Port | Translated to |
|---|---|---|---|---|---|
| `spoke1-vm-rdp` | My public IP | TCP | Firewall public IP | `5000` | `10.10.20.4:3389` |

![DNAT rule](../images/lab01-dnat-rule.png)

---

## Step 2 - Connect and validate

1. Run `mstsc` and connect to `<firewall-public-ip>:5000`
2. Log in and run `hostname` and `ipconfig`

| Check | Result |
|---|---|
| `hostname` | `spoke-vm` ✅ |
| IPv4 address | `10.10.20.4` ✅ |

![Logged in to spoke-vm through the firewall](../images/lab01-rdp-validate.png)

---

## Step 3 - Check the logs

Log Analytics workspace → **Logs** → run `AZFWNatRule`

| Source | Destination | Translated to | Rule |
|---|---|---|---|
| My public IP | Firewall public IP `:5000` | `10.10.20.4:3389` | `spoke1-vm-rdp` ✅ |

![DNAT logs](../images/lab01-logs.png)

---

## 📝 What I learned

- DNAT changes the **destination** from the firewall's public IP to the VM's private IP
- The **port can change too** (`5000` → `3389`)
- A matching DNAT rule **allows** the traffic; no extra network rule is needed
- Always limit **Source** to known IPs; never open RDP to the whole internet
