# Clawd-Meter: Firmware-Releases

Dieses Repository enthält **nur fertige Firmware-Dateien**, keinen Quellcode.
Sie sind für ein kleines Schreibtisch-Display, das die Nutzung eines Claude-Abos anzeigt
(5-Stunden-Fenster, Woche, Modelle), dazu Uhr, Wetter und das animierte Pixel-Maskottchen **Clawd**.

Das Display ist ein **ESP32-2432S028R** („Cheap Yellow Display“, 2,8 Zoll, 320×240).
Die Firmware ist eine private Weiterentwicklung von
[monsieurfux/clawd-meter](https://github.com/monsieurfux/clawd-meter) v1.1.6, das auf
[glimmer](https://github.com/Avinava/glimmer) und
[clawd-mochi](https://github.com/yousifamanuel/clawd-mochi) aufbaut (alle MIT-Lizenz, siehe [LICENSE](LICENSE)).
Der Quellcode wird privat gepflegt. Hier liegen nur die Dateien, damit sich die Displays selbst aktualisieren können.

> Inoffizielles Bastelprojekt, nicht von Anthropic. „Claude“ ist eine Marke von Anthropic.

## Was in einem Release steckt

| Datei | Wofür |
|---|---|
| `clawd-meter-full-esp32-cyd.bin` | Alles in einer Datei, für das **erste Flashen per USB** an Adresse `0x0`. Löscht alle Einstellungen. |
| `firmware.bin` | Das Programm, für Updates über WLAN. |
| `littlefs.bin` | Web-Oberfläche und Schriften, für Updates über WLAN. |
| `manifest.json` | Versionsnummer, Download-Adressen, Größen und SHA-256-Prüfsummen. |

Die Änderungen jeder Version stehen beim jeweiligen [Release](../../releases).

## Ein neues Display flashen

1. Neueste Datei laden:
   [clawd-meter-full-esp32-cyd.bin](../../releases/latest/download/clawd-meter-full-esp32-cyd.bin)
2. Display per USB-**Datenkabel** an den PC anschließen.
3. In Chrome oder Edge <https://espressif.github.io/esptool-js/> öffnen, Baudrate `921600`, „Connect“,
   den Anschluss des Displays wählen (z. B. *CH340*).
4. Flash Address `0x0`, die `.bin` auswählen, „Program“. Dauert etwa eine Minute.
5. Das Display öffnet das WLAN `clawd-setup`. Damit verbinden, <http://192.168.4.1> öffnen
   und das eigene WLAN (2,4 GHz) eintragen. Danach ist es unter `http://clawd-<wort>.local` erreichbar
   (die Adresse steht unten auf der Übersicht).

## Updates

Ab Version 1.1.7 aktualisiert sich das Display selbst: In der Web-Oberfläche erscheint
„Update verfügbar“, dann Reiter **Gerät > Update installieren**. WLAN, Zugangsdaten und Einstellungen
bleiben dabei erhalten.

Das Display lädt `releases/latest/download/manifest.json` aus diesem Repository, nur über HTTPS mit
geprüftem Zertifikat. Jede Datei wird mit ihrer SHA-256-Prüfsumme kontrolliert, bevor sie aktiv wird.
Bricht ein Download ab, läuft die bisherige Version einfach weiter.

Displays mit einer Version bis 1.1.6 haben dafür noch keinen Platz im Speicher und brauchen
einmal das Flashen per USB wie oben beschrieben.

## Datenschutz

Die Dateien enthalten keine Zugangsdaten. WLAN-Passwort und Claude-Zugang trägt jede Person
selbst auf ihrem Display ein. Sie bleiben auf dem Gerät und werden nirgendwohin hochgeladen.

---

**English:** Prebuilt firmware for a small ESP32 desk display that shows Claude plan usage,
based on [monsieurfux/clawd-meter](https://github.com/monsieurfux/clawd-meter) (MIT).
The source is maintained privately. This repo only hosts the release files, which the devices download
for their built-in update (HTTPS + SHA-256 check). New boards: flash
`clawd-meter-full-esp32-cyd.bin` at `0x0`. Unofficial hobby project, not affiliated with Anthropic.
