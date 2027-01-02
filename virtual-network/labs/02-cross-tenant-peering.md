# Lab 2: Peering Across Tenants

**Goal:** connect two VNets that belong to different tenants (organisations).

## Setup

```
ci-vnet1                                  new-tenant-vnet
10.100.0.0/24    <--     Peering     -->  10.103.0.0/24
Central India                             Central India
Tenant A                                  Tenant B
```

| | VNet 1 | VNet 2 |
|---|---|---|
| Name | `ci-vnet1` | `new-tenant-vnet` |
| Resource group | `ci-rg1` | `new-tenant-rg` |
| Tenant | Tenant A | Tenant B |
| Region | Central India | Central India |
| Address space | `10.100.0.0/24` | `10.103.0.0/24` |

**Before you start**

- The address spaces must not overlap
- Your account must be able to sign in to both tenants (as a guest user in one of them)
- It needs **Network Contributor** access on both VNets

## Step 1: Check both VNets

**ci-vnet1 (Tenant A)**

![ci-vnet1 overview](../images/cross-tenant-peering-01-ci-vnet1.png)

**new-tenant-vnet (Tenant B)**

![new-tenant-vnet overview](../images/cross-tenant-peering-02-new-tenant-vnet.png)

## Step 2: Copy the resource ID of the Tenant B VNet

A VNet in another tenant does not appear in the drop-down list, so you need its **resource ID**.

Open `new-tenant-vnet` → **Settings** → **Properties** → copy **Resource ID**

![new-tenant-vnet resource ID](../images/cross-tenant-peering-03-resource-id.png)

## Step 3: Add the peering from Tenant A

1. Open `ci-vnet1` → **Peerings** → **Add**
2. Tick **I know my resource ID** and paste the ID from Step 2
3. Choose the **directory** (Tenant B) and select **Authenticate**
4. Enter the link names and select **Add**

| Setting | Value |
|---|---|
| Remote peering link name | `new-tenant-vnet_to_ci-vnet1_peering` |
| Local peering link name | `ci-vnet1_to_new-tenant-vnet_peering` |

![Add peering from ci-vnet1](../images/cross-tenant-peering-04-add-from-ci-vnet1.png)

## Step 4: Check the status (not finished yet)

`ci-vnet1` shows **Initiated** and **Remote sync required**. Only one side is done, so the VNets cannot talk yet.

![Peering initiated](../images/cross-tenant-peering-05-initiated.png)

## Step 5: Add the peering from Tenant B

1. In Tenant A, copy the resource ID of `ci-vnet1` from **Properties**

   ![ci-vnet1 resource ID](../images/cross-tenant-peering-06-resource-id-ci-vnet1.png)

2. Switch to Tenant B and open `new-tenant-vnet` → **Peerings** → **Add**
3. Tick **I know my resource ID**, paste the ID, choose Tenant A and select **Authenticate**
4. Enter the link names and select **Add**

| Setting | Value |
|---|---|
| Remote peering link name | `ci-vnet1_to_new-tenant-vnet_peering` |
| Local peering link name | `new-tenant-vnet_to_ci-vnet1_peering` |

![Add peering from new-tenant-vnet](../images/cross-tenant-peering-07-add-from-new-tenant-vnet.png)

## Step 6: Check the status again

Both sides now show **Connected** and **Fully Synchronized**, and **Cross-tenant** shows **Yes**.

**From ci-vnet1**

![ci-vnet1 connected](../images/cross-tenant-peering-08-ci-vnet1-connected.png)

**From new-tenant-vnet**

![new-tenant-vnet connected](../images/cross-tenant-peering-09-new-tenant-vnet-connected.png)

## Result

✅ VNets in two different tenants are peered.

## What the status means

| Peering state | Meaning | What to do |
|---|---|---|
| Initiated | Only one side is done | Add the peering from the other VNet |
| Connected | Both sides are done | Nothing, it is ready |
| Disconnected | One side was deleted | Delete the remaining link and create both again |

## Key points

- **In this lab, the peering had to be added from both tenants.** With only one side done, it stayed at **Initiated** and **Remote sync required**
- Use the **resource ID**, because the other tenant's VNet is not in the list
- **Authenticate** proves that you have access to the other tenant

## Clean up

Delete the peering from **both** VNets.

---

[← All VNet labs](README.md)
