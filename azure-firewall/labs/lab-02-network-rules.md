# 🧪 Lab 02 - Network Rules

> **Goal:** allow traffic between **on-prem** and the **Azure spoke** over the VPN, with the
> firewall checking it using **network rules**.
>
> ⬅️ Previous: [Lab 01 - DNAT rules](lab-01-dnat-rules.md) | ⬆️ [Labs](README.md) | 📖 Theory: [Network rules](../02-features.md#network-rules)

---

## 🎯 How it works
 
```text
onprem-vm  ── VPN ──►  Azure Firewall  ── peering ──►  spoke-vm
192.168.10.68          10.10.10.68                     10.10.20.4
```
 
✅ **No address translation:** the IPs stay the same; the firewall only **allows or denies**.
 
> 💡 Route tables send traffic through the firewall in both directions (see [Lab environment](README.md)).
> Windows blocks ping by default, so allow it on both VMs: `Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In`
 
- The firewall checks **source IP, destination IP, port and protocol**
- Route tables send the traffic through the firewall; the IPs **don't change**
 
**Why it's useful:**
 
- Controls traffic **between networks** (on-prem, hub, spokes), not just the internet
- Allow **only** the IPs and ports needed; everything else is denied
- One **central place** for rules and logs, instead of rules on every subnet
 
---

## Step 1 - Create the network rules

Firewall Policy `hub-fwp` → **Network rules** → **Add a rule collection**
(`Network-Rules`, priority `2000`, Allow)

| Rule name | Source | Protocol | Destination |
|---|---|---|---|
| `onprem-spoke-icmp` | `192.168.10.68` | ICMP | `10.10.20.4` |
| `spoke-onprem-icmp` | `10.10.20.4` | ICMP | `192.168.10.68` |

![Network rules](../images/lab02-network-rules.png)

> 💡 The firewall is **stateful**, so replies are allowed automatically. The second rule lets
> `spoke-vm` **start** its own ping to on-prem.

---

## Step 2 - Test both directions

| From | Command | Result |
|---|---|---|
| `onprem-vm` | `tracert 10.10.20.4` · `ping 10.10.20.4 -n 2` | Hop 1 `10.10.10.69` (firewall) → `10.10.20.4`, 0% loss ✅ |
| `spoke-vm` | `tracert 192.168.10.68` · `ping 192.168.10.68 -n 2` | Hop 1 `10.10.10.69` (firewall) → `192.168.10.68`, 0% loss ✅ |

![On-prem to spoke](../images/lab02-onprem-to-spoke.png)

![Spoke to on-prem](../images/lab02-spoke-to-onprem.png)

> 💡 **Why `10.10.10.69`?** `10.10.10.68` is the firewall's front-door IP. Behind it run
> firewall **instances** with their own IPs in `AzureFirewallSubnet`. Seeing one as hop 1
> proves the traffic went **through the firewall**.

---

## Step 3 - Check the logs

Log Analytics workspace → **Logs** → run `AZFWNetworkRule`

| Source | Destination | Protocol | Action | Rule |
|---|---|---|---|---|
| `192.168.10.68` | `10.10.20.4` | ICMP | ✅ Allow | `onprem-spoke-icmp` |
| `10.10.20.4` | `192.168.10.68` | ICMP | ✅ Allow | `spoke-onprem-icmp` |

![Network rule logs](../images/lab02-logs.png)

---

## 📝 What I learned

- Network rules filter by **source, destination, port and protocol**
- The firewall is **stateful**: a rule is only needed for the side that **starts** the traffic
- **Route tables** on both sides make traffic go through the firewall
- `tracert` and the **logs** prove the firewall handled the traffic
