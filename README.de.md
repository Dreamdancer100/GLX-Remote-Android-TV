🌍 Sprachen: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote Android TV

### Fernhilfe für den Fernseher.

*Ein Helfer am PC sieht das Bild deines Android-TV-Geräts und bedient es mit einer Fernbedienung auf dem Bildschirm.* ⚡

![Platform](https://img.shields.io/badge/Platform-Android-0078D6) ![License](https://img.shields.io/badge/License-Kostenlos-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Neueste Version: [Releases](../../releases/latest)  
👉 Shop und Lizenzen: [glx-tools.de](https://glx-tools.de/product/glx-remote-android-tv/)

---

## 📖 Über GLX Remote Android TV

### Hilfe am Fernseher, ohne vorbeizufahren

Netflix fragt nach einem Update, die Lieblings-App ist verschwunden oder ein Menü lässt sich nicht mehr schließen? Mit GLX Remote TV kann dir eine vertraute Person, die GLX Remote Server nutzt, direkt am Fernseher helfen. Du nennst ihr die GLX-ID und das Passwort, die auf dem Fernseher stehen, drückst auf Erlauben, und sie sieht dein Fernsehbild auf ihrem PC.

### Eine Fernbedienung wie deine echte

Im Sitzungsfenster beim Helfer steht rechts neben dem Fernsehbild eine Fernbedienung, die so aussieht wie die deines Geräts, zum Beispiel Homatics oder Philips Ambilight. Mit Steuerkreuz, OK, Zurück, Startseite, Lautstärke, Wiedergabe und Tasten für Netflix, YouTube, Prime Video und Disney+. Die Pfeiltasten und Enter der PC-Tastatur funktionieren genauso.

### Auch mit der Maus

Der Helfer kann auf Apps und Kacheln einfach klicken. Ein Rechtsklick öffnet das Kontextmenü, die Zurück-Taste der Maus geht zurück, und mit dem Mausrad blättert er durch Menüs und App-Reihen. Die Startseite öffnet deinen eigenen Launcher, zum Beispiel Projectivy.

### Chat direkt auf dem Fernseher

Schreibt dir der Helfer eine Nachricht, erscheint sie oben rechts auf dem Fernseher, ganz gleich, welche App gerade läuft.

### Groß, klar und im GLX-Design

Die App füllt den ganzen Fernseher und lässt sich bequem mit der Fernbedienung bedienen. GLX-ID und Passwort stehen groß nebeneinander. Die Farben übernimmt die App vom Design, das dein Helfer in GLX Remote Server eingestellt hat. Deutsch und Englisch.

### Immer bereit

GLX Remote TV startet auf Wunsch mit dem Gerät und bleibt im Hintergrund erreichbar. Über das Internet läuft die Verbindung verschlüsselt über den GLX-Server, im selben Netzwerk auch direkt.

### Sicher

Ohne GLX-ID und Passwort kommt niemand auf deinen Fernseher, und jede Verbindung musst du am Fernseher bestätigen. Mit Trennen beendest du die Hilfe jederzeit. Die Steuerung läuft über die Bedienungshilfe von Android, nur während einer Sitzung, die du selbst erlaubt hast. GLX Remote TV liest dabei keine Inhalte mit.

### Einrichtung

Einmal die App installieren, öffnen und unter Steuerung erlauben auf Einschalten drücken. In den Bedienungshilfen dann GLX Remote Steuerung einschalten. Danach reichen GLX-ID und Passwort.

---

## 📸 Überblick & Screenshots

### 1️⃣ Startbildschirm mit GLX-ID und Passwort

<p align="center"><img src="screenshots/01.png" alt="Startbildschirm mit GLX-ID und Passwort" width="850"></p>

### 2️⃣ Sitzung mit Chat

<p align="center"><img src="screenshots/02.png" alt="Sitzung mit Chat" width="850"></p>

### 3️⃣ Verbindungsanfrage

<p align="center"><img src="screenshots/03.png" alt="Verbindungsanfrage" width="850"></p>

---

## ✨ Funktionen

- 🚀 **Hilfe am Fernseher aus der Ferne:** Der Helfer sieht das TV-Bild am PC und behebt Probleme mit Apps, Einstellungen oder Senderlisten, ohne vorbeizufahren.
- 🧩 **Fernbedienung wie deine echte:** Die Bildschirm-Fernbedienung passt zu deinem Gerät (z. B. Homatics, Philips Ambilight) mit Steuerkreuz, OK, Zurück, Home, Lautstärke und Wiedergabe.
- ⚙️ **Tasten für Streaming-Apps:** Ein Klick öffnet Netflix, YouTube, Prime Video oder Disney+.
- 🔒 **Maussteuerung:** Apps und Kacheln anklicken, Rechtsklick für Kontextmenüs, Maus-Zurück-Taste und Mausrad zum Blättern.
- 📂 **Chat auf dem Fernseher:** Nachrichten des Helfers erscheinen oben rechts über jeder App.
- ⚡ **Groß und übersichtlich:** Vollbild-App, einfach mit der TV-Fernbedienung zu bedienen, GLX-ID und Passwort groß nebeneinander.
- 🎨 **Immer bereit:** Startet auf Wunsch mit dem Gerät und bleibt im Hintergrund erreichbar.
- 🌍 **Sicher:** Kein Zugriff ohne GLX-ID und Passwort, jede Verbindung wird am Fernseher bestätigt, jederzeit trennbar.
- 🛠️ **Datenschutz:** Die Steuerung läuft über die Android-Bedienungshilfe nur während einer von dir erlaubten Sitzung; es werden keine Inhalte gelesen.
- 📊 **Viele Geräte:** Android TV und Google TV ab Android 6: Homatics, Nvidia Shield, Chromecast mit Google TV, Xiaomi, Sony, Philips, TCL und mehr.

---

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

### 🔗 Wer steuert, wer empfängt

Gesteuert wird immer von **GLX Remote Windows** aus. Alle anderen Programme der Gruppe sind Empfänger: Sie zeigen eine GLX-ID und ein Passwort, fragen vor jeder Verbindung nach und lassen sich dann sehen und bedienen.

```mermaid
flowchart LR
    W["🖥️ GLX Remote Windows<br/>(Helfer)"]
    W -- steuert --> W2["🖥️ GLX Remote Windows<br/>auf einem anderen PC"]
    W -- steuert --> C["💻 GLX Remote Client<br/>(installiert)"]
    W -- steuert --> Q["⚡ GLX Remote Quick<br/>(ohne Installation)"]
    W -- steuert --> A["📱 GLX Remote Android<br/>(Handy, Tablet)"]
    W -- steuert --> T["📺 GLX Remote TV<br/>(Android TV, Google TV, Fire TV)"]
    G(["🌐 GLX-Server<br/>GLX Remote Vermittlung"]) -. reicht übers Internet durch .- W
```

| Programm | Gerät | Rolle |
|---|---|---|
| **GLX Remote Windows** | Windows 10 und 11 | **Steuert** andere Geräte und kann selbst Hilfe bekommen |
| **GLX Remote Client** | Windows | **Empfängt**, einmal installiert, wartet im Infobereich |
| **GLX Remote Quick** | Windows, eine einzelne EXE | **Empfängt**, ohne Installation, neues Passwort für jede Sitzung |
| **GLX Remote Android** | Android-Handy und Tablet ab Android 6 | **Empfängt**, Bild und Chat, Steuerung per Bedienungshilfe |
| **GLX Remote Android TV** (App „GLX Remote TV“) | Android TV, Google TV, Fire TV ab Android 6 | **Empfängt**, mit Fernbedienung im Sitzungsfenster des Helfers |
| GLX-Server (GLX Remote Vermittlung) | Server | Vermittelt Verbindungen übers Internet und reicht die Ende-zu-Ende verschlüsselten Daten nur durch |

- Im selben Netzwerk verbinden sich die Geräte **direkt**, übers Internet über den **GLX-Server**.
- GLX Remote Windows und GLX Remote Client lassen sich zusätzlich mit einer **GLX Cloud** verknüpfen. Verwalter der Cloud steuern den PC dann direkt im Webbrowser (zum Beispiel im GLX Browser, in Chrome, Edge oder Firefox).
- Installierte Version und Quick teilen sich auf einem PC dieselbe GLX-ID. Startet die installierte Version, beendet sie ein laufendes Quick. Startet Quick, während die installierte Version läuft, holt es deren Fenster nach vorn und schließt sich.

### 📺 Die App auf dem Fernseher

| Bereich | Inhalt |
|---|---|
| **Hilfe bekommen** (links) | GLX-ID und Passwort groß nebeneinander, Knöpfe „Fernzugriff erlauben“ und „Neues Passwort“, „Mit dem Gerät starten“ (beim TV schon an), „Startseite“ |
| **Steuerung erlauben** (rechts) | Einschalten-Knopf direkt zu den Bedienungshilfen, mit Hilfe, falls der Schalter zurückspringt (Bedienungshilfen-Kurzbefehl oder einmalige Freigabe vom PC) |
| **Laufende Sitzung** (rechts) | „Verbunden mit …“, Trennen-Knopf und die letzten Chat-Nachrichten |

- Die Seite füllt den Fernseher im Querformat ohne Blättern und lässt sich komplett mit der **TV-Fernbedienung** bedienen.
- Startet im Launcher von Android TV und Google TV, mit eigenem TV-Banner.
- Nachrichten des Helfers erscheinen **oben rechts über jeder App**, auch im Launcher.
- Übernimmt das **Design**, das der Helfer in GLX Remote Windows eingestellt hat (12 Designs: GLX Neon, Dunkel, Hell, Schwarz, Ozean, Wald, Abendrot, Rubin, Sand, Lavendel, Silbermuschel, Hoher Kontrast).
- Deutsch oder Englisch, je nach Gerätesprache.

### 🏠 Eigener Launcher als Startseite

Viele nutzen statt der normalen Startseite einen eigenen Launcher. Die Taste „Startseite“ des Helfers öffnet genau den Launcher, den du wirklich benutzt. Mit dem Knopf „Startseite“ in der App wechselst du reihum zwischen automatisch erkanntem Launcher, jedem installierten Launcher und System.

Erkannt werden unter anderem: Projectivy, Google TV, Android TV Startseite, Fire TV, ATV Launcher (Free und Pro), Wolf Launcher, Nova Launcher, Microsoft Launcher.

### 🎮 Was der Helfer am PC machen kann

- **Fernbedienung** fest rechts neben dem Fernsehbild, im Aussehen deines Geräts: **Homatics**, **Philips (Ambilight)** oder **Android TV**. Die Form wird anhand von Hersteller, Modell und Gerätename automatisch gewählt (Philips auch als TP Vision oder über die Modellnummer).
- Tasten der Fernbedienung: Ausschalten-Menü, Einstellungen, Steuerkreuz mit OK, Zurück, Startseite, zuletzt benutzte Apps, Lauter, Leiser, Ton aus, Benachrichtigungen, Vorheriger Titel, Wiedergabe/Pause, Nächster Titel.
- **App-Tasten:** Netflix, YouTube, Prime Video, Disney+ (Homatics), Netflix und YouTube (Philips), Netflix, YouTube, Prime Video und Google Play (Android TV).
- **Tastatur:** Pfeiltasten und Enter wirken wie die Fernbedienung, Tippen geht direkt.
- **Maus:** auf Apps und Kacheln klicken, Rechtsklick = Kontextmenü, Zurück-Taste der Maus = Zurück. Das **Mausrad** blättert auf App-Reihen nach links und rechts, sonst hoch und runter, auch über den sichtbaren Rand hinaus. Umschalt + Mausrad blättert Reihen seitwärts.
- **14 Gerätetasten** im Menü „Tasten“, dazu Anzeige (Qualität, 5 bis 30 Bilder pro Sekunde), Ausschnitt, Chat, Neu laden, Vollbild und Trennen.
- Ist die Steuerung am Fernseher aus, zeigt die Fernbedienung beim Helfer einen Hinweis.

### 📡 Geräte

| Geräteart | Hinweise |
|---|---|
| Android TV | ab Android 6, z. B. Homatics, Nvidia Shield, Xiaomi, Philips, Sony (ältere Modelle), Metz, Telefunken |
| Google TV | z. B. Chromecast mit Google TV, Google TV Streamer, Sony ab 2021, TCL, Sharp |
| Fire TV | Fire TV Stick und Cube; fehlt der Eintrag in den Bedienungshilfen, gehen Ansehen und Chat trotzdem |
| Nicht möglich | Fernseher ohne Android: Samsung (Tizen), LG (webOS), Hisense mit VIDAA, Philips mit Titan OS |

Ab Android 13 nutzt die App echte Steuerkreuz-Befehle, auf älteren Geräten gibt sie den Fokus selbst weiter. Auch mit Android 6 geht am Fernseher fast alles.

### 🔐 Verbindung und Sicherheit

- **GLX-ID** mit 9 Ziffern, bleibt auf dem Gerät gleich. **Passwort** mit 6 Zeichen ohne Verwechslungsgefahr, „Neues Passwort“ jederzeit.
- Jede Verbindung braucht GLX-ID, Passwort und deine **Bestätigung** (nach 60 Sekunden ohne Antwort abgelehnt). Danach fragt Android selbst noch einmal nach der Bildschirmfreigabe („Jetzt starten“).
- Nach **5 falschen Passwörtern** sind weitere Versuche **5 Minuten** gesperrt.
- Gleiches Protokoll wie GLX Remote für Windows: **Ende-zu-Ende-Verschlüsselung** mit ECDH P-256 und AES-GCM, Passwortnachweis per HMAC-SHA256. Im Heimnetz direkt, übers Internet über den GLX-Server (TLS, das Zertifikat bringt die App für Android 6 und 7 selbst mit).
- Die Steuerung läuft über die **Bedienungshilfe „GLX Remote Steuerung“**, nur während einer Sitzung, die du erlaubt hast. Kein Entwickler- oder Debugging-Modus nötig, GLX Remote liest keine Inhalte mit.
- Schalter **„Fernzugriff erlauben“**: aus = niemand kann sich verbinden.
- **Zurück** auf der Startseite fragt: ganz **Beenden** oder **Im Hintergrund** erreichbar bleiben.
<!-- glx-inhalt:end -->

---

## 🧩 Systemanforderungen

- Android TV oder Google TV ab Android 6
- Der Helfer braucht GLX Remote Windows

---

## 🧪 Testzeitraum & Lizenz

Kostenlos.

---

## 🔗 Mehr zu diesem Produkt

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-android-tv/)  
Support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX Remote Android TV gehört zu diesen GLX Programmgruppen:

**GLX Remote** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Windows](https://github.com/Dreamdancer100/GLX-Remote-Windows) – Fernwartung für Windows-PCs, Android-Handys und Android TV
- [GLX Remote Client](https://github.com/Dreamdancer100/GLX-Remote-Client) – kostenloser Empfänger für Fernhilfe unter Windows
- [GLX Remote Quick](https://github.com/Dreamdancer100/GLX-Remote-Quick) – portable Fernhilfe für Windows, ohne Installation
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – Fernwartung vom Mac aus
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – kostenlose Mac-App, um Fernhilfe zu empfangen
- [GLX Remote Android](https://github.com/Dreamdancer100/GLX-Remote-Android) – kostenlose Fernhilfe für Android-Handys und Tablets

**Android TV** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-android-tv&type=repositories)
- [GLX Media Android TV](https://github.com/Dreamdancer100/GLX-Media-Android-TV) – Android-TV- und Google-TV-App für den GLX Media Server
- [GLX Media TV One](https://github.com/Dreamdancer100/GLX-Media-TV-One) – eigenständige Mediathek für Android TV, ganz ohne Server
- [GLX Explorer TV](https://github.com/Dreamdancer100/GLX-Explorer-TV) – Dateimanager für Android TV

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

Copyright © 2026 GLX Tools – Gordon Lehmann. Alle Rechte vorbehalten.  
Dies ist proprietäre kommerzielle Software. Es wird keine Open-Source-Lizenz gewährt. Dieses Repository enthält nur Release-Downloads und Dokumentation; der Quelltext wird nicht veröffentlicht.

---

<div align="center">Mit ❤️ gemacht von **Dreamdancer100**</div>
