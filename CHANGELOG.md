# Changelog

Alle Versionen von PCBuddy. Die neueste steht oben.

## v1.17.0

- **Neues Uhr-Design „Baustelle“:** eine Segment-Uhr, an der kleine Bauarbeiter die Zeit umbauen. Sie kommen mit Leitern,
  hängen vor dem Minutenwechsel die alten Segmente ab und zur vollen Minute die neuen auf, dann ziehen sie wieder ab.
- Nur die Segmente, die sich ändern, werden angefasst. Abgenommene Segmente werden wiederverwendet. Zur vollen Stunde
  arbeiten bis zu vier Trupps gleichzeitig, zwischendurch fegt einer den Platz.
- Auswählbar unter *Anzeige → Uhr*, auch bei „Wechselnd“ dabei. Bisherige Einstellungen bleiben gültig.

## v1.16.1

- **Behoben: Spruch des Tages kam nicht zur eingestellten Zeit.** Er kommt jetzt genau zu Beginn des Zeitfensters und dann
  im gewählten Abstand (z. B. 10:00, 11:00). Vorher zählte der Abstand ab der letzten Anzeige.
- Der Spruch kommt auch, wenn PCBuddy schläft, der Emotions-Wechsel im Durchlauf läuft oder ein dauerhafter Text steht.
  Danach geht es dort weiter, wo er unterbrochen hat. Ein geändertes Zeitfenster gilt noch am selben Tag.
- Das Dashboard zeigt den nächsten Termin oder was ihn aufhält, zum Beispiel ein Zeitfenster im Ruhemodus.
- **Fehlerprotokoll genauer:** Unter jedem Eintrag stehen Anzeige, WLAN-Signal, freier Speicher, Laufzeit und erstes
  Auftreten. Abstürze nennen Ursache, Programmteil und Adressen. Hänger ab 2,5 Sekunden werden gemeldet.
- Fehler bei Wetter- und Spritabruf stehen im Klartext mit Dauer. Fällt der Spruch ein ganzes Zeitfenster lang aus, steht
  der Grund im Fehlerprotokoll.
- Die heruntergeladene Datei enthält auch Gerätezustand und Protokoll. Bisherige Einträge bleiben erhalten.
- Mit „Einschlafen nach“ blieb PCBuddy nach dem Ruhemodus nicht wach, sondern schlief sofort wieder ein. Behoben.

## v1.16.0

- **Neu: Festtagsgesichter** für Geburtstag, Silvester und Neujahr, Valentinstag, Nikolaus, Karneval, Ostern, Halloween,
  Weihnachten und Advent. Sie erscheinen nur in ihrem Zeitraum anstelle des normalen Ruhegesichts.
- Jeder Zeitraum lässt sich ändern oder abschalten, jedes Gesicht im Dashboard ansehen. Ostern, Karneval und die
  Adventskerzen werden jedes Jahr selbst berechnet.
- **Silvester-Countdown** in der letzten Minute, danach das neue Jahr mit Feuerwerk. Auf Wunsch auch im Ruhemodus.
- Beim automatischen Emotions-Wechsel (Durchlauf) kommt das Festtagsgesicht jedes zweite Mal.

## v1.15.0

- **Behoben: Hänger nach abgebrochenem Update.** Brach ein WLAN-Update mittendrin ab, blieb PCBuddy im Update-Modus stehen:
  Touch, Wecker und WLAN-Wächter waren aus, bis der Strom gezogen wurde. Jetzt kehrt er sofort zum Normalbetrieb zurück.
- **Update per Klick:** Das Dashboard zeigt neue Versionen mit den Änderungen an und installiert sie direkt.
- **Absicherung für Updates:** Läuft eine neue Version nicht 45 Sekunden stabil, startet automatisch wieder die alte.
- **Neu: Info-Folie Vorhersage** für heute, morgen und übermorgen mit Regenwahrscheinlichkeit.
- **Sicherung:** Einstellungen, Wecker, Termine und Sprüche als Datei speichern und wieder einspielen.
- **WLAN:** nimmt bei Mesh und Repeatern den stärksten Zugangspunkt, auf Wunsch ein Ersatz-WLAN, einstellbare Sendeleistung,
  Signalverlauf über 24 Stunden. Abbruchgründe stehen im Klartext mit Signalstärke im Protokoll.
