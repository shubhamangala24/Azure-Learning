# 🧪 Lab 05 - Threat Intelligence

> **Goal:** block a **known malicious domain**, even though a rule allows all websites.
>
> ⬅️ Previous: [Lab 04 - Web categories](lab-04-web-categories.md) | ⬆️ [Labs](README.md) | 📖 Theory: [Threat intelligence](../02-features.md)

---

## 🎯 How it works
 
- Microsoft keeps a constantly updated list of **known malicious IPs and domains**
- The firewall checks traffic against it **before all rules**, then alerts or blocks
 
**Why it's useful:**
 
- Blocks known threats **automatically**, with no rules to write
- Catches a **compromised VM** trying to contact an attacker's server
- Microsoft **updates the list** for you
 
---

## Step 1 - Turn on blocking

Firewall Policy `hub-fwp` → **Threat Intelligence** → mode: **Alert and deny** → **Save**

![Threat intelligence mode](../images/lab05-ti-mode.png)

---

## Step 2 - Test from `spoke-vm`

Microsoft's safe test domain (`--resolve` gives it a dummy IP, as it doesn't exist on the internet):

```powershell
curl.exe --resolve testmaliciousdomain.eastus.cloudapp.azure.com:80:1.2.3.4 http://testmaliciousdomain.eastus.cloudapp.azure.com
```

| Mode | Result |
|---|---|
| Alert only (default) | ⚠️ Allowed through (timed out), only logged |
| Alert and deny | ❌ `Action: Deny. Reason: Threat Intel.` |

![Before and after enabling threat intelligence](../images/lab05-test.png)

---

## Step 3 - Check the logs

Run `AZFWThreatIntel`

| Mode | Action |
|---|---|
| Alert only | ⚠️ Alert |
| Alert and deny | ❌ Deny |

![Threat intelligence logs](../images/lab05-logs.png)

---

## 📝 What I learned

- Threat intelligence is checked **before all rules**, so even "allow all" can't override it
- Default is **Alert only**; switch to **Alert and deny** to block
- Blocking needs **Standard or Premium**; Basic can only alert
