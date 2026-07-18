# Laptop to Laptop Data Transfer Guide (WiFi 6)

Complete guide for transferring **400GB+ data** from one Windows laptop to another using WiFi File Sharing, including full dev environment setup on the new machine.

---

## Overview

| Detail | Value |
|--------|-------|
| **Method** | WiFi 6 File Sharing (SMB) |
| **Data Size** | ~280 GB |
| **Tool** | Robocopy (built-in Windows) |
| **OS** | Windows 11 |
| **Resume Support** | Yes (re-run same command) |

---

## Table of Contents

1. [Source Laptop Setup](#1-source-laptop-setup)
2. [Destination Laptop Setup](#2-destination-laptop-commands)
3. [Monitor Progress](#3-monitor-progress)
4. [Move Data to Final Location](#4-move-data-to-final-location)
5. [Dev Environment Setup](#5-dev-environment-setup)
6. [Troubleshooting](#6-troubleshooting)
7. [Reset Source Laptop](#7-reset-source-laptop-optional)

---

## 1. Source Laptop Setup

### 1.1 Make Network Private
```
Settings → Network & Internet → Wi-Fi → Click connected network → Private
```

### 1.2 Enable File and Printer Sharing
```
Control Panel → Network and Sharing Center → Change advanced sharing settings
→ Private section:
   ✅ Turn on network discovery
   ✅ Turn on file and printer sharing
→ Save changes
```

### 1.3 Enable Firewall Rules (Admin PowerShell)
```powershell
netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=Yes
```

### 1.4 Set Account Password (Admin PowerShell)
If account has no password, network access won't work. Set one:
```powershell
net user <username> Transfer@123
```

### 1.5 Get Your IP Address
```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object InterfaceAlias -match 'Wi-Fi' | Select-Object -ExpandProperty IPAddress
```
Note this IP — destination will use it.

### 1.6 Verify Share Exists
```powershell
Get-SmbShare
```
`Users` share pointing to `C:\Users` should be listed.

---

## 2. Destination Laptop Commands

### 2.1 Authenticate to Source
```cmd
net use \\<SOURCE-IP>\Users /user:<username> Transfer@123
```

### 2.2 Start Transfer (Full Copy)
```cmd
robocopy "\\<SOURCE-IP>\Users\<username>" "C:\Users\<dest-username>\<username>-transfer" /E /R:1 /W:1 /XJ /MT:32 /TEE /LOG:"C:\Users\<dest-username>\transfer-log.txt"
```

### 2.3 Start Transfer (Skip Cache/Junk - Recommended)
```cmd
robocopy "\\<SOURCE-IP>\Users\<username>" "C:\Users\<dest-username>\<username>-transfer" /E /R:1 /W:1 /XJ /MT:32 /TEE /LOG:"C:\Users\<dest-username>\transfer-log.txt" /XD node_modules .cache __pycache__ Temp .gradle .android .pub-cache .dart_tool build AppData fvm .vscode
```

### Robocopy Flags Explained

| Flag | Purpose |
|------|---------|
| `/E` | Copy all subdirectories (including empty) |
| `/R:1` | Retry failed files only once |
| `/W:1` | Wait 1 second before retry |
| `/XJ` | Skip junction points (prevents infinite loops in AppData) |
| `/MT:32` | Use 32 threads for parallel copying |
| `/TEE` | Show progress on screen AND write to log |
| `/LOG` | Write log to file |
| `/XD` | Exclude specific directories |

### Resume After Interruption
Just re-run the **exact same command**. Robocopy automatically:
- Skips already-copied files (same name + size + date)
- Retries previously failed files
- Continues with remaining files
- **No duplicates** are created

---

## 3. Monitor Progress

### Check folder size (PowerShell - new window)
```powershell
"{0:N2} GB" -f ((Get-ChildItem "C:\Users\<username>\<username>-transfer" -Recurse -File -Force -EA SilentlyContinue | Measure-Object Length -Sum).Sum/1GB)
```

### Live progress counter (updates every 10 seconds)
```powershell
while ($true) { Clear-Host; "COPIED: {0:N2} GB" -f ((Get-ChildItem "C:\Users\<username>\<username>-transfer" -Recurse -File -Force -EA SilentlyContinue | Measure-Object Length -Sum).Sum/1GB); Start-Sleep 10 }
```
Press `Ctrl+C` to stop the counter (transfer keeps running).

### Check log file
```powershell
Get-Content "C:\Users\<username>\transfer-log.txt" -Tail 15
```

### Check if robocopy is running
```powershell
Get-Process robocopy -EA SilentlyContinue
```

---

## 4. Move Data to Final Location

After transfer completes, data is in `<username>-transfer` folder. Move it to the actual user profile.

### Option A: Explorer (Fastest for same drive)
1. Open `C:\Users\<username>\<username>-transfer`
2. `Ctrl+A` → `Ctrl+X` (cut)
3. Navigate to `C:\Users\<username>`
4. `Ctrl+V` (paste)
5. "Merge?" → Yes to All
6. "Replace?" → Skip All

### Option B: Robocopy with /MOVE
```cmd
robocopy "C:\Users\<username>\<username>-transfer" "C:\Users\<username>" /E /XJ /MOVE /MT:32 /R:1 /W:1 /XD <username>-transfer node_modules
```

### Delete node_modules before moving (saves hours)
```cmd
for /d /r "C:\Users\<username>\<username>-transfer" %d in (node_modules) do @if exist "%d" rmdir /s /q "%d"
```

### Delete transfer folder after moving
```cmd
rmdir /S /Q "C:\Users\<username>\<username>-transfer"
```

---

## 5. Dev Environment Setup

See [SETUP-GUIDE.md](SETUP-GUIDE.md) for complete dev environment installation instructions.

---

## 6. Troubleshooting

### ERROR 53 — Network path not found
**Cause:** Source not reachable (firewall/network profile issue)
**Fix:**
- Ensure source network is **Private** (not Public)
- Run firewall command: `netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=Yes`
- Ensure both laptops are on **same WiFi**

### ERROR 1326 — Username or password incorrect
**Cause:** Authentication failure
**Fix:**
```cmd
net use \\<SOURCE-IP>\Users /delete
net use \\<SOURCE-IP>\Users /user:<username> <password>
```
If account has no password, set one on source:
```powershell
net user <username> Transfer@123
```

### ERROR 2 — File not found (Changing Attributes)
**Cause:** Path too long (>260 characters), common in `node_modules`
**Fix:** Add `/XD node_modules` to robocopy command to skip these folders.

### ERROR 112 — Not enough space on disk
**Cause:** Destination drive full
**Fix:**
1. Delete cache folders from transfer folder:
```cmd
rmdir /S /Q "C:\Users\<username>\<username>-transfer\.gradle"
rmdir /S /Q "C:\Users\<username>\<username>-transfer\.android"
rmdir /S /Q "C:\Users\<username>\<username>-transfer\.cache"
rmdir /S /Q "C:\Users\<username>\<username>-transfer\AppData"
```
2. Re-run robocopy (it resumes)

### ERROR 5 — Access denied
**Cause:** Files locked by running apps or insufficient permissions
**Fix:** Close all apps on source laptop (Android Studio, VS Code, browsers). Re-run robocopy.

### WiFi Changed / IP Changed
1. Check new IP on source: `Get-NetIPAddress -AddressFamily IPv4 | Where-Object InterfaceAlias -match 'Wi-Fi'`
2. Make new network Private
3. Re-authenticate on destination with new IP
4. Re-run robocopy with new IP (resumes from where it stopped)

### Phone Hotspot Not Working
Phone hotspots may have **AP isolation** enabled, which blocks laptop-to-laptop communication. Use a proper WiFi router instead, or use an Ethernet cable for direct connection.

---

## 7. Reset Source Laptop (Optional)

After confirming all data is safe on destination:

1. **Settings** → **System** → **Recovery**
2. **Reset this PC** → **Reset PC**
3. Select **"Remove everything"**
4. Select **"Cloud download"** (fresh Windows)
5. Optional: **Clean data → Yes** (if giving laptop away)
6. Click **Reset**

Takes 30-60 minutes. Everything will be deleted.

---

## Folders Worth Copying vs Skipping

### Copy (Important Data)
| Folder | Why |
|--------|-----|
| StudioProjects | Code projects |
| Downloads | Downloaded files |
| Documents | Documents |
| Desktop | Desktop files |
| Videos, Music, Pictures | Media files |
| Custom project folders | Work data |

### Skip (Regenerable Cache)
| Folder | Size (approx) | Why Skip |
|--------|---------------|----------|
| AppData | ~95 GB | App cache, rebuilds automatically |
| .gradle | ~25 GB | `gradle sync` regenerates |
| .android | ~16 GB | Android SDK cache |
| node_modules | Variable | `npm install` regenerates |
| .cache | ~7 GB | Temp cache |
| .vscode | ~2 GB | Extensions re-download |
| fvm | ~1.5 GB | Flutter version cache |
| build | Variable | Build output |
| .pub-cache | Variable | Dart package cache |

---

## Tips

1. **Close all apps** on source before transfer (reduces locked file errors)
2. **Keep both laptops on charger** (sleep will break transfer)
3. **Use 5GHz WiFi band** (2.4GHz is much slower)
4. **WiFi 6 router** gives best speeds (~80 MB/min)
5. **Ethernet cable** is faster than WiFi (~1 Gbps vs variable WiFi)
6. **Copy in batches** if WiFi is unstable
7. **TeraCopy** or **FreeFileSync** are alternatives with better resume support

---

## License
MIT