- **Wecker geschützt:** Kein Neustart wegen fehlendem WLAN mehr, wenn ein Wecker klingelt, schlummert oder in 10 Minuten
  fällig ist. Bei langem Ausfall werden diese Neustarts seltener, und nachts startet PCBuddy leise und dunkel.
- **Watchdog:** Hängt das Programm länger als 30 Sekunden, startet PCBuddy neu, statt eingefroren stehen zu bleiben.
- **Sicherheit:** Fremde Webseiten können keine Einstellungen mehr lesen, ändern oder löschen. `/api/reset` und
  `/api/portal` gehen nur noch per POST.
- Kleinere Korrekturen: veraltetes Wetter wird gekennzeichnet, Sprit-Schlüssel wird zwischen den Aufgaben sicher übergeben,
  WLAN-Daten werden erst nach vollständiger Prüfung übernommen.

## v1.14.1

- **Spritpreise nur noch bei Anzeige abrufen:** Abgerufen wird nur, solange die Folie „Spritpreise“ auf dem Display
  steht. Beim Erscheinen sofort, wenn die Preise älter als 5 Minuten sind (oder fehlen).
- Bleibt die Folie dauerhaft stehen: alle **15 Minuten** neue Preise, leicht zufällig versetzt (0–2 min).
- Nach einem Fehler frühestens nach 2 Minuten erneut; „Jetzt abrufen“ im Dashboard geht weiterhin jederzeit
  (mindestens 1 Minute Abstand). Ein Ortswechsel löst keinen Abruf mehr im Hintergrund aus.
- Protokoll: jeder Abruf wird mit Anlass vermerkt. `/api/fuel` meldet zusätzlich `busy` und `shown`.

## v1.14.0

- **Neu: Info-Folie Spritpreise** – für Super **E5** und **E10** die günstigste geöffnete Tankstelle im Umkreis mit Preis
  (Tankstellen-Stil 1,64⁹), Marke und Entfernung.
- Daten über die **Tankerkönig-API** (Quelle MTS-K, Lizenz CC BY 4.0); kostenloser API-Schlüssel nötig.
  Gesucht wird um den Wetter-Standort, Umkreis 2–25 km (Standard 5 km).
- Abruf etwa alle 10 Minuten mit zufälligem Versatz, nie öfter als 1× pro Minute, nur mit Schlüssel und eingeschalteter
  Folie. Die Antwort wird beim Empfang ausgewertet (kein großer Speicherbedarf); bei Fehlern bleiben die letzten Preise.
- Dashboard: **Ort & Zeit → Spritpreise** mit Schlüssel, Umkreis, günstigsten Preisen, Liste der nächsten Tankstellen und
  „Jetzt abrufen“; Schalter für die Folie unter *Anzeige → Info-Folien*. Abruffehler stehen im Fehlerprotokoll.
- API: `/api/fuel` (`?refresh=1`), Einstellungen `fuel_key`, `fuel_rad`, `sl_fuel`.

## v1.13.0

- **Neu: Fehlerprotokoll** (System → Fehlerprotokoll): Warnungen und Fehler werden zusätzlich im Flash gespeichert und
  bleiben **auch ohne Strom** erhalten (die letzten 30; gleiche Meldungen werden zusammengefasst, gespeichert wird
  höchstens alle 30 s, vor Neustarts sofort).
- Zähler über alle Neustarts: **Abstürze, Watchdog, Spannungseinbrüche, WLAN-Abbrüche**.
- Nach einem Absturz/Watchdog/Spannungseinbruch: **was zuletzt los war** – Anzeige, Laufzeit, freier Speicher (und
  Minimum) sowie die letzte Meldung davor.
- Protokoll: Einträge sind jetzt **Info, Warnung (⚠) oder Fehler (✖)**, Filter „nur Warnungen & Fehler“; Einträge aus der
  Zeit vor dem Uhrzeit-Abgleich bekommen nachträglich ihre Uhrzeit.
