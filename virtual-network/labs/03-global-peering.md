# Lab 3: Global Peering (Across Regions and Subscriptions)

**Goal:** connect two VNets that are in different regions and different subscriptions.

## Setup

```
ci-vnet1                                 si-vnet1
10.100.0.0/24    <-- Global peering -->  10.102.0.0/24
Central India                            South India
Subscription 1                           Subscription 2
```

| | VNet 1 | VNet 2 |
|---|---|---|
| Name | `ci-vnet1` | `si-vnet1` |
| Resource group | `ci-rg1` | `si-rg1` |
| Region | Central India | South India |
| Subscription | Subscription 1 | Subscription 2 |
| Address space | `10.100.0.0/24` | `10.102.0.0/24` |

**Before you start**

- The address spaces must not overlap
- Your account needs **Network Contributor** access on both VNets
- Both subscriptions are in the same tenant

## Step 1: Check both VNets

**ci-vnet1 (Central India, Subscription 1)**

![ci-vnet1 overview](../images/global-peering-01-ci-vnet1.png)

**si-vnet1 (South India, Subscription 2)**

![si-vnet1 overview](../images/global-peering-02-si-vnet1.png)

## Step 2: Add the peering

1. Open `ci-vnet1` → **Settings** → **Peerings** → **Add**
2. Fill in the details below and select **Add**

| Setting | Value |
|---|---|
| Remote peering link name | `si-vnet1_to_ci-vnet1_peering` |
| Peering type | Virtual network |
| Subscription | **Subscription 2** (the main change from Lab 1) |
| Virtual network | `si-vnet1` |
| Local peering link name | `ci-vnet1_to_si-vnet1_peering` |

The other options are the same as in [Lab 1](01-vnet-peering-same-subscription.md).

![Add peering page](../images/global-peering-03-add-peering.png)

## Step 3: Check the status

Both sides should show **Connected** and **Fully Synchronized**. **Cross-tenant** shows **No**, because both subscriptions are in the same tenant.

**From ci-vnet1**

![ci-vnet1 peering connected](../images/global-peering-04-ci-vnet1-connected.png)

**From si-vnet1**

![si-vnet1 peering connected](../images/global-peering-05-si-vnet1-connected.png)

## Result

✅ VNets in two regions and two subscriptions are peered over Microsoft's private network.

## Local vs global peering

| | Local peering (Lab 1) | Global peering (Lab 3) |
|---|---|---|
| Regions | Same | Different |
| Delay | Very low | Higher, depends on distance |
| Data cost | Lower | Higher |
| Setup steps | Same | Same |

## Key points

- There is no "global" option to choose: Azure makes it global when the regions are different
- Peering works across subscriptions if you have access to both VNets
- Peering is **not transitive**, the same as local peering

## Clean up

Open **Peerings**, select the peering and choose **Delete**.

---

[← All VNet labs](README.md)
