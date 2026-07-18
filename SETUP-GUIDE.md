# Destination Laptop - Complete Setup Guide
# Source Laptop ka exact same setup reproduce karne ke liye

---

## STEP 1: Install Programs (CMD mein ek-ek karke)

### Core Dev Tools
```
winget install Git.Git
winget install OpenJS.NodeJS.LTS
winget install Oracle.JDK.17
winget install Python.Python.3.13
winget install GoLang.Go
winget install Google.AndroidStudio
```

### Editors
```
winget install Cursor.Cursor
winget install Microsoft.VisualStudioCode
winget install Obsidian.Obsidian
```

### Cloud/DevOps
```
winget install Amazon.AWSCLI
winget install Google.CloudSDK
winget install Docker.DockerDesktop
winget install cloudflare.cloudflared
```

### Browser & Tools
```
winget install Google.Chrome
winget install GitHub.cli
```

### Package Managers
```
winget install Chocolatey.Chocolatey
powershell -Command "iwr -useb get.scoop.sh | iex"
```

### WSL (Windows Subsystem for Linux)
```
wsl --install
```

---

## STEP 2: Flutter Install

```
git clone https://github.com/flutter/flutter.git C:\src\flutter
```

Flutter version source pe: 3.38.4 (stable channel)
Agar specific version chahiye:
```
cd C:\src\flutter
git checkout 3.38.4
```

---

## STEP 3: ADB / Platform Tools

1. Download: https://developer.android.com/tools/releases/platform-tools
2. Extract to: C:\platform-tools
3. Verify: `adb version`

---

## STEP 4: Environment Variables Set Karo

Settings > System > About > Advanced system settings > Environment Variables

### System Variables (New):

| Variable        | Value                                                  |
|-----------------|--------------------------------------------------------|
| ANDROID_HOME    | C:\Users\Katyayani\AppData\Local\Android\Sdk           |
| JAVA_HOME       | C:\Program Files\Java\jdk-17                           |
| GOPATH          | C:\Users\Katyayani\go                                  |

### System PATH mein ye ADD karo (Edit > New):

```
C:\src\flutter\bin
C:\platform-tools
C:\Python313\Scripts\
C:\Python313\
C:\Program Files\Java\jdk-17\bin
C:\Users\Katyayani\AppData\Local\Android\Sdk\cmdline-tools\latest\bin
C:\Users\Katyayani\AppData\Local\Pub\Cache\bin
C:\Program Files\Go\bin
C:\Program Files\nodejs\
C:\Program Files\Git\cmd
C:\ProgramData\chocolatey\bin
C:\Program Files\Amazon\AWSCLIV2\
C:\Program Files (x86)\Google\Cloud SDK\google-cloud-sdk\bin
C:\Program Files (x86)\cloudflared\
C:\Program Files\Docker\Docker\resources\bin
C:\Program Files\GitHub CLI\
C:\Users\Katyayani\AppData\Roaming\npm
C:\Users\Katyayani\go\bin
```

---

## STEP 5: Android Studio Setup

1. Android Studio kholo
2. SDK Manager kholo (Settings > Android SDK)
3. SDK Location set karo: `C:\Users\Katyayani\AppData\Local\Android\Sdk`
4. Ye SDK Platforms install karo (agar missing hain):
   - Android 14 (API 35)
   - Android 14 (API 34)
   - Android 13 (API 33)
   - Android 12 (API 31)
   - Android 11 (API 30)
   - Android 10 (API 29)
   - Android 9 (API 28)
   - Android 15 (API 36)

5. SDK Tools tab mein ensure karo:
   - Android SDK Build-Tools (36.0.0, 35.0.1, 35.0.0, 34.0.0, 33.0.1, 30.0.3)
   - Android SDK Command-line Tools
   - Android SDK Platform-Tools
   - Android Emulator
   - NDK
   - CMake

---

## STEP 6: NPM Global Packages

Node.js install ke baad:
```
npm install -g firebase-tools vercel netlify-cli
```

---

## STEP 7: Flutter Doctor Check

CMD restart karke:
```
flutter doctor
```

Sab green checkmarks aane chahiye:
- [x] Flutter
- [x] Android toolchain
- [x] Android Studio
- [x] VS Code
- [x] Connected device

Agar koi X aaye to:
```
flutter doctor --android-licenses
```
Accept all licenses.

---

## STEP 8: Verify Everything

CMD restart karke ye sab check karo:
```
git --version
node --version
npm --version
java -version
python --version
go version
flutter --version
dart --version
adb version
gh --version
docker --version
aws --version
gcloud --version
firebase --version
```

---

## IMPORTANT NOTES:

1. Data humne already C:\Users\Katyayani mein copy kar diya hai (StudioProjects, Downloads, Documents etc.)
2. .gradle caches copy hue hain - Gradle sync fast hoga
3. Android SDK data copy hua hai (AppData\Local\Android\Sdk) - SDK dobara download nahi karna padega agar copy sahi hua
4. node_modules folders skip kiye the - har project mein jaake `npm install` karna padega
5. Har install ke baad CMD RESTART karo taaki PATH update ho