- Warnung bei wenig freiem Speicher. Startseite: „Seit Start“ zeigt Fehler/Warnungen seit dem letzten Start.
- Werkseinstellungen leeren auch das Fehlerprotokoll.
- API: `/api/log?err=1` (JSON mit Zählern, `&txt=1` als Datei, `&clear=1` leeren); Status `warn`, `errors`, `err_saved`.

## v1.12.1

- **Behoben: kurze Bildaussetzer am 1,3"-Display (SH1106) etwa alle 15–30 Sekunden.** Das Display bekam vorsorglich
  regelmäßig seine Grundeinstellungen neu (Takt, Zeilen, Versatz); manche SH1106 starten dabei den Bildaufbau neu.
  Jetzt liest PCBuddy nur noch das **Statusbyte** des Displays (ändert am Bild nichts) und setzt die Einstellungen
  ausschließlich, wenn das Display wirklich ausgefallen ist (z. B. nach einem Spannungseinbruch beim Piepen).
- Beim Start wird einmal geprüft, ob das Display seinen Status melden kann. Wenn nicht, gilt der alte Schutz – aber nur
  nach Tönen/Vibration, nie mehr regelmäßig.
- Protokoll: Einträge „[OLED] Statusabfrage funktioniert/nicht möglich“ beim Start und „Display war aus – wieder an“,
  wenn eingegriffen werden musste. `/api/status` zeigt die Anzahl (`oled_heals`).

## v1.12.0

- **Behoben: Die Uhr (und andere Anzeigen) blitzten am 1,3"-Display kurz auf.** Die vorsorgliche Neu-Initialisierung des
  SH1106 (alle 15 s und nach jedem Ton) schaltete das Display kurz aus und setzte kurz volle Helligkeit. Jetzt werden
  dieselben Register sanft gesetzt – ohne Ausschalten, mit der aktuellen Helligkeit, und das Bild wird sofort neu gesendet.
- Uhr-Designs: Bei **Tischtennis** blinken die neuen Ziffern nicht mehr, bei **Fallende Blöcke** wird die Bodenreihe ruhig
  von links abgeräumt statt zu blinken.
- **Info-Folien:** Im Tab *Anzeige* gibt es jetzt den Schalter für die Folie **Spruch des Tages**.
- **Neu: Protokoll** (System → Protokoll): die letzten 64 Ereignisse mit Uhrzeit – Start mit Startgrund (Einschalten,
  Neustart, Absturz, Watchdog, Spannungseinbruch), WLAN, Uhrzeit, Touch-Gesten und Störimpulse, Info-Folien, Ruhemodus,
  Wecker, Spruch, Updates, Einstellungen, falsche Passwörter. Übersteht Neustarts, herunterladbar als Text, leerbar.
- API: `/api/log` (JSON, `?txt=1` als Textdatei, `?clear=1` leeren), Einstellung `sl_spruch`.

## v1.11.0

- Spruch des Tages: neue Einstellung **Auswahl** – *passend zum Datum* (wie bisher), *zufällig – jeden Tag ein anderer*
  oder *zufällig – bei jeder Anzeige neu*.
- Zufällig je Tag: bleibt den ganzen Tag gleich und wiederholt sich erst, wenn alle Sprüche einmal dran waren.
- Bei jeder Anzeige neu: nie zweimal hintereinander derselbe; Vorschau und Info-Folie zeigen den zuletzt gezeigten.
- Feiertagsgrüße und Bauernregeln (52 Tage) sowie eigene Datumszeilen bleiben auch im Zufallsmodus an ihrem Tag.
- Gilt für die eingebauten Sprüche und die eigene Liste. API: Einstellung `sp_mode` (0/1/2).

## v1.10.0

- **Spruch des Tages**: jeden Tag ein anderer Spruch als Lauftext, nur im eingestellten Zeitfenster.
  Drei Einstellungen: an/aus, Zeitfenster (Standard 07:00–20:00), wie oft (einmal am Tag, alle 15/30/60/120 min).
