🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote Android TV

### Remote help for the TV.

*A helper on a PC sees your Android TV picture and operates it with a remote control on the screen.* ⚡

![Platform](https://img.shields.io/badge/Platform-Android-0078D6) ![License](https://img.shields.io/badge/License-Free-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-remote-android-tv/)

---

## 📖 About GLX Remote Android TV

### Help on the TV without driving over

Netflix wants an update, the favourite app has disappeared or a menu will not close? With GLX Remote TV a person you trust who uses GLX Remote can help you right on the TV. You tell them the GLX ID and password shown on the TV, press Allow, and they see your TV picture on their PC.

### A remote control like your real one

In the helper's session window there is a remote control next to the TV picture that looks like the one of your device, for example Homatics or Philips Ambilight. With d-pad, OK, Back, Home, volume, playback and buttons for Netflix, YouTube, Prime Video and Disney+. The arrow keys and Enter of the PC keyboard work the same way.

### With the mouse too

The helper can simply click on apps and tiles. A right-click opens the context menu, the mouse's back button goes back, and the mouse wheel scrolls through menus and app rows. Home opens your own launcher, for example Projectivy.

### Chat right on the TV

When the helper writes you a message, it appears at the top right of the TV, no matter which app is running.

### Large, clear and in GLX design

The app fills the whole TV and is easy to use with the remote. GLX ID and password are shown large side by side. The app takes its colours from the design your helper chose in GLX Remote. German and English.

### Always ready

GLX Remote TV starts with the device if you like and stays reachable in the background. Over the internet the connection runs encrypted through the GLX server, in the same network also directly.

### Secure

Without GLX ID and password nobody gets onto your TV, and you confirm every connection on the TV. Disconnect ends the help at any time. Control runs through Android's accessibility service, only during a session you allowed yourself. GLX Remote TV does not read any content.

### Setup

Install the app once, open it and press Enable under Allow control. Then switch on GLX Remote Control in the accessibility settings. After that, GLX ID and password are all you need.

---

## 📸 Overview & Screenshots

### 1️⃣ Start screen with GLX ID and password

<p align="center"><img src="screenshots/01.png" alt="Start screen with GLX ID and password" width="850"></p>

### 2️⃣ Session with chat

<p align="center"><img src="screenshots/02.png" alt="Session with chat" width="850"></p>

### 3️⃣ Connection request

<p align="center"><img src="screenshots/03.png" alt="Connection request" width="850"></p>

---

## ✨ Features

- 🚀 **Help on the TV from far away:** The helper sees the TV picture on the PC and fixes app problems, settings or channel lists without driving over.
- 🧩 **Remote like your real one:** The on-screen remote matches your device (e.g. Homatics, Philips Ambilight) with D-pad, OK, back, home, volume and playback.
- ⚙️ **Streaming app keys:** One click opens Netflix, YouTube, Prime Video or Disney+.
- 🔒 **Mouse control:** Click apps and tiles, right-click for context menus, mouse back button and wheel for scrolling.
- 📂 **Chat on the TV:** Messages from the helper appear in the top right corner over every app.
- ⚡ **Large and clear:** Full-screen app, easy to operate with the TV remote, GLX ID and password shown big side by side.
- 🎨 **Always ready:** Starts with the device if you like and stays reachable in the background.
- 🌍 **Secure:** No access without GLX ID and password, every connection confirmed on the TV, disconnect at any time.
- 🛠️ **Privacy:** Control runs through the Android accessibility service only during a session you allowed; no content is read.
- 📊 **Wide device support:** Android TV and Google TV from Android 6: Homatics, Nvidia Shield, Chromecast with Google TV, Xiaomi, Sony, Philips, TCL and more.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🔗 Who controls, who receives

Control always comes from **GLX Remote Windows**. All other programs in the group are receivers: they show a GLX ID and a password, ask before every connection and can then be viewed and operated.

```mermaid
flowchart LR
    W["🖥️ GLX Remote Windows<br/>(helper)"]
    W -- controls --> W2["🖥️ GLX Remote Windows<br/>on another PC"]
    W -- controls --> C["💻 GLX Remote Client<br/>(installed)"]
    W -- controls --> Q["⚡ GLX Remote Quick<br/>(no installation)"]
    W -- controls --> A["📱 GLX Remote Android<br/>(phone, tablet)"]
    W -- controls --> T["📺 GLX Remote TV<br/>(Android TV, Google TV, Fire TV)"]
    G(["🌐 GLX server<br/>GLX Remote relay"]) -. relays over the internet .- W
```

| Program | Device | Role |
|---|---|---|
| **GLX Remote Windows** | Windows 10 and 11 | **Controls** other devices and can also receive help |
| **GLX Remote Client** | Windows | **Receives**, installed once, waits in the notification area |
| **GLX Remote Quick** | Windows, a single EXE | **Receives**, no installation, new password for every session |
| **GLX Remote Android** | Android phones and tablets from Android 6 | **Receives**, picture and chat, control via accessibility service |
| **GLX Remote Android TV** (app "GLX Remote TV") | Android TV, Google TV, Fire TV from Android 6 | **Receives**, with a remote control in the helper's session window |
| GLX server (GLX Remote relay) | Server | Brokers connections over the internet and only passes on the end-to-end encrypted data |

- On the same network devices connect **directly**, over the internet through the **GLX server**.
- GLX Remote Windows and GLX Remote Client can also be linked to a **GLX Cloud**. Cloud administrators then control the PC right in the web browser (for example in GLX Browser, Chrome, Edge or Firefox).
- The installed version and Quick share the same GLX ID on a PC. When the installed version starts, it closes a running Quick. When Quick starts while the installed version is running, it brings that window to the front and closes itself.

### 📺 The app on the TV

| Area | Content |
|---|---|
| **Get help** (left) | GLX ID and password large side by side, buttons "Allow remote access" and "New password", "Start with the device" (already on for TVs), "Home screen" |
| **Allow control** (right) | Turn-on button straight to the accessibility settings, with help if the switch jumps back (accessibility shortcut or one-time unlock from the PC) |
| **Running session** (right) | "Connected to …", Disconnect button and the latest chat messages |

- The page fills the TV in landscape without scrolling and can be operated entirely with the **TV remote**.
- Starts from the Android TV and Google TV launcher, with its own TV banner.
- Messages from the helper appear **at the top right above any app**, also in the launcher.
- Takes over the **design** the helper set in GLX Remote Windows (12 designs: GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silbermuschel, High contrast).
- German or English, depending on the device language.

### 🏠 Your own launcher as home screen

Many people use their own launcher instead of the normal home screen. The helper's Home key opens exactly the launcher you really use. With the "Home screen" button in the app you cycle through the automatically detected launcher, every installed launcher and System.

Detected among others: Projectivy, Google TV, Android TV home, Fire TV, ATV Launcher (Free and Pro), Wolf Launcher, Nova Launcher, Microsoft Launcher.

### 🎮 What the helper can do from the PC

- **Remote control** fixed to the right of the TV picture, in the look of your device: **Homatics**, **Philips (Ambilight)** or **Android TV**. The look is chosen automatically from manufacturer, model and device name (Philips also as TP Vision or by model number).
- Remote keys: power menu, settings, D-pad with OK, back, home, recent apps, volume up, volume down, mute, notifications, previous track, play/pause, next track.
- **App keys:** Netflix, YouTube, Prime Video, Disney+ (Homatics), Netflix and YouTube (Philips), Netflix, YouTube, Prime Video and Google Play (Android TV).
- **Keyboard:** arrow keys and Enter work like the remote, typing works directly.
- **Mouse:** click apps and tiles, right click = context menu, mouse back button = back. The **mouse wheel** scrolls app rows left and right, otherwise up and down, also beyond the visible edge. Shift + mouse wheel scrolls rows sideways.
- **14 device keys** in the "Keys" menu, plus Display (quality, 5 to 30 frames per second), Snip, Chat, Reload, Full screen and Disconnect.
- If control is off on the TV, the remote on the helper's side shows a notice.

### 📡 Devices

| Device type | Notes |
|---|---|
| Android TV | from Android 6, e.g. Homatics, Nvidia Shield, Xiaomi, Philips, Sony (older models), Metz, Telefunken |
| Google TV | e.g. Chromecast with Google TV, Google TV Streamer, Sony from 2021, TCL, Sharp |
| Fire TV | Fire TV Stick and Cube; if the entry is missing in accessibility, viewing and chat still work |
| Not possible | TVs without Android: Samsung (Tizen), LG (webOS), Hisense with VIDAA, Philips with Titan OS |

From Android 13 the app uses real D-pad commands, on older devices it moves the focus itself. Even with Android 6 almost everything works on the TV.

### 🔐 Connection and security

- **GLX ID** with 9 digits, stays the same on the device. **Password** with 6 characters without look-alikes, "New password" at any time.
- Every connection needs GLX ID, password and your **confirmation** (declined after 60 seconds without an answer). Then Android itself asks once more for screen sharing ("Start now").
- After **5 wrong passwords** further attempts are blocked for **5 minutes**.
- Same protocol as GLX Remote for Windows: **end-to-end encryption** with ECDH P-256 and AES-GCM, password proof via HMAC-SHA256. Directly on the home network, over the internet through the GLX server (TLS, the app brings the certificate itself for Android 6 and 7).
- Control runs through the **accessibility service "GLX Remote Steuerung"**, only during a session you allowed. No developer or debugging mode needed, GLX Remote does not read any content.
- Switch **"Allow remote access"**: off = nobody can connect.
- **Back** on the start page asks: **Close** completely or stay reachable **In background**.
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Android TV or Google TV from Android 6
- The helper needs GLX Remote Windows

---

## 🧪 Trial & License

Free of charge.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-android-tv/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Remote Android TV belongs to these GLX program groups:

**GLX Remote** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Windows](https://github.com/Dreamdancer100/GLX-Remote-Windows) – remote support for Windows PCs, Android phones and Android TV
- [GLX Remote Client](https://github.com/Dreamdancer100/GLX-Remote-Client) – free receiver for remote help on Windows
- [GLX Remote Quick](https://github.com/Dreamdancer100/GLX-Remote-Quick) – portable remote help for Windows, no installation
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – remote support from your Mac
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – free Mac app to receive remote help
- [GLX Remote Android](https://github.com/Dreamdancer100/GLX-Remote-Android) – free remote help for Android phones and tablets

**Android TV** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-android-tv&type=repositories)
- [GLX Media Android TV](https://github.com/Dreamdancer100/GLX-Media-Android-TV) – Android TV / Google TV app for GLX Media Server
- [GLX Media TV One](https://github.com/Dreamdancer100/GLX-Media-TV-One) – standalone media library for Android TV, no server needed
- [GLX Explorer TV](https://github.com/Dreamdancer100/GLX-Explorer-TV) – file manager for Android TV

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
