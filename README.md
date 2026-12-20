# Clawd-Meter: Firmware Releases

**[English](#english)** · **[Deutsch](#deutsch)**

> Unofficial hobby project, not affiliated with Anthropic. "Claude" is a trademark of Anthropic.
> Inoffizielles Bastelprojekt, nicht von Anthropic. „Claude“ ist eine Marke von Anthropic.

---

<a id="english"></a>

## English

This repository contains **only prebuilt firmware files**, no source code.
They are for a small desk display that shows the usage of a Claude plan
(5-hour window, week, models), plus a clock, weather and the animated pixel mascot **Clawd**.

The display is an **ESP32-2432S028R** ("Cheap Yellow Display", 2.8 inch, 320×240).
The firmware is a private continuation of
[monsieurfux/clawd-meter](https://github.com/monsieurfux/clawd-meter) v1.1.6, which builds on
[glimmer](https://github.com/Avinava/glimmer) and
[clawd-mochi](https://github.com/yousifamanuel/clawd-mochi) (all MIT licensed, see [LICENSE](LICENSE)).
The source code is maintained privately. This repo only hosts the files, so the displays can update themselves.

### What a release contains

| File | Purpose |
|---|---|
| `clawd-meter-full-esp32-cyd.bin` | Everything in one file, for the **first flash over USB** at address `0x0`. Erases all settings. |
| `firmware.bin` | The program, for updates over WiFi. |
| `littlefs.bin` | Web interface and fonts, for updates over WiFi. |
| `manifest.json` | Version number, download URLs, sizes and SHA-256 checksums. |

The changes in each version are listed in its [release](../../releases).

### Flashing a new display

1. Download the latest file:
   [clawd-meter-full-esp32-cyd.bin](../../releases/latest/download/clawd-meter-full-esp32-cyd.bin)
2. Connect the display to your computer with a USB **data cable**.
3. In Chrome or Edge, open <https://espressif.github.io/esptool-js/>, set the baud rate to `921600`,
   click "Connect" and choose the display's port (e.g. *CH340*).
4. Flash address `0x0`, select the `.bin`, click "Program". It takes about a minute.
5. The display opens the WiFi network `clawd-setup`. Join it, open <http://192.168.4.1>
   and enter your own WiFi (2.4 GHz). After that it can be reached at `http://clawd-<word>.local`
   (the address is shown at the bottom of the overview screen).

### Updates

From version 1.1.7 on, the display updates itself: the web interface shows
"Update available", then go to the **Device** tab and click **Install update**.
WiFi, login and settings are kept.

The display loads `releases/latest/download/manifest.json` from this repository, only over HTTPS with
a verified certificate. Every file is checked against its SHA-256 checksum before it becomes active.
If a download fails, the current version simply keeps running.

Displays with version 1.1.6 or older do not have room for this in their memory yet and need
one flash over USB as described above.

### Privacy

The files contain no credentials. Everyone enters their WiFi password and Claude login
on their own display. They stay on the device and are not uploaded anywhere.

---

<a id="deutsch"></a>

## Deutsch

Dieses Repository enthält **nur fertige Firmware-Dateien**, keinen Quellcode.
Sie sind für ein kleines Schreibtisch-Display, das die Nutzung eines Claude-Abos anzeigt
(5-Stunden-Fenster, Woche, Modelle), dazu Uhr, Wetter und das animierte Pixel-Maskottchen **Clawd**.

Das Display ist ein **ESP32-2432S028R** („Cheap Yellow Display“, 2,8 Zoll, 320×240).
Die Firmware ist eine private Weiterentwicklung von
[monsieurfux/clawd-meter](https://github.com/monsieurfux/clawd-meter) v1.1.6, das auf
[glimmer](https://github.com/Avinava/glimmer) und
[clawd-mochi](https://github.com/yousifamanuel/clawd-mochi) aufbaut (alle MIT-Lizenz, siehe [LICENSE](LICENSE)).
Der Quellcode wird privat gepflegt. Hier liegen nur die Dateien, damit sich die Displays selbst aktualisieren können.

### Was in einem Release steckt

| Datei | Wofür |
|---|---|
| `clawd-meter-full-esp32-cyd.bin` | Alles in einer Datei, für das **erste Flashen per USB** an Adresse `0x0`. Löscht alle Einstellungen. |
| `firmware.bin` | Das Programm, für Updates über WLAN. |
| `littlefs.bin` | Web-Oberfläche und Schriften, für Updates über WLAN. |
| `manifest.json` | Versionsnummer, Download-Adressen, Größen und SHA-256-Prüfsummen. |

Die Änderungen jeder Version stehen beim jeweiligen [Release](../../releases).

### Ein neues Display flashen

1. Neueste Datei laden:
   [clawd-meter-full-esp32-cyd.bin](../../releases/latest/download/clawd-meter-full-esp32-cyd.bin)
2. Display per USB-**Datenkabel** an den PC anschließen.
3. In Chrome oder Edge <https://espressif.github.io/esptool-js/> öffnen, Baudrate `921600`, „Connect“,
   den Anschluss des Displays wählen (z. B. *CH340*).
4. Flash Address `0x0`, die `.bin` auswählen, „Program“. Dauert etwa eine Minute.
5. Das Display öffnet das WLAN `clawd-setup`. Damit verbinden, <http://192.168.4.1> öffnen
   und das eigene WLAN (2,4 GHz) eintragen. Danach ist es unter `http://clawd-<wort>.local` erreichbar
   (die Adresse steht unten auf der Übersicht).

### Updates

Ab Version 1.1.7 aktualisiert sich das Display selbst: In der Web-Oberfläche erscheint
„Update verfügbar“, dann Reiter **Gerät > Update installieren**. WLAN, Zugangsdaten und Einstellungen
bleiben dabei erhalten.

Das Display lädt `releases/latest/download/manifest.json` aus diesem Repository, nur über HTTPS mit
geprüftem Zertifikat. Jede Datei wird mit ihrer SHA-256-Prüfsumme kontrolliert, bevor sie aktiv wird.
Bricht ein Download ab, läuft die bisherige Version einfach weiter.

Displays mit einer Version bis 1.1.6 haben dafür noch keinen Platz im Speicher und brauchen
einmal das Flashen per USB wie oben beschrieben.

### Datenschutz

Die Dateien enthalten keine Zugangsdaten. WLAN-Passwort und Claude-Zugang trägt jede Person
selbst auf ihrem Display ein. Sie bleiben auf dem Gerät und werden nirgendwohin hochgeladen.