- **366 eingebaute Sprüche**, einer für jeden Kalendertag (inkl. 29. Februar): Bauernregeln an den Lostagen, Grüße an
  Feiertagen, sonst gemeinfreie Sprichwörter und eigene Sprüche. Liste: `docs/SPRUECHE.md`.
- **Eigene Sprüche** (optional): einer pro Zeile, jeden Tag der nächste. Zeilen mit Datum (`24.12. …`, `14.03.2027 …`)
  gelten nur an diesem Tag, auch zusätzlich zu den eingebauten.
- Nach dem Spruch geht es zurück zur vorherigen Anzeige (Gesicht, Uhr oder Info-Folie); Tippen beendet ihn.
  Nicht im Ruhemodus und nicht, während ein Wecker klingelt.
- Info-Folie „Spruch des Tages“ (solange eingeschaltet), Vorschau und „Jetzt zeigen“ im Dashboard (Tab Text).
- API: `/api/spruch` (`show=1`, `date=TT.MM.`), Einstellungen `sp_on`, `sp_from`, `sp_to`, `sp_every`, `sp_list`;
  Seriell `spruch` / `spruch zeigen`.

## v1.9.0

- **Dashboard-Passwort** (Benutzer `admin`): lässt sich schon bei der Ersteinrichtung im Setup-Portal eintragen –
  leer = kein Passwort (wie bisher). Später unter **System → Zugang** ändern oder entfernen.
- Mit Passwort sind alle Seiten, API-Aufrufe und der Firmware-Upload geschützt (HTTP-Anmeldung, der Browser fragt nach).
- Passwort vergessen: 5 s Touch halten → Setup-Portal → neu setzen oder entfernen; oder seriell `passwort <neu>` / `passwort aus`.
- Arduino-IDE-Update nutzt das Dashboard-Passwort, solange kein eigenes Update-Passwort gesetzt ist.
- API: `/api/webpw` (POST `pw`), `web_pw` in Status und Einstellungen; Skripte melden sich mit `curl -u admin:PASSWORT` an.

## v1.8.1

- **Behoben: Info-Folie (Wetter) ging manchmal von selbst an und blieb stehen.** Ursache: Die Touch-Auswertung hat schon
  kurze Störimpulse des TTP223 als Tippen gezählt – zwei davon kurz hintereinander ergaben einen „Doppeltipp“.
  Störimpulse entstehen vor allem, wenn der Vibrationsmotor oder der Summer läuft.
  - Ein Touch-Signal zählt erst, wenn es 25 ms stabil ist, und erst ab 40 ms Berührung als Tippen.
  - Berührungen, die beginnen, während der eigene Motor oder Summer läuft, werden ignoriert (außer beim Klingeln des Weckers).
  - Interner Pulldown am Touch-Eingang: ein loser Sensor erzeugt keine Geister-Berührungen mehr.
- Neu: **Info-Folien automatisch schließen** (Anzeige → Info-Folien: nie, 1, 5, 15 oder 60 Minuten; Standard „nie“).
- Sensor-Test im Dashboard zeigt die Zahl der **gefilterten Störimpulse**; im seriellen Monitor steht, wodurch die Info geöffnet wurde.

## v1.8.0

- **6 neue Uhr-Designs** neben der Pac-Man-Uhr, alle mit eigener Animation zum Minutenwechsel:
  - **Fallende Blöcke** – alte Blöcke fallen herunter, neue stapeln sich auf, unten wird eine Reihe abgeräumt
  - **Schlange** – jagt Äpfel am Rand, frisst die alte Ziffer und zeichnet die neue Punkt für Punkt
  - **Raumschiff** – schießt die alte Ziffer ab, die neue wird hereingebeamt; Sterne und Untertasse
  - **Katze** – schubst die alte Ziffer vom Tisch, die neue hüpft herunter
  - **Klappzahlen** – Fallblatt-Uhr mit Datum und Sekundenbalken
  - **Tischtennis** – Ping-Pong mit der Uhrzeit als Spielstand, zum Minutenwechsel verpasst ein Schläger den Ball
  - **Wechselnd** – jede Stunde ein anderes Design
