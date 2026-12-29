# 🧪 Lab 02 - Network Rules

> **Goal:** allow traffic between **on-premises** and the **Azure spoke** over the VPN,
> with the firewall checking every packet using **network rules**.
>
> ⬅️ Previous: [Lab 01 - DNAT rules](lab-01-dnat-rules.md) | ⬆️ [Labs](README.md) | 📖 Theory: [Network rules](../02-features.md#network-rules)

---

## 🎯 Scenario

`onprem-vm` (on-premises) needs to reach `spoke-vm` (Azure). The traffic travels over the
**site-to-site VPN** into the hub, and the **Azure Firewall** decides whether it's allowed.

```text
onprem-vm            VPN tunnel           Azure Firewall           peering           spoke-vm
192.168.10.68  ──────────────────►  hub-vpn ──► 10.10.10.68  ──────────────────►  10.10.20.4
```

| Step | What happens | Address used |
|:---:|---|---|
| 1 | `onprem-vm` sends a ping over the VPN to the hub | From `192.168.10.68` → to `10.10.20.4` |
| 2 | Route table on the hub `GatewaySubnet` sends it to the firewall | Next hop: `10.10.10.68` |
| 3 | Network rule matches (source, destination, protocol) → allowed | No change: still `192.168.10.68` → `10.10.20.4` |
| 4 | `spoke-vm` replies; spoke route table sends it back through the firewall | Firewall is stateful, so the reply is allowed |

✅ **No address translation.** Unlike DNAT, the IPs stay the same; the firewall only **allows or denies**.

---

## ✅ Before you start

The route tables that push traffic through the firewall are in place
(see [Lab environment](README.md)):

| Route table on | Destination | Next hop |
|---|---|---|
| Hub `GatewaySubnet` | `10.10.20.0/24` (spoke) | Virtual appliance → `10.10.10.68` |
| Spoke `vm-subnet` | `192.168.10.0/24` (on-prem) | Virtual appliance → `10.10.10.68` |

> 💡 Windows blocks ping by default. On both VMs, allow it (PowerShell as admin):
> `Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In`

---

## Step 1 - Create the network rules

Firewall Policy `hub-fwp` → **Network rules** → **Add a rule collection**

| Field | Value |
|---|---|
| Rule collection group | `DefaultNetworkRuleCollectionGroup` |
| Rule collection name | `Network-Rules` |
| Rule collection priority | `2000` |
| Action | Allow |

| Rule name | Source | Protocol | Port | Destination |
|---|---|---|---|---|
| `onprem-spoke-icmp` | `192.168.10.68` | ICMP | `*` | `10.10.20.4` |
| `spoke-onprem-icmp` | `10.10.20.4` | ICMP | `*` | `192.168.10.68` |

![Network rules in the Firewall Policy](../images/lab02-network-rules.png)

> 💡 **Why two rules?** The firewall is **stateful**: replies to an allowed ping come back
> automatically. The second rule isn't for replies. It lets `spoke-vm` **start its own**
> ping to on-prem, which is a new conversation.

---

## Step 2 - Test from on-prem to spoke

On `onprem-vm`:

```powershell
hostname
ipconfig
tracert 10.10.20.4
ping 10.10.20.4 -n 2
```

| Check | Result |
|---|---|
| Source VM | `onprem-vm`, `192.168.10.68` ✅ |
| `tracert` hop 1 | `10.10.10.69` (Azure Firewall) ✅ |
| `tracert` hop 2 | `10.10.20.4` (`spoke-vm`) ✅ |
| `ping` | 2 sent, 2 received, 0% loss ✅ |

![Ping and tracert from onprem-vm to spoke-vm](../images/lab02-onprem-to-spoke.png)

---

## Step 3 - Test from spoke to on-prem

On `spoke-vm`:

```powershell
hostname
ipconfig
tracert 192.168.10.68
ping 192.168.10.68 -n 2
```

| Check | Result |
|---|---|
| Source VM | `spoke-vm`, `10.10.20.4` ✅ |
| `tracert` hop 1 | `10.10.10.69` (Azure Firewall) ✅ |
| `tracert` hop 2 | `192.168.10.68` (`onprem-vm`) ✅ |
| `ping` | 2 sent, 2 received, 0% loss ✅ |

![Ping and tracert from spoke-vm to onprem-vm](../images/lab02-spoke-to-onprem.png)

---

## 🔍 Why does tracert show `10.10.10.69`, not `10.10.10.68`?

`10.10.10.68` is the firewall's **front door** (the private IP you use in route tables).
Behind it, Azure runs **several firewall instances**, each with its own IP in
`AzureFirewallSubnet` (`10.10.10.69`, `10.10.10.70`...). `tracert` shows the instance that
actually handled the packet.

✅ Seeing an IP from `AzureFirewallSubnet` (`10.10.10.64/26`) as the **first hop** proves the
traffic went **through the firewall**, not straight over the VPN.

---

## 📝 What I learned

- Network rules filter by **source IP, destination IP, port and protocol**
- The firewall is **stateful**: replies are allowed automatically; a rule is only needed for
  each direction that **starts** a conversation
- **Route tables** on both sides (hub `GatewaySubnet` and spoke subnet) make traffic go through
  the firewall in **both directions**
- `tracert` is an easy way to prove traffic passes through the firewall

---

## 📚 Reference

- [Azure Firewall rule processing logic](https://learn.microsoft.com/azure/firewall/rule-processing)
- [Route network traffic with a route table](https://learn.microsoft.com/azure/virtual-network/tutorial-create-route-table)
