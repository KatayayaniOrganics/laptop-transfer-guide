# Quick Start - 5 Minute Guide

Agar detail nahi padhna, bas ye commands follow karo.

---

## SOURCE LAPTOP (jahan data hai):

### Admin PowerShell mein:
```powershell
# 1. Firewall allow
netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=Yes

# 2. Password set (agar nahi hai)
net user <username> Transfer@123
```

### Settings se:
- Wi-Fi network → **Private** karo
- Advanced sharing settings → **Turn on** network discovery + file sharing

### IP nikalo:
```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object InterfaceAlias -match 'Wi-Fi'
```

---

## DESTINATION LAPTOP (jahan data lena hai):

### CMD mein (3 commands):
```cmd
:: 1. Login
net use \\<SOURCE-IP>\Users /user:<username> Transfer@123

:: 2. Transfer (cache skip version - recommended)
robocopy "\\<SOURCE-IP>\Users\<username>" "C:\Users\<dest-user>\data-transfer" /E /R:1 /W:1 /XJ /MT:32 /TEE /LOG:"C:\Users\<dest-user>\transfer-log.txt" /XD node_modules .cache __pycache__ Temp .gradle .android .pub-cache .dart_tool build AppData fvm .vscode

:: 3. Move to final location (after transfer done)
robocopy "C:\Users\<dest-user>\data-transfer" "C:\Users\<dest-user>" /E /XJ /MOVE /MT:32 /R:1 /W:1 /XD data-transfer node_modules
```

---

## Done! WiFi drop hua? Same command dobara chalao - resume ho jayega.
