# 🧪 Lab 03 - Application Rules

> **Goal:** allow `spoke-vm` to reach only **allowed websites** (by name); everything else is blocked.
>
> ⬅️ Previous: [Lab 02 - Network rules](lab-02-network-rules.md) | ⬆️ [Labs](README.md) | 📖 Theory: [Application rules](../02-features.md#application-rules)

---

## 🎯 How it works
 
- The firewall reads the **website name** (for HTTPS, without decrypting)
- Name matches a rule → allowed; no match → **denied**. Outbound traffic leaves with the firewall's public IP (SNAT)
 
**Why it's useful:**
 
- Servers reach **only the sites they need** ; everything else is blocked
- Rules use **names**, so they keep working when a site's IPs change
- Wildcards like `*.microsoft.com` cover a whole domain in one rule
 
---

## Step 1 - Create the application rules

Firewall Policy `hub-fwp` → **Application rules** → **Add a rule collection**
(`App-Rules`, priority `3000`, Allow)

| Rule name | Source | Protocol | Destination (FQDN) |
|---|---|---|---|
| `allow-microsoft` | `10.10.20.4` | `http:80, https:443` | `*.microsoft.com` |
| `ifconfig.me` | `10.10.20.4` | `http:80, https:443` | `ifconfig.me` |

![Application rules](../images/lab03-app-rules.png)

---

## Step 2 - Test from `spoke-vm`

| Test | Command | Result |
|---|---|---|
| ✅ Allowed site | `curl.exe -I https://www.microsoft.com` | `HTTP/1.1 200 OK` |
| ❌ Blocked site | `curl.exe -I https://www.google.com` | `SSL/TLS connection failed` (no rule) |
| 🔄 SNAT | `curl.exe http://ifconfig.me` | Shows the **firewall's public IP**, not the VM's |

![Allowed: microsoft.com](../images/lab03-allowed-microsoft.png)

![Blocked: google.com](../images/lab03-blocked-google.png)

![SNAT: ifconfig.me shows the firewall public IP](../images/lab03-snat-curl.png)

---

## Step 3 - Check the logs

Log Analytics workspace → **Logs** → run `AZFWApplicationRule`

| Fqdn | Action | Rule | Reason |
|---|---|---|---|
| `www.microsoft.com` | ✅ Allow | `allow-microsoft` | Matched the rule |
| `www.google.com` | ❌ Deny | none | No rule matched, so default action (deny) |

![Application rule logs](../images/lab03-logs.png)

---

## ⚠️ Common issue

`curl.exe https://ifconfig.me` failed with `CRYPT_E_REVOCATION_OFFLINE`, even with an allow rule.

**Why:** HTTPS also checks the certificate with the issuer's **revocation (CRL/OCSP) servers**,
which are on other domains, and those were blocked.
**Fix:** use `http` for testing, or find the blocked FQDN in the deny logs and allow it.

---

## 📝 What I learned

- Application rules allow websites by **name**, with wildcards like `*.microsoft.com`
- No matching rule = **denied**
- Outbound traffic is **SNATed** to the firewall's public IP
- HTTPS can also need **certificate revocation** servers allowed
