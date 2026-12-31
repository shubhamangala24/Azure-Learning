# 🧪 Lab 07 - TLS Inspection

> **Goal:** let the firewall **decrypt HTTPS**, inspect it, and re-encrypt it.
>
> ⬅️ Previous: [Lab 06 - DNS proxy](lab-06-dns-proxy.md) | ⬆️ [Labs](README.md) | 📖 Theory: [TLS inspection](../02-features.md)

---

## 🎯 How it works

| | What the firewall sees |
|---|---|
| **Without** TLS inspection | Sees only the website name, like the address on a sealed envelope; the content stays hidden |
| **With** TLS inspection | Everything: it decrypts, inspects, then re-encrypts with its **own certificate** (so the VM must trust the firewall's CA) |

![TLS inspection: without vs with](../images/lab07-how-it-works.png)

*Image: Microsoft, [Building a POC for TLS inspection in Azure Firewall](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/building-a-poc-for-tls-inspection-in-azure-firewall/3676723)*

**Why it's useful:**

- Most traffic is HTTPS, so without decryption the firewall can't catch **malware, attacks or data leaks** hidden inside it
- TLS inspection **doesn't block** by itself: it opens the traffic so **URL rules** and **IDPS** can check it
- If something malicious is found, the firewall **drops it** instead of re-encrypting and sending it on

---

## Step 1 - Enable TLS inspection

Firewall Policy `hub-fwp` → **TLS inspection** → **Enabled** → Managed identity: **(New)** → **Save**

The portal auto-creates a **managed identity**, a **Key Vault** and a **self-signed CA certificate**.

![TLS inspection enabled](../images/lab07-tls-enable.png)

---

## Step 2 - Download the certificate

Key Vault → **Certificates** → certificate → current version → **Download in CER format**

![Download the CER](../images/lab07-download-cer.png)

---

## Step 3 - Turn on TLS inspection in the rule

Edit `allow-all-web` (collection `Allow-Web`) → tick **TLS inspection** → Save

![TLS inspection ticked on the rule](../images/lab07-rule.png)

---

## Step 4 - Test before and after trusting the certificate

| | What I did | Result |
|---|---|---|
| Before | Opened `https://microsoft.com` on `spoke-vm` | ❌ **"Your connection isn't private"** (VM doesn't trust the firewall's CA) |
| Fix | Imported the CER into **Trusted Root Certification Authorities** | `Import-Certificate -FilePath <file>.cer -CertStoreLocation Cert:\LocalMachine\Root` |
| After | Reopened `https://www.microsoft.com` | ✅ Loads; certificate **issued by Azure Firewall Manager CA** |

**Before:**

![Certificate error before trusting the CA](../images/lab07-before.png)

**After:**

![Certificate issued by Azure Firewall Manager CA](../images/lab07-after.png)

---

## Step 5 - Check the logs

Run `AZFWApplicationRule`

| Fqdn | TargetUrl | Action | IsTlsInspected |
|---|---|---|---|
| `www.microsoft.com` | Full path, e.g. `www.microsoft.com/discex/...` | ✅ Allow | **true** |

![TLS inspected logs](../images/lab07-logs.png)

---

## 📝 What I learned

- The firewall **decrypts** HTTPS, checks it, then **re-encrypts** it with its own certificate
- Clients must **trust the firewall's CA**, or every HTTPS site shows a certificate error
- After decryption the firewall sees the **full URL**, not just the website name
- Self-signed CA is fine for labs; use an **enterprise CA** in production
- Needs **Premium**
