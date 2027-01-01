# 🧪 Lab 08 - IDPS (Intrusion Detection and Prevention)

> **Goal:** let the firewall **detect and block an attack pattern** in traffic between the spoke and on-prem.
>
> ⬅️ Previous: [Lab 07 - TLS inspection](lab-07-tls-inspection.md) | ⬆️ [Labs](README.md) | 📖 Theory: [IDPS](../02-features.md)

---

## 🎯 How it works

- IDPS compares traffic against **known attack patterns (signatures)**, like malware or hacking tools
- If a signature matches and the mode is **Alert and deny**, the firewall **drops** the traffic

**Why it's useful:**

- Catches attacks **inside allowed traffic**, which normal rules can't see
- Works **inbound, outbound and East-West** (incl. on-prem)
- Microsoft keeps the **signatures updated** for you

> 💡 **Test:** `spoke-vm` sends a request with a fake malicious browser name (user agent **HaxerMen**)
> to a web server on `onprem-vm`. IDPS detects it with signature **2032081**. Harmless, but looks like an attack.

---

## Before you start

| What | Where |
|---|---|
| Web server (IIS) | `onprem-vm`: `Install-WindowsFeature -Name Web-Server -IncludeManagementTools` |
| Network rule: TCP 80 | `10.10.20.4` → `192.168.10.68` (collection `Network-Rules`) |

Test command (on `spoke-vm`), used in every step:

```powershell
curl.exe -A "HaxerMen" http://192.168.10.68
```

---

## Step 1 - IDPS disabled

**Result:** ✅ IIS page returned. Nothing checks the traffic.

![IDPS disabled: request allowed](../images/lab08-disabled.png)

---

## Step 2 - IDPS in Alert mode

`hub-fwp` → **IDPS** → mode: **Alert** → Save, then run the test.

| Signature | Description | Direction | Mode |
|---|---|---|---|
| `2032081` | Suspicious User-Agent (HaxerMen) | Any | ⚠️ Alert |

**Result:** ✅ IIS page still returned, but **logged as an alert**.

![Signature 2032081 in Alert mode](../images/lab08-signature-alert.png)

---

## Step 3 - IDPS in Alert and deny mode

`hub-fwp` → **IDPS** → mode: **Alert and deny** → Save, then run the test.

**Result:** ❌ **Blocked**: no IIS page.

![Signature 2032081 in Alert and deny mode](../images/lab08-signature-deny.png)

---

## Step 4 - Check the logs

Run `AZFWIdpsSignature`

| Mode | Source → Destination | Signature | Action |
|---|---|---|---|
| Alert | `10.10.20.4` → `192.168.10.68:80` | `2032081` | ⚠️ alert |
| Alert and deny | `10.10.20.4` → `192.168.10.68:80` | `2032081` | ❌ drop |

![IDPS logs: alerts then drops](../images/lab08-logs.png)

---

## 📝 What I learned

| IDPS mode | HaxerMen request |
|---|---|
| Disabled | ✅ Allowed, not logged |
| Alert | ✅ Allowed, logged as **alert** |
| Alert and deny | ❌ **Dropped**, logged |

- IDPS checks the **content** of allowed traffic; here an allowed TCP 80 connection was still blocked
- Start with **Alert** to spot false positives, then move to **Alert and deny**
- For HTTPS, IDPS needs **TLS inspection** to see inside
- Needs **Premium**
