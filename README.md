# Microsoft Office Licensing Status + Rearm Grace Period (OSPPREARM / OSPP.VBS)

A practical Windows guide to:
- Check Microsoft Office licensing status using `ospp.vbs /dstatus`
- Rearm (reset/extend) the Office grace period using `ospprearm.exe`
- Understand common status values like `OOB_GRACE` and messages like `0x4004F00C`

> ✅ This is intended for legitimate troubleshooting and administrative use.
> ❌ Rearm is NOT activation and does NOT replace proper licensing.

---

## Why this exists

Many users search for things like:
- “MS Office rearm command”
- “OSPPREARM”
- “Office trial reset”
- “OOB_GRACE 0x4004F00C”
- “ospp.vbs /dstatus”

This README provides a clean, direct, copy-paste guideline that explains what these terms mean and how to verify Office licensing state properly.

---

## Search Keywords

MS Office rearm command, OSPPREARM, ospprearm.exe, ospp.vbs /dstatus, Office licensing status, Office grace period reset, Office trial reset, OOB_GRACE, 0x4004F00C, Office 2016, Office 2019, Office 2021, Office 365, Office 2024

---

## Environment (example run)

- Windows: `Microsoft Windows [Version 10.0.26200.7462]`
- Office licensing folder used: `C:\Program Files\Microsoft Office\Office16`

> Note: The folder name `Office16` is used by multiple Office generations (Microsoft 365 / Office 2016–2024). This is normal.

---

## Prerequisites

- Use **Command Prompt** (recommended: **Run as Administrator**)
- Office must be installed
- The folder should contain:
  - `ospp.vbs`
  - `ospprearm.exe`

---

## Step 1 — Open Command Prompt (Administrator recommended)

1. Press **Start**
2. Search: `cmd`
3. Right-click **Command Prompt**
4. Click **Run as administrator**

---

## Step 2 — Navigate to the Office licensing folder

### 64-bit Office (common)
```bat
cd "C:\Program Files\Microsoft Office\Office16" 
```
###32-bit Office on 64-bit Windows
```bat
cd "C:\Program Files (x86)\Microsoft Office\Office16"

```

### Step 3 — Check Office license status (`ospp.vbs /dstatus`)

Run:

```bat
cscript ospp.vbs /dstatus
```

### Example output (real example)

```
LICENSE NAME: Office 24, Office24ProPlus2024VL_MAK_AE2 edition
LICENSE DESCRIPTION: Office 24, RETAIL(MAK) channel
LICENSE STATUS:  ---OOB_GRACE---
ERROR CODE: 0x4004F00C
ERROR DESCRIPTION: The Software Licensing Service reported that the application is running within the valid grace period.
REMAINING GRACE: 29 days  (43197 minute(s) before expiring)
SKU ID: 84e442c0-87a0-49b5-bcd1-b161b0b35e4b
Last 5 characters of installed product key: YKRPQ
```

---

## How to interpret the output

### `LICENSE STATUS: ---OOB_GRACE---`

Office is in the **Out-Of-Box grace period**:

* Office is usable temporarily
* Office is not fully activated yet
* A grace timer is counting down

### `ERROR CODE: 0x4004F00C`

In this context it’s usually informational:

* The licensing service reports Office is still inside a valid grace period

### `REMAINING GRACE`

Time left before grace expires and Office starts limiting features or prompting for activation.

### `SKU ID`

A GUID that identifies the installed Office product SKU.
You will use this GUID in the rearm command.

### `Last 5 characters of installed product key`

A partial key identifier to confirm which key is installed (without exposing the full key).

---

## Step 4 — Rearm Office (reset/extend grace period)

**Command format:**

```bat
ospprearm.exe <SKU_ID>
```

**Example:**

```bat
ospprearm.exe 84e442c0-87a0-49b5-bcd1-b161b0b35e4b
```

Expected output:

```
Microsoft Office rearm successful.
```

---

## Step 5 — Verify the new status

Run again:

```bat
cscript ospp.vbs /dstatus
```

The **REMAINING GRACE** should typically reset/extend.

---

## Commands Summary (copy/paste block)

```bat
cd "C:\Program Files\Microsoft Office\Office16"
cscript ospp.vbs /dstatus
ospprearm.exe <PASTE_SKU_ID_HERE>
cscript ospp.vbs /dstatus
```

---

## Troubleshooting

### `ospp.vbs` not found

Try the other Office folder:

```bat
cd "C:\Program Files (x86)\Microsoft Office\Office16"
```

### Permission errors / Access denied

Run **Command Prompt as Administrator**.

### `cscript` not recognized

Windows normally includes it. Check if this exists:

* `C:\Windows\System32\cscript.exe`

If it exists, run with full path:

```bat
C:\Windows\System32\cscript.exe ospp.vbs /dstatus
```

---

## Compliance & Disclaimer

This guide is for **legitimate troubleshooting and administrative use**.

* Rearm does not activate Office
* Rearm does not bypass licensing
* Users should obtain and apply proper licensing for long-term use
