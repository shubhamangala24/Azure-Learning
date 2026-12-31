# 🧪 Lab 04 - Web Categories

> **Goal:** block a whole **category** of websites (Social networking) without listing each site.
>
> ⬅️ Previous: [Lab 03 - Application rules](lab-03-application-rules.md) | ⬆️ [Labs](README.md) | 📖 Theory: [Web categories](../02-features.md)

---

## 🎯 How it works
 
`spoke-vm` can browse the internet, but **social networking sites are blocked**.
 
> 💡 Without an "allow" rule, everything is already denied by default. So we add
> **block category first**, then **allow the rest**, like a real company setup.
 
- Microsoft groups websites into **categories** (social networking, gambling...)
- A rule uses the **category** instead of site names; the firewall looks up each site's category
 
**Why it's useful:**
 
- Block **thousands of sites** with one rule
- New sites are **categorised automatically**; no list to maintain
- Easy way to enforce a **company browsing policy**
 
---

## Step 1 - Create the rules

Firewall Policy `hub-fwp` → **Application rules** → add two rule collections

| Priority | Collection | Rule | Source | Destination | Action |
|:---:|---|---|---|---|---|
| `3500` | `Block-Categories` | `block-social` | `10.10.20.4` | Web category: **Social networking** | ❌ Deny |
| `4000` | `Allow-Web` | `allow-all-web` | `10.10.20.4` | FQDN: `*` | ✅ Allow |

![Web category rules](../images/lab04-rules.png)

> 💡 **Lower priority number = checked first**, so the category block (3500) runs before
> "allow all" (4000).

---

## Step 2 - Test from `spoke-vm`

| Test | Command | Result |
|---|---|---|
| ❌ Social site | `curl.exe http://www.facebook.com` | `Action: Deny ... Rule: block-social. Web Category: SocialNetworking.` |
| ✅ Other site | `curl.exe -I https://www.bing.com` | `HTTP/1.1 200 OK` (allowed by `*`) |

![Facebook blocked, Bing allowed](../images/lab04-test.png)

---

## Step 3 - Check the logs

Run `AZFWApplicationRule`

| Fqdn | Action | Rule collection | Rule |
|---|---|---|---|
| `www.facebook.com` | ❌ Deny | `Block-Categories` | `block-social` (Web Category: SocialNetworking) |
| `www.bing.com` | ✅ Allow | `Allow-Web` | `allow-all-web` |

![Web category logs](../images/lab04-logs.png)

---

## 📝 What I learned

- Web categories block **groups of sites** without listing each one
- Rule order matters: **deny category first**, then **allow the rest**
- Using **http** shows the firewall's deny message, including the category name
- Needs **Standard or Premium** SKU

> 🧹 After the lab, remove `Allow-Web` (`*` allows the whole internet).