- Die neue Ziffer erscheint bei allen Designs genau zur vollen Minute. Das Design gilt für den Uhr-Bildschirm, die Info-Folie und die Nacht-Uhr im Ruhemodus.
- Dashboard: Karte **Anzeige → Uhr** mit Design-Auswahl, Beschreibung und „Auf dem Display vorführen“ (Vorschau ohne Speichern).
- „Waka-Waka“ heißt jetzt **Geräusche zur vollen Stunde** und gilt für alle Designs (Miau, Laser, Klack …).
- API: `/api/clock?style=0…7` (Vorschau, mit `&save=1` speichern), `/api/clock/demo?style=…`, Einstellung `clock_style`; Seriell `clock <0-7> [demo]`.

## v1.7.1

- **Test-Funktion für Wecker und Termine** ausgebaut: In der Liste hat jeder Eintrag einen **▶ Test**-Knopf.
  Im Editor testet **Testen** die gerade eingestellten Werte (Uhrzeit, Name, Gesicht, Melodie …), auch für neue,
  noch nicht gespeicherte Einträge, ohne etwas zu speichern. Während des Tests wird der Knopf zu „Test beenden“.
- Auf dem Display steht beim Test „TEST“ bzw. „Termin (Test)“; der Termin-Test zeigt die echte Erinnerung (z. B. „in 30 min · 15:00“).
- Ein Test endet nach 30 s von selbst und ändert nichts am gespeicherten Eintrag (einmalige Wecker bleiben an, kein Schlummern).
- API: `/api/alarm/test` und `/api/event/test` nehmen dieselben Felder wie `…/set`; ohne `i` wird ein neuer Eintrag getestet.
  `ring_test` in `/api/status`. Seriell: `alarm event <i>` testet einen Termin.

## v1.7.0

- **Wecker** (bis zu 8): Uhrzeit, Wochentage (oder einmalig), Name, eigenes Gesicht, eigene Melodie, Vibration, Schlummern (5/10/15 min).
  Klingelt auch im Ruhemodus mit hellem Display. Am Gerät: tippen oder schütteln = schlummern, 2× tippen oder lang drücken = aus,
  danach „Guten Morgen!“ mit dem Wetter. Hört nach der eingestellten Klingeldauer von selbst auf.
- **Termine** (bis zu 20): Datum, Uhrzeit, Name, Wiederholung (einmalig, täglich, wöchentlich, monatlich, jährlich, z. B. Geburtstage),
  Erinnerung 5 min bis 4 h vorher, eigenes Gesicht, eigene Melodie, Vibration. Im Ruhemodus wahlweise nur Anzeige.
- **10 Melodien** zum Probehören: Piep, Doppelpiep, klassischer Wecker, Gong, Fanfare, Fröhlich, Sanft, Arcade, Happy Birthday, Für Elise.
- Neuer Dashboard-Tab **„Wecker & Termine“** mit Listen, Editoren, Ein/Aus-Schaltern und Test-Knopf; Klingel-Leiste mit
  Schlummern/Aus auf jeder Seite; „Nächster Wecker“ im Status.
- Neue Info-Folie **„Wecker & Termine“** mit den nächsten drei Einträgen.
- API: `/api/alarms`, `/api/alarm/set|del|test|stop|snooze`, `/api/event/set|del|test`, `/api/sound`; Seriell: `alarm`, `sound`.

## v1.6.4

- WLAN-Wächter: verbindet sich nach Router-Neustart oder Abbruch selbst wieder (Neuverbindung, Treiber-Reset, DNS-Prüfung, Neustart nach 20 min); WLAN-Energiesparen aus; Zähler/Grund im Dashboard.

## v1.6.3

- Beschriftung des Partitionsschemas korrigiert: In aktuellen Arduino-ESP32-Versionen heißt es „Minimal SPIFFS (1.9MB APP with OTA/128KB SPIFFS)“ (ältere Versionen schrieben fälschlich 190KB, gleiche Aufteilung).

## v1.6.2

