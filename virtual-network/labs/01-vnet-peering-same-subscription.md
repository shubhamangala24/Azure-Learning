# Lab 1: VNet Peering (Same Subscription)

**Goal:** connect two VNets privately, in the same subscription and region (local peering).

## Setup

```
ci-vnet1  10.100.0.0/24  <-- Peering -->  ci-vnet2  10.101.0.0/24
```

| | VNet 1 | VNet 2 |
|---|---|---|
| Name | `ci-vnet1` | `ci-vnet2` |
| Resource group | `ci-rg1` | `ci-rg2` |
| Region | Central India | Central India |
| Address space | `10.100.0.0/24` | `10.101.0.0/24` |

> The address spaces must not overlap, or Azure will not allow the peering.

## Step 1: Check both VNets

**ci-vnet1**

![ci-vnet1 overview](../images/vnet-peering-01-ci-vnet1.png)

**ci-vnet2**

![ci-vnet2 overview](../images/vnet-peering-02-ci-vnet2.png)

## Step 2: Add the peering

1. Open `ci-vnet1` → **Settings** → **Peerings** → **Add**
2. Fill in the details below and select **Add**

| Setting | Value |
|---|---|
| Remote peering link name | `ci-vnet2_to_ci-vnet1_peering` |
| Peering type | Virtual network |
| Virtual network | `ci-vnet2` |
| Local peering link name | `ci-vnet1_to_ci-vnet2_peering` |

![Add peering page](../images/vnet-peering-03-add-peering.png)

**What the options mean** (each one appears for both VNets)

| Option | In simple words | This lab |
|---|---|---|
| Allow access | Lets the two VNets talk to each other | ✅ On |
| Allow forwarded traffic | Accepts traffic that came from outside the peered VNet, such as through a firewall | ✅ On (not needed here) |
| Allow gateway or route server | Shares this VNet's gateway with the other VNet | ⬜ Off |
| Use remote gateway or route server | Uses the other VNet's gateway | ⬜ Off |

## Step 3: Check the status

Adding it from `ci-vnet1` creates the link on both sides. Both should show **Connected** and **Fully Synchronized**.

**From ci-vnet1**

![ci-vnet1 peering connected](../images/vnet-peering-04-ci-vnet1-connected.png)

**From ci-vnet2**

![ci-vnet2 peering connected](../images/vnet-peering-05-ci-vnet2-connected.png)

## Result

✅ `ci-vnet1` and `ci-vnet2` are peered, so their resources can use private IPs to reach each other, if NSGs and firewalls allow it.

## Key points

- Peering needs a link on **both** sides
- VNets can be in different resource groups, as in this lab
- Peering is **not transitive**: A–B and B–C does not give A–C
- Data sent over peering is charged in both directions

## Clean up

Open **Peerings**, select the peering and choose **Delete**.

---

[← All VNet labs](README.md)
