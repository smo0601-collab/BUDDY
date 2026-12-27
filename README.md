# PCBuddy – Desk-Companion für ESP32-C3 SuperMini

<p align="center">
  <img src="docs/img/emotions.gif" alt="PCBuddy zeigt verschiedene Emotionen auf dem OLED" width="430">
</p>

**PCBuddy** ist ein kleiner Schreibtisch-Begleiter mit animierten OLED-Augen. Er reagiert auf Berührung, Schütteln und
Schaukeln, zeigt die Uhrzeit (in 7 verspielten Designs), Wetter und Nachrichten, weckt dich und erinnert an Termine und lässt sich
komplett über eine Web-Oberfläche im Heimnetz steuern. Auch Firmware-Updates gehen per WLAN.

- **Board:** ESP32-C3 SuperMini
- **Display:** 0,96" OLED SSD1306 **oder** 1,3" OLED SH1106 (128×64, I²C), umschaltbar ohne neu zu kompilieren
- **Sprache der Oberfläche:** Deutsch

---

## Inhalt

- [Funktionen](#funktionen)
- [Bilder](#bilder)
- [Teileliste](#teileliste)
- [Verdrahtung](#verdrahtung)
- [Installation](#installation)
- [Ersteinrichtung](#ersteinrichtung)
- [Bedienung am Gerät](#bedienung-am-gerät)
- [Web-Dashboard](#web-dashboard)
- [Firmware-Update per WLAN](#firmware-update-per-wlan)
- [Steuerung per HTTP-API und USB](#steuerung-per-http-api-und-usb)
- [Fehlersuche](#fehlersuche)
- [Projektaufbau](#projektaufbau)
- [Änderungen](#änderungen) · [Lizenz](#lizenz)

---

## Funktionen

| Bereich | Was PCBuddy kann |
|---|---|
| **Gesicht** | 21 animierte Emotionen mit Blinzeln und Umherschauen, z. B. lachen, pochendes Herz, Sternaugen, schwindelig, wütend mit Feuer, „Uh“ |
| **Auto-Wechsel** | Emotionen laufen von selbst durch, als Durchlauf oder ab und zu im Leerlauf. Welche dabei sind, ist wählbar. |
| **Touch** | Tippen, Doppeltipp, 3× Tippen, langes Drücken (TTP223) |
| **Bewegung** | Schütteln macht ihn wütend, langsames Schaukeln gibt ein „Uh“-Gesicht, lange schaukeln macht ihn schwindelig |
| **8 Uhr-Designs** | Pac-Man, Fallende Blöcke, Schlange, Raumschiff, Katze, Klappzahlen, Tischtennis, Baustelle – oder jede Stunde ein anderes. Die neue Ziffer kommt immer genau zur vollen Minute. |
| **Wecker** | bis zu 8 Wecker mit Wochentagen, eigenem Gesicht, eigener Melodie, Vibration und Schlummern. Klingelt auch im Ruhemodus. |
| **Termine** | bis zu 20 Termine, einmalig oder täglich/wöchentlich/monatlich/jährlich (Geburtstage), Erinnerung vorher, eigenes Gesicht und eigene Melodie |
| **Festtagsgesichter** | neun Gesichter für Weihnachten, Silvester mit Countdown, Ostern, Karneval, Geburtstag …, jeweils nur im eingestellten Zeitraum |
| **Info-Folien** | Wetter und 3-Tage-Vorhersage (Open-Meteo, ohne API-Key), Spritpreise E5/E10, Uhr, nächste Wecker & Termine, Spruch des Tages, WLAN, IP-Adresse, Firmware |
| **Spritpreise** | günstigste geöffnete Tankstelle im Umkreis für Super E5 und E10 (Tankerkönig / MTS-K, kostenloser API-Schlüssel) |
| **Text** | Lauftext (Geschwindigkeit 1–10) oder stehender Text, mit Umlauten, ß, €, ° |
| **Spruch des Tages** | jeden Tag ein anderer Spruch als Lauftext im eingestellten Zeitfenster – für jeden Tag im Jahr ist einer eingebaut, eigene Sprüche und Tages-Grüße möglich |
| **Ruhemodus** | nach Zeitplan oder per 3× Tippen: gedimmt, ohne Ton, mit Schlafgesicht, Uhr oder Display aus |
| **Web-Dashboard** | alles einstellbar im Browser, in Tabs aufgeteilt, fürs Handy optimiert |
| **Update per WLAN** | `.bin`-Datei im Dashboard hochladen oder per Arduino IDE über das Netzwerk |
| **Stabil** | WLAN-Wächter mit automatischer Neuverbindung und Ersatz-WLAN, Watchdog, Selbstheilung des 1,3"-Displays |
| **Updates & Sicherung** | neue Version per Klick im Dashboard, automatische Rückkehr zur alten Version bei Problemen, Einstellungen sichern und einspielen |
| **API** | jede Aktion per HTTP oder USB-Seriell, z. B. für Skripte, Stream Deck oder Home Assistant |

---

## Bilder

> Alle Bilder wurden aus der echten Firmware erzeugt (simulierter Bildspeicher, 1:1 die gleichen Pixel wie auf dem OLED).

### Pac-Man-Uhr
<img src="docs/img/pacman-clock.gif" alt="Pac-Man-Uhr: Pac-Man frisst bei 11:59 → 12:00 die alten Ziffern" width="430">

Pac-Man läuft mit dem Geist auf einem Rundkurs über und unter den Ziffern, ohne sie zu berühren. **Erst 1–3 Sekunden vor
dem Minutenwechsel** geht er in die Ziffern, die sich gleich ändern, und frisst sie. **Genau zur vollen Minute** erscheint
die neue Zahl. Optional gibt es dazu „Waka-Waka“, aber nur zur vollen Stunde.

### Weitere Uhr-Designs

Im Dashboard unter **Anzeige → Uhr** wählbar, mit **▶ Auf dem Display vorführen** zum Ausprobieren. Alle Designs
wechseln die Ziffer genau zur vollen Minute (bei der Baustelle beginnt dann das Aufhängen, das dauert je nach Ziffer bis zu 4 Sekunden); mit *Geräusche zur vollen Stunde* gibt es je Design einen passenden Ton.

| | |
|---|---|
| <img src="docs/img/uhr-bloecke.gif" width="300" alt="Fallende Blöcke"><br>**Fallende Blöcke** – die alten Blöcke fallen herunter, die neuen stapeln sich auf, unten wird eine Reihe abgeräumt | <img src="docs/img/uhr-schlange.gif" width="300" alt="Schlange"><br>**Schlange** – jagt am Rand Äpfel, frisst die alte Ziffer und zeichnet die neue |
| <img src="docs/img/uhr-raumschiff.gif" width="300" alt="Raumschiff"><br>**Raumschiff** – schießt die alte Ziffer ab, die neue wird hereingebeamt; oben fliegt eine Untertasse vorbei | <img src="docs/img/uhr-katze.gif" width="300" alt="Katze"><br>**Katze** – spaziert herum, schubst die alte Ziffer vom Tisch und staunt, wenn die neue herunterhüpft |
| <img src="docs/img/uhr-klappzahlen.gif" width="300" alt="Klappzahlen"><br>**Klappzahlen** – Fallblatt-Uhr mit Datum und Sekundenbalken | <img src="docs/img/uhr-tischtennis.gif" width="300" alt="Tischtennis"><br>**Tischtennis** – zwei Schläger spielen, die Uhrzeit ist der Spielstand; zum Minutenwechsel verpasst einer den Ball |
| <img src="docs/img/uhr-baustelle.gif" width="300" alt="Baustelle"><br>**Baustelle** – Segment-Uhr: Bauarbeiter kommen mit Leitern, hängen vor dem Minutenwechsel alte Segmente ab und danach die neuen auf | |

Dazu **Wechselnd**: jede Stunde ein anderes Design.

<details><summary>Alle Übergänge als Einzelbilder</summary>

<img src="docs/img/uhren.png" alt="Je vier Einzelbilder pro Design rund um den Minutenwechsel" width="760">
</details>

### Wecker & Termine
<img src="docs/img/wecker.gif" alt="Wecker klingelt: Glocke mit Uhrzeit im Wechsel mit dem gewählten Gesicht" width="430">

<img src="docs/img/wecker-termine.png" alt="Weckeranzeige, Gesicht, Termin-Erinnerung und Info-Folie" width="640">

Beim Klingeln wechselt das Display zwischen der Weckeranzeige (Uhrzeit und Name) und dem Gesicht, das du für diesen
Wecker oder Termin ausgesucht hast, dazu läuft die gewählte Melodie.

### Alle 21 Emotionen
<img src="docs/img/emotions.png" alt="Alle 21 Emotionen" width="640">

### Info-Folien, Text und Sensoren
<img src="docs/img/info-slides.png" alt="Info-Folien" width="640">
<img src="docs/img/text-sensors.png" alt="Text, Schütteln, Schaukeln, Schlafmodus" width="640">

### Web-Dashboard
<img src="docs/img/dashboard-start.png" alt="Dashboard – Start" width="760">

<p>
<img src="docs/img/dashboard-mobil.png" alt="Dashboard auf dem Handy" width="230">
<img src="docs/img/setup-portal.png" alt="WLAN-Setup-Portal" width="230">
</p>

---

## Teileliste

| Teil | Hinweis |
|---|---|
| ESP32-C3 SuperMini | mit USB-C, 4 MB Flash |
| OLED 128×64 I²C | 0,96" (SSD1306) **oder** 1,3" (SH1106) |
| TTP223 Touch-Sensor | kleines Modul mit Digitalausgang |
| Passiver Piezo-Buzzer | **passiv**, kein aktiver Summer |
| Vibrationsmotor | Münzmotor, **über Transistor** (z. B. 2N2222 + 1 kΩ + Diode 1N4148) oder fertiges Modul |
| Neigungssensor | SW-520D (Kugel) oder besser SW-18010P (Feder). KY-020/SW-420-Module gehen auch. |
| optional | 100 Ω für den Buzzer, 100 µF + 100 nF am Display (empfohlen beim 1,3") |

Buzzer, Motor und Neigungssensor sind optional. In `config.h` auf `-1` setzen, wenn sie fehlen.

---

## Verdrahtung

<img src="docs/img/verdrahtung.svg" alt="Schaltplan" width="900">

| Bauteil | Pin am Bauteil | ESP32-C3 SuperMini |
|---|---|---|
| OLED (beide Typen) | VCC / GND | 3V3 / GND |
| | SDA | **GPIO 8** |
| | SCL | **GPIO 9** |
| Touch TTP223 | VCC / GND | 3V3 / GND |
| | I/O | **GPIO 7** |
| Passiver Buzzer | + / − | **GPIO 5** / GND |
| Vibrationsmotor | über NPN-Transistor | **GPIO 10** → 1 kΩ → Basis |
| Neigungssensor | Pin 1 / Pin 2 | **GPIO 1** / GND (interner Pull-up, kein Widerstand nötig) |

> [!WARNING]
> - Den **Vibrationsmotor nie direkt** an einen GPIO hängen, sondern über einen Transistor mit Freilaufdiode.
> - Bei manchen 1,3"-Modulen sind **VCC und GND vertauscht** beschriftet. Vor dem Anschließen prüfen!

**Tipps zum Aufbau**
- **SW-520D senkrecht einbauen** (Beinchen nach unten). Er schaltet erst ab etwa 30–45° Neigung. Liegt er flach,
  klappert er ständig oder schaltet nie. Prüfen lässt sich das live unter *Dashboard → Anzeige → Sensor-Test*.
- **1,3"-Display (SH1106):** Es reagiert empfindlich auf Spannungseinbrüche durch Buzzer und Motor. Die Firmware stellt es
  automatisch wieder her. Noch besser ist zusätzlich ein 100-Ω-Widerstand vor dem Buzzer, ein Kondensator am Display, und
  das Display an 5V statt 3V3, wenn das Modul einen eigenen Spannungsregler hat.

Alle Pins und Zeiten lassen sich in [`PCBuddy/config.h`](PCBuddy/config.h) ändern.

---

## Installation

Es gibt zwei Wege: die **fertige Komplett-Firmware** flashen (ohne Arduino IDE, am schnellsten) oder den Sketch
**selbst kompilieren**.

### Variante A: Fertige Firmware flashen (ohne Arduino IDE)

1. Aus dem [**neuesten Release**](../../releases/latest) die Datei **`PCBuddy_full_vX.Y.Z.bin`** herunterladen
2. Das [**ESP Web Tool**](https://espressif.github.io/esptool-js/) in Chrome oder Edge öffnen und den ESP32-C3 per USB-C anschließen
3. **Connect** → Port wählen → **Erase Flash** → bei *Flash Address* **`0x0`** eintragen, Datei wählen → **Program**
4. Fertig: Nach dem Neustart erscheint das WLAN **`PCBuddy-Setup`** (siehe [Ersteinrichtung](#ersteinrichtung))

Die Komplett-Datei enthält Bootloader, das richtige Partitionsschema und das Programm. Danach gehen alle Updates per WLAN.
Per Kommandozeile geht das mit `esptool.py --chip esp32c3 write_flash 0x0 PCBuddy_full_vX.Y.Z.bin`.

### Variante B: Selbst kompilieren mit der Arduino IDE (2.x)

1. **Boardverwalter:** „esp32“ von Espressif, Version **3.x** installieren
2. **Bibliotheksverwalter:** **U8g2** (von oliver) installieren
3. Dieses Repository herunterladen (*Code → Download ZIP*) und **`PCBuddy/PCBuddy.ino`** öffnen
4. Unter **Werkzeuge** einstellen:

   | Einstellung | Wert |
   |---|---|
   | Board | **ESP32C3 Dev Module** |
   | USB CDC On Boot | **Enabled** |
   | Partition Scheme | **Minimal SPIFFS (1.9MB APP with OTA/128KB SPIFFS)** |
   | Flash Size | 4MB |

5. Per USB hochladen. Klappt das nicht: **BOOT** gedrückt halten, kurz **RESET**, BOOT loslassen.

> [!IMPORTANT]
> Nimm als Board **„ESP32C3 Dev Module“**, nicht „Nologo ESP32C3 Super Mini“. Der Nologo-Eintrag bietet das
> Partitionsschema mit Update-Bereich nicht an, und ohne dieses Schema funktionieren Updates per WLAN nicht.

### Schon installiert? → Update per WLAN

Läuft PCBuddy bereits mit dem richtigen Partitionsschema, lade einfach die Datei `PCBuddy_update_vX.Y.Z.bin` aus den
[**neuesten Release**](../../releases/latest) (oder im Ordner [firmware/](firmware/)) im Dashboard hoch (siehe [Firmware-Update per WLAN](#firmware-update-per-wlan)).

---

## Ersteinrichtung

1. Beim ersten Start öffnet PCBuddy das WLAN **`PCBuddy-Setup`**.
2. Mit dem Handy oder PC verbinden. Die Setup-Seite öffnet sich meist von selbst, sonst **http://192.168.4.1** aufrufen.
3. Heim-WLAN wählen, Passwort, Gerätename (z. B. `pcbuddy`) und **Display-Typ** (0,96" oder 1,3") eintragen.
   Optional ein **Passwort fürs Dashboard** (Benutzer `admin`). Leer lassen = kein Passwort. → *Verbinden*.
4. PCBuddy startet neu und zeigt seine IP-Adresse. Das Dashboard ist dann erreichbar unter **http://pcbuddy.local**
   (oder unter der IP).

Später lässt sich das Setup jederzeit wieder öffnen: **5 Sekunden auf den Touch-Sensor halten**.

### Protokoll

<img src="docs/img/protokoll.png" alt="Protokoll im Dashboard" width="760">

Unter **System → Protokoll** stehen die letzten 64 Ereignisse, neueste zuerst: Start mit **Startgrund**
(Einschalten, Neustart/Update, Absturz, Watchdog, Spannungseinbruch), WLAN-Verbindungen und -Abbrüche, Uhrzeit-Sync,
Touch-Gesten und gefilterte Störimpulse, wodurch die Info-Folien geöffnet wurden, Ruhemodus, Wecker, Spruch des Tages,
Updates, gespeicherte Einstellungen und falsche Passwörter. Das Protokoll übersteht Neustarts und Abstürze (nicht aber
„Strom weg“), lässt sich als Textdatei **herunterladen** und **leeren**. Hilfreich, wenn sich PCBuddy „von selbst“ verhält.

### Fehlerprotokoll

<img src="docs/img/fehlerprotokoll.png" alt="Fehlerprotokoll im Dashboard" width="760">

Ebenfalls unter **System**: Alle **Warnungen** (⚠, z. B. WLAN-Abbruch, Display musste wiederbelebt werden,
Touch-Störimpulse, falsches Passwort) und **Fehler** (✖, z. B. Absturz, Watchdog, Spannungseinbruch, Display antwortet
nicht, Update fehlgeschlagen) werden zusätzlich im Flash gespeichert – sie bleiben also **auch ohne Strom** erhalten
(die letzten 30, gleiche Meldungen zusammengefasst). Darüber stehen Zähler für Abstürze, Watchdog, Spannungseinbrüche und
WLAN-Abbrüche. Unter jedem Eintrag steht, **was gerade los war**: Anzeige, WLAN-Signal, freier Speicher und Laufzeit.
Nach einem Absturz kommen Ursache, Programmteil (z. B. „Webseite /api/settings“), letzte Meldung und die Adressen im
Programm dazu; sie lassen sich mit `firmware/symbole.txt.gz` den Funktionen zuordnen. Blockiert ein Programmteil länger
als 2,5 Sekunden, wird das als „Hänger“ gemeldet. Die heruntergeladene Datei enthält zusätzlich den Gerätezustand und das
normale Protokoll, aber keine Passwörter. Auf der Startseite zeigt „Seit Start“, ob es seit dem letzten Start Warnungen oder Fehler gab.

### Dashboard-Passwort

Ist ein Passwort gesetzt, fragt der Browser beim Öffnen des Dashboards nach **Benutzer `admin`** und dem Passwort.
Geschützt sind alle Seiten, alle API-Aufrufe und das Firmware-Update. Ändern oder entfernen lässt es sich unter
**System → Zugang**.

- **Passwort vergessen?** 5 Sekunden auf den Touch halten → Setup-Portal → neues Passwort eintragen (oder *entfernen*).
  Wer am Gerät ist, darf das. Alternativ per USB-Seriell: `passwort NeuesPasswort` bzw. `passwort aus`.
- Skripte und Home Assistant brauchen dann die Anmeldung, z. B. `curl -u admin:PASSWORT "http://pcbuddy.local/api/notify?text=Hallo"`.
- Für Updates aus der Arduino IDE gilt dasselbe Passwort, solange kein eigenes Update-Passwort gesetzt ist.
- Die Anmeldung schützt vor fremdem Zugriff im Heimnetz, ist aber nicht verschlüsselt (das Gerät kann kein HTTPS).

---

## Bedienung am Gerät

| Geste | im Gesicht | auf Info-Folien | auf der Uhr / im Schlaf |
|---|---|---|---|
| **Tippen** | zufällige Reaktion | nächste Folie | Uhr: bleibt · Schlaf: aufwecken |
| **Doppeltipp** | Info-Folien öffnen | zurück zum Gesicht | zurück zum Gesicht |
| **3× tippen** | Ruhemodus an/aus | Ruhemodus an/aus | Ruhemodus an/aus |
| **Lang drücken** (0,65 s) | verliebt + Vibration | bleibt | Uhr: bleibt · Schlaf: aufwecken |
| **5 s halten** | WLAN-Setup-Portal | WLAN-Setup-Portal | WLAN-Setup-Portal |
| **Schütteln** | wütend, mehrfach: Feuer | wütend, dann zurück | wütend, dann zurück |
| **Langsam hin und her** | „Uh“, lange: schwindelig | „Uh“, dann zurück | „Uh“, dann zurück |

Info-Folien und Uhr **bleiben offen, bis du doppelt tippst**.

**Wenn ein Wecker klingelt:** **Tippen** oder **Schütteln** = schlummern, **2× tippen** oder **lang drücken** = aus.
Bei einer **Termin-Erinnerung** reicht einmal Tippen.

### Festtagsgesichter

<img src="docs/img/festtage.png" alt="Weihnachten, Advent, Nikolaus, Silvester, Geburtstag, Valentinstag, Karneval, Ostern, Halloween" width="760">

An besonderen Tagen ersetzt ein eigenes Gesicht das normale Ruhegesicht. Reaktionen auf Tippen und Schütteln bleiben.

| Gesicht | Zeitraum ab Werk |
|---|---|
| Geburtstag | Datum selbst eintragen |
| Silvester & Neujahr | 31.12. bis 1.1., Countdown in der letzten Minute, danach das neue Jahr mit Feuerwerk |
| Valentinstag | 14.2. |
| Nikolaus | 6.12. |
| Karneval | Weiberfastnacht bis Faschingsdienstag (berechnet) |
| Ostern | Karfreitag bis Ostermontag (berechnet) |
| Halloween | 31.10. |
| Weihnachten | 24.12. bis 26.12. |
| Advent | 1.12. bis 23.12., an jedem Adventssonntag brennt eine Kerze mehr |

Unter **Gesicht → Festtagsgesichter** lässt sich jedes Gesicht abschalten, ansehen (▶) und mit einem eigenen Zeitraum
versehen, auch über Neujahr hinweg. Bei Überschneidungen gewinnt das weiter oben stehende. Im Ruhemodus bleibt es dunkel;
für den Jahreswechsel gibt es den Schalter „Jahreswechsel trotz Ruhemodus zeigen“.

### Vorhersage

<img src="docs/img/vorhersage.png" alt="Info-Folie Vorhersage mit drei Tagen" width="760">

Heute, morgen und übermorgen mit Wettersymbol, Höchst-/Tiefsttemperatur und Regenwahrscheinlichkeit. Abschaltbar unter
*Anzeige → Info-Folien*.

### Spritpreise

<img src="docs/img/spritpreise.png" alt="Info-Folie Spritpreise mit E5 und E10" width="760">

Die Info-Folie **Spritpreise** zeigt für **Super E5** und **Super E10** jeweils die günstigste *geöffnete* Tankstelle im
Umkreis – Preis im Tankstellen-Stil, Marke und Entfernung.

1. Kostenlosen API-Schlüssel holen: [creativecommons.tankerkoenig.de](https://creativecommons.tankerkoenig.de) → Reiter
   „API-Key“ → Formular ausfüllen, der Schlüssel kommt per E-Mail.
2. Im Dashboard unter **Ort & Zeit → Spritpreise** eintragen, Umkreis wählen (2–25 km, Standard 5 km), speichern.
3. Gesucht wird um den **Wetter-Standort**. Die Folie lässt sich unter *Anzeige → Info-Folien* abschalten.

Im Dashboard stehen zusätzlich die nächsten Tankstellen mit E5- und E10-Preis.

**Wann abgerufen wird:** nur, solange die Folie auf dem Display steht. Erscheint sie und sind die Preise älter als
5 Minuten, holt PCBuddy sofort neue. Bleibt die Folie dauerhaft stehen, kommen alle 15 Minuten neue Preise, leicht
zufällig versetzt (0–2 min). Nach einem Fehler wird es frühestens nach 2 Minuten erneut versucht. „Jetzt abrufen“
im Dashboard geht jederzeit. Ohne Anzeige der Folie gibt es keinen Abruf.
Daten: [Tankerkönig](https://creativecommons.tankerkoenig.de), Quelle Markttransparenzstelle für Kraftstoffe (MTS-K),
Lizenz CC BY 4.0. Nur für Deutschland, alle Angaben ohne Gewähr.

<img src="docs/img/spritpreise-dashboard.png" alt="Spritpreise im Dashboard" width="760">

### Spruch des Tages

<img src="docs/img/spruch-des-tages.png" alt="Info-Folie Spruch des Tages und Lauftext" width="760">

Im Dashboard unter **Text → Spruch des Tages**. Nur vier Einstellungen:

| Einstellung | Standard |
|---|---|
| An/Aus | aus |
| Zeitfenster (von – bis) | 07:00 – 20:00 |
| Wie oft | jede Stunde (oder einmal am Tag, alle 15/30 min, alle 2 h) |
| Auswahl | passend zum Datum · zufällig, jeden Tag ein anderer · zufällig, bei jeder Anzeige neu |

- **Für jeden Tag im Jahr ist ein Spruch eingebaut** – an den alten Lostagen die passende Bauernregel
  (Lichtmess, Eisheilige, Siebenschläfer, Martini …), an Feiertagen ein Gruß, sonst Sprichwörter und Mutmacher.
  Alle 366 stehen in [docs/SPRUECHE.md](docs/SPRUECHE.md).
- **Zufällig:** Feiertage, Bauernregeln und deine Datumszeilen bleiben an ihrem Tag, alle anderen Sprüche kommen gemischt.
  „Jeden Tag ein anderer“ bleibt den Tag über gleich und wiederholt sich erst, wenn alle einmal dran waren;
  „bei jeder Anzeige neu“ zieht jedes Mal einen anderen (nie zweimal hintereinander denselben). Gilt auch für die eigene Liste.
- **Eigene Sprüche** (optional): ein Spruch pro Zeile, jeden Tag kommt der nächste. Eine Zeile mit Datum vorne gilt nur an
  diesem Tag, z. B. `24.12. Frohe Weihnachten, Familie!` oder `14.03.2027 Oma wird 70!` – das geht auch zusammen mit den
  eingebauten Sprüchen.
- Der Spruch läuft mit „Spruch des Tages:“ davor einmal durch, danach geht es zurück zu Gesicht, Uhr oder Info-Folie.
  Tippen beendet ihn. Auch Schlaf, dauerhafter Text, Endlosschleife und dauerhafte Emotion werden danach fortgesetzt.
- **Feste Zeiten:** Der erste Spruch kommt zu Beginn des Zeitfensters, die weiteren im gewählten Abstand danach
  (z. B. 10:00, 11:00 …). Im Ruhemodus oder während ein Wecker klingelt wartet er und wird im Zeitfenster nachgeholt.
- Das Dashboard zeigt, wann der **nächste Spruch** kommt oder was ihn gerade aufhält.
- Solange er eingeschaltet ist, gibt es eine Info-Folie „Spruch des Tages“ zum Nachlesen; im Dashboard zeigt eine Vorschau
  den heutigen Spruch, dazu **▶ Jetzt zeigen**.

### Wecker & Termine

Angelegt werden sie im Dashboard unter **Wecker & Termine**:

- **Wecker:** Uhrzeit, Name, Wochentage (Schnellwahl Mo–Fr, Wochenende, täglich oder *einmalig*), Gesicht, Melodie,
  Schlummerzeit (aus, 5, 10, 15 min) und Vibration. Ein einmaliger Wecker schaltet sich nach dem Klingeln selbst aus.
- **Termine:** Name, Datum, Uhrzeit, Wiederholung (einmalig, täglich, wöchentlich, monatlich, jährlich), Erinnerung
  (zur Uhrzeit oder 5 min bis 4 h vorher), Gesicht, Melodie und Vibration. Für Geburtstage einfach *jährlich* wählen,
  das Geburtsjahr darf als Datum drinstehen.
- **10 Melodien** zum Probehören (▶): Piep, Doppelpiep, Klassischer Wecker, Gong, Fanfare, Fröhlich, Sanft, Arcade,
  Happy Birthday, Für Elise.
- **Testen:** Jeder Eintrag in der Liste hat einen **▶ Test**-Knopf, der ihn sofort auslöst. Im Editor probiert
  **Testen** die gerade eingestellten Werte aus, auch bevor du speicherst. Auf dem Display steht dabei „TEST“.
  Ein Test ändert nichts, endet mit Tippen, mit „Test beenden“ oder nach 30 s von selbst.

Wecker klingeln **auch im Ruhemodus** und machen das Display dafür hell. Nach dem Ausschalten sagt PCBuddy
„Guten Morgen!“ und zeigt das Wetter. Ohne Reaktion hört er nach der eingestellten Klingeldauer (Standard 10 min) auf.
Termine zeigt er im Ruhemodus nur an, ohne Ton, außer du schaltest *Termine im Ruhemodus mit Ton* ein.
Wecker und Termine brauchen die Uhrzeit aus dem Internet (NTP); sie bleiben bei Updates und Neustarts erhalten.

### Emotionen

`neutral` · `cute` · `laugh` · `love` · `heartbeat` · `anime_love` · `mini_love` · `kissou` · `star` · `surprised` ·
`confused` · `dizzy` · `serious` · `angry` · `fire` · `sad` · `crying` · `sleepy` · `left` · `right` · `uh`

Unter *Gesicht → Automatischer Wechsel* stellst du ein, dass sie von selbst durchlaufen:
- **Modus:** *Durchlauf* (eine nach der anderen) oder *Im Leerlauf* (ab und zu eine, dazwischen neutral)
- **Reihenfolge:** der Reihe nach oder zufällig
- **Intervall:** 2–60 Sekunden
- **Auswahl:** jede Emotion einzeln an- oder abwählbar

### Ruhemodus

Läuft **nach Zeitplan** (z. B. 22:00–07:00, auch über Mitternacht) oder **manuell** per 3× Tippen. Dabei gilt eine eigene
Helligkeit, Ton und Vibration sind aus. Nach 20 s ohne Berührung zeigt er wahlweise das gedimmte Gesicht, ein
schlafendes Gesicht, die Uhr (im gewählten Design) oder schaltet das Display aus.

### Text

Lauftext (einmal oder endlos, Geschwindigkeit 1–10) oder stehender Text, der automatisch umgebrochen und in der
Schriftgröße angepasst wird. Umlaute, ß, €, °, µ, § werden angezeigt. „Typografische Anführungszeichen“, Gedankenstriche,
… und einfache Emojis werden automatisch umgewandelt.

---

## Web-Dashboard

Im Browser unter **http://pcbuddy.local**. Die Oberfläche läuft komplett auf dem Gerät und braucht kein Internet.

| Tab | Inhalt |
|---|---|
| **Start** | Status, Helligkeit (live), Ruhemodus, Schnellzugriff, Schnell-Text |
| **Gesicht** | alle Emotionen, automatischer Wechsel, Gesten simulieren, Aktionen |
| **Text** | Lauftext oder stehender Text, Geschwindigkeit, Benachrichtigung mit Ton, Spruch des Tages |
| **Wecker & Termine** | Wecker und Termine anlegen, bearbeiten, ein-/ausschalten, testen; Melodien probehören; Klingeldauer |
| **Anzeige** | Display-Typ, Helligkeit, Drehen, Info-Folien, Ton, Sensoren, Live-Sensor-Test |
| **Ruhemodus** | Zeitplan, Helligkeit, Anzeige, Ton/Vibration |
| **Ort & Zeit** | Ortssuche fürs Wetter, Zeitzone, Gerätename, Spritpreise (API-Schlüssel, Umkreis) |
| **WLAN** | Verbindung, Signalverlauf über 24 Stunden, Netz wechseln, Ersatz-WLAN, Sendeleistung |
| **System** | Fehlerprotokoll, Protokoll, Zugang (Dashboard-Passwort), Firmware-Update, Sicherung, Neustart, Setup-Portal, Werkseinstellungen, API-Beispiele |

Geänderte Einstellungen erkennt das Dashboard selbst und blendet eine *Speichern*-Leiste ein. Jeder Tab hat eine eigene
Adresse, z. B. `http://pcbuddy.local/#text`.

<img src="docs/img/dashboard-wecker.png" alt="Dashboard – Wecker & Termine" width="760">

<p>
<img src="docs/img/dashboard-wecker-edit.png" alt="Wecker bearbeiten" width="500">
<img src="docs/img/dashboard-termin-mobil.png" alt="Termin bearbeiten auf dem Handy" width="230">
</p>

Klingelt gerade ein Wecker, erscheint oben auf jeder Seite eine Leiste mit *Schlummern* und *Ausschalten*.

<img src="docs/img/dashboard-gesicht.png" alt="Dashboard – Gesicht" width="760">

---

## Sicherung

**System → Sicherung** speichert alle Einstellungen, Wecker, Termine und eigenen Sprüche in einer Datei und spielt sie
wieder ein. Passwörter und der Sprit-Schlüssel sind nur dabei, wenn du „Mit Passwörtern“ einschaltest; sie sind dann in
der Datei lesbar. Beschädigte oder veränderte Dateien werden abgelehnt.

## Firmware-Update per WLAN

**Am einfachsten:** Unter **System → Firmware-Update** zeigt das Dashboard an, wenn es eine neue Version gibt.
„Jetzt installieren“ erledigt den Rest. Gesucht wird im Browser auf GitHub (höchstens alle 12 Stunden und beim Öffnen des
Tabs „System“), PCBuddy selbst fragt nicht an.

**Absicherung:** Eine neue Version gilt erst nach 45 Sekunden Laufzeit als gut. Stürzt sie vorher ab, startet wieder die
alte Version und das Fehlerprotokoll meldet es. Deshalb in der ersten Minute nach einem Update nicht den Strom ziehen.

<img src="docs/img/dashboard-system.png" alt="Dashboard – System mit Firmware-Update" width="760">

1. Die neueste **`PCBuddy_update_vX.Y.Z.bin`** aus den [**neuesten Release**](../../releases/latest) (oder im Ordner [firmware/](firmware/)) herunterladen
2. Dashboard → **System → Firmware-Update per WLAN** → Datei wählen → *Update installieren*
3. Das Display zeigt einen Fortschrittsbalken. PCBuddy startet neu, alle Einstellungen bleiben erhalten.

**Alternativ** erscheint PCBuddy in der Arduino IDE unter *Werkzeuge → Port* als Netzwerk-Port. Dann einfach *Hochladen*.

- PCBuddy prüft jede Datei vorher. Angenommen wird nur echte App-Firmware für den ESP32-C3; Komplett-, Bootloader- und
  Partitionsdateien werden abgelehnt, damit man ihn nicht versehentlich lahmlegt.
- Unter *System* lässt sich ein **Update-Passwort** festlegen. Es gilt für den Web-Upload und die Arduino IDE.
- Eine eigene Update-Datei erstellst du in der Arduino IDE mit *Sketch → Kompilierte Binärdatei exportieren*.
  Gebraucht wird `PCBuddy.ino.bin`, nicht `…merged.bin` oder `…bootloader.bin`.

---

## Steuerung per HTTP-API und USB

Jede Aktion geht auch per HTTP (GET oder POST). Die vollständige Liste steht in [**docs/API.md**](docs/API.md).

```bash
curl "http://pcbuddy.local/api/emotion?name=heartbeat&ms=5000"
curl "http://pcbuddy.local/api/notify?text=Build%20fertig"
curl "http://pcbuddy.local/api/text?mode=static&text=Bin%20gleich%20zur%C3%BCck"
curl "http://pcbuddy.local/api/quiet?state=on"
curl "http://pcbuddy.local/api/alarm/set?time=06:45&days=31&label=Aufstehen&snd=7"
```

```powershell
Invoke-RestMethod "http://pcbuddy.local/api/notify?text=Kaffee%20ist%20fertig"
```

Über **USB-Seriell (115200 Baud)** gehen dieselben Befehle als Text, z. B. `emotion laugh`, `text Hallo`,
`quiet on`, `help`.

---

## Fehlersuche

| Problem | Lösung |
|---|---|
| `U8g2lib.h: No such file or directory` | Bibliothek **U8g2** im Bibliotheksverwalter installieren |
| „Sketch too big“ | Partition Scheme **Minimal SPIFFS (1.9MB APP with OTA…)** wählen |
| Update: „Partition Could Not be Found“ / „Kein Update-Bereich“ | PCBuddy läuft noch mit „Huge APP“. Einmal per USB mit **ESP32C3 Dev Module** + **Minimal SPIFFS** flashen. |
| Board verbindet sich nicht mit dem WLAN | Viele SuperMini-Boards haben eine schwache Antenne. `WIFI_TXPOWER_FIX 1` in `config.h` (Standard) hilft meist. Auch Abstand zum Router prüfen. |
| WLAN geht nach einiger Zeit verloren | Der WLAN-Wächter verbindet automatisch neu. Unter *System* siehst du die Anzahl der Neuverbindungen und den letzten Abbruchgrund. |
| `pcbuddy.local` geht nicht | Die IP-Adresse aus dem Display oder der Info-Folie verwenden (manche Android-Geräte können kein `.local`) |
| 1,3"-Display geht beim Piepen aus | Die Firmware stellt es automatisch wieder her. Dauerhaft besser: 100 Ω vor den Buzzer, Kondensator ans Display, Display an 5V. |
| Neigungssensor reagiert falsch | *Anzeige → Sensor-Test (live)* ansehen. SW-520D senkrecht einbauen, Empfindlichkeit anpassen. |
| Etwas passiert „von selbst“ | *System → Protokoll* ansehen: dort steht, was wann ausgelöst hat (z. B. „2x getippt“, Störimpulse, Neustart mit Grund). |
| Info-Folie geht von selbst an | Ab v1.8.1 werden Touch-Störimpulse gefiltert. Passiert es weiter: im Sensor-Test (*Anzeige*) die Zahl der Störimpulse beobachten, das Touch-Kabel kurz halten und weg vom Motor führen, einen 100-nF-Kondensator an VCC/GND des TTP223 setzen. Notfalls *Info-Folien automatisch schließen* einstellen. |
| Keine serielle Ausgabe | **USB CDC On Boot: Enabled** einstellen |
| Wecker klingelt nicht | Im Dashboard unter *Wecker & Termine* prüfen, ob „nächster: …“ angezeigt wird. Steht oben ein Hinweis zur Uhrzeit, fehlt die Internet-Zeit (NTP). Mit *Testen* Ton und Gesicht prüfen. |

**WLAN-Wächter:** PCBuddy verbindet sich nach Abbrüchen selbst neu. Jeder 4. Versuch setzt den WLAN-Treiber zurück, eine
„tote“ Verbindung erkennt er per DNS-Test. Nach 20 Minuten ganz ohne Verbindung startet er neu.

---

## Projektaufbau

```
BUDDY/
├── PCBuddy/                 ← Arduino-Sketch (diesen Ordner in der IDE öffnen)
│   ├── PCBuddy.ino          Hauptprogramm
│   ├── config.h             Pins, Zeiten, Standardwerte
│   ├── web_ui.h             Setup-Portal + Dashboard (HTML/CSS/JS, läuft offline auf dem Gerät)
│   └── sprueche.h           366 eingebaute Sprüche (erzeugt mit tools/sprueche.py)
├── docs/
│   ├── API.md               alle HTTP- und Seriell-Befehle
│   ├── SPRUECHE.md          alle eingebauten Sprüche nach Datum
│   └── img/                 Bilder, Animationen, Schaltplan
├── firmware/                fertige Firmware: Komplett-Datei (USB) und Update-Datei (WLAN)
├── CHANGELOG.md             Versionsgeschichte
└── LICENSE
```

Der Code ist in Abschnitte gegliedert (Einstellungen, Ton, Display, Gesicht, Wetter, Pac-Man-Uhr, weitere Uhr-Designs, Info-Folien, Text,
Gesten, Sensoren, Wecker & Termine, WLAN, Update, Web-Server, Seriell). Jeder Abschnitt ist auf Deutsch kommentiert.

---

## Änderungen

Siehe [**CHANGELOG.md**](CHANGELOG.md). Aktuelle Version: **v1.17.0**.

## Lizenz

[MIT](LICENSE). Verwenden, ändern und weitergeben ausdrücklich erlaubt.

Wetterdaten von [Open-Meteo](https://open-meteo.com) (kostenlos, ohne API-Key). Display-Ansteuerung mit
[U8g2](https://github.com/olikraus/u8g2).