- Update-Prüfung erkennt „Huge APP“ jetzt richtig (vorher fälschlich „Update möglich“ → „Partition Could Not be Found“), klare Hinweise im Dashboard; README: Board muss „ESP32C3 Dev Module“ sein.

## v1.6.1

- 1,3"-SH1106: Display geht beim Piepen/Vibrieren nicht mehr dauerhaft aus (automatische Neu-Initialisierung nach Ton/Vibration, alle 15 s und bei I2C-Ausfall); Dimmen am SH1106 ohne Register-Eingriffe (Kontrast + Pixel-Dimmung). 0,96"-SSD1306 unverändert.

## v1.6

- Firmware-Update per WLAN (Dashboard-Upload mit Prüfung + Arduino-IDE-OTA), optionales Update-Passwort. Partitionsschema jetzt „Minimal SPIFFS (1.9MB APP with OTA/128KB SPIFFS)“ (einmal per USB flashen).

## v1.5.3

- Ruhemodus und Dimmen wieder exakt wie in v1.4.3 (hat sich in der Praxis besser bewährt); die Änderungen aus v1.5.1/v1.5.2 am Ruhemodus sind zurückgenommen. Emotions-Wechsel aus v1.5 bleibt.

## v1.5.2

- Ruhemodus beim 1,3"-SH1106: Dimmen jetzt per Software (Pixelmuster) statt über Controller-Register. Der Ruhemodus wirkt nach dem 3× Tippen sofort und nicht erst nach 20 s.

## v1.5.1

- Fix: Display blieb nach dem Ruhemodus dunkel (SH1106-Register wurden falsch zurückgesetzt). Jetzt wird beim Verlassen der Tiefdimmung die Original-Initialisierung des Controllers neu gesendet. Im Ruhemodus wird das Display beim Antippen 20 s lang gut sichtbar (40 %), und die Tiefdimmung ist weniger extrem.

## v1.5

- Automatischer Emotions-Wechsel (Durchlauf oder im Leerlauf), Emotionen einzeln auswählbar

## v1.4.3

- Waka-Waka nur noch zur vollen Stunde

## v1.4.2

- Neigungssensor per Interrupt (kein Wechsel geht mehr verloren, während das Display ein Bild sendet), eigene Vibration löst kein Schütteln mehr aus, Live-Sensor-Test im Dashboard (`/api/sensor`)

## v1.4.1

- Langsames Hin- und Herneigen gibt ein „Uh“-Gesicht (lange schaukeln = schwindelig), neue Emotion „uh“

## v1.4

- Touch-Sensor auf GPIO 7, Neigungssensor auf GPIO 1: Schütteln macht wütend (mehrfach = Feuer), Empfindlichkeit einstellbar

## v1.3.1

- Pac-Man berührt die Uhrzeit-Pellets beim Herumlaufen nicht mehr, frisst nur die umschlagende Ziffer

## v1.3

- Pac-Man läuft frei über den ganzen Bildschirm und frisst nur kurz vor dem Wechsel; Info-Folien und Uhr bleiben bis Doppeltipp

## v1.2.1

- Pac-Man frisst die Ziffer kurz vor dem Wechsel, die neue erscheint pünktlich zur vollen Minute

## v1.2

- Pac-Man-Uhr mit Fress-Animation, Sekunden-Bahn und optionalem Waka-Waka-Ton
- 6 neue Emotionen: pochendes Herz, lachen, begeistert, überrascht, verwirrt, schwindelig
- Lauftext-Geschwindigkeit einstellbar (1–10)
- Web-Dashboard in Kategorien (Tabs) mit Speichern-Leiste
- PC-Monitor und Dino-Spiel entfernt

## v1.1

- Dimmen mit Tiefdimmung, Ruhemodus nach Zeitplan, stehender Text, Sonderzeichen, Fix für Doppeltipp/Info-Folien/Lauftext (Zeitüberlauf)

## v1.0

- Erste Version: animierte Augen, Touch-Gesten, Info-Folien, Wetter, Lauftext, WLAN-Setup-Portal, Web-Dashboard, HTTP-API
