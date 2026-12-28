# BMW F20 / NBT Evo – Gesamtbericht

**RHMI, Autorisierung, Transport, State24, PiDrive, Screen Mirror, CDS, Audio und Research-Infrastruktur**

**Stand:** 28.12.2026  
**Rolle:** Developer-Gesamtbericht neben den HU-Facts. Konsolidierter Forschungsstand für Architektur, Feldarbeit und Reproduktion des iDrive-Menüs.  
**Ersetzt nicht:** einzelne Source-of-Truth-Dokumente, Feldberichte, Audits, Claims, Rohlogs und Reproduktionsartefakte.

Verwandt in diesem Repo: [HU-Technical-Facts.md](HU-Technical-Facts.md) · [HU-BESCHREIBUNG.md](HU-BESCHREIBUNG.md) · [CONNECTED-AAIDRIVE-STACK.md](CONNECTED-AAIDRIVE-STACK.md) · [iDriveBt.md](iDriveBt.md)

Feld- und Implementierungsquellen liegen im privaten Repo [iDriveLab](https://github.com/MPunktBPunkt/iDriveLab): [RHMI](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/DEVELOPER-RHMI.md) · [Autorisierung](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/DEVELOPER-RHMI-AAIDRIVE-AUTHORIZATION.md) · [Grafik](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/DEVELOPER-RHMI-GRAPHICS.md) · [Menü](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/DEVELOPER-MENU-RHMI.md) · [Evidenz](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/RHMI-EVIDENCE.md) · [Feldbericht State24 28.12.](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/lab-results/lab-results-20261228-f20-basic-state24-menu-lab-field.md) · [Capability Map](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/capability-map.yaml)

---

## 1. Zweck und Einordnung

Dieser Bericht konsolidiert den aktuellen Forschungsstand des BMW-F20-/NBT-Evo-Projekts.

Er ist bewusst als Executive-/Strategiebericht mit technischem Detailgrad aufgebaut. Er ersetzt nicht die einzelnen Source-of-Truth-Dokumente, Feldberichte, Audits, Claims, Rohlogs und Reproduktionsartefakte.

Für jede Aussage gilt weiterhin:

- **FACT** – aus Source Code, Protokoll, Log oder Dokument direkt belegt.
- **MEASURED** – im realen F20 gemessen.
- **INFERENCE** – aus mehreren Fakten abgeleitet.
- **UNKNOWN** – noch nicht ausreichend untersucht.
- **REJECTED** – eine konkret formulierte Hypothese wurde unter definierten Bedingungen widerlegt.

Besonders wichtig: Ein negatives Ergebnis gilt immer nur für die tatsächlich getestete Kombination aus Profil, Ressource, Model-ID, State, IMAGEID, Transportweg und Versuchsbedingungen. Es darf nicht ohne weiteres auf das gesamte RHMI-System verallgemeinert werden.

---

## 2. Die wichtigste Architekturkorrektur: zwei getrennte Apps

### 2.1 iDriveBasic

Package:

`lab.idrive.basic`

Distribution:

`iDriveBasic-debug.apk`

Rolle:

Operative Fahrzeug-/Labor-App auf dem Android-Telefon.

Die App stellt die eigentliche Bedienoberfläche für den Feldbetrieb bereit:

- Fahrt
- Menü
- Profilwahl
- Vollbild
- Debug-/Laborfunktionen
- zukünftige Fahrzeugfunktionen
- PiDrive

iDriveBasic ist damit die operative Basis für die spätere Fahrzeuganwendung.

PiDrive ist in iDriveBasic integriert.

### 2.2 iDriveLab / Console

Package:

`lab.idrive.console`

Distribution:

`iDriveLab-debug.apk`

Rolle:

Forschungs- und Analyseinstrument.

Die Console enthält die Forschungsoberflächen:

- LAB
- RHMI
- DATA
- SESSIONS
- HOST

Sie ist für Analyse, Experimente, Protokollierung und Forschungssteuerung gedacht.

PiDrive gehört nicht zu iDriveLab/Console.

Die Console ist daher nicht die operative Fahrzeug-App.

### 2.3 Diese Trennung ist für alle Reproduktionen verbindlich

| Eigenschaft | iDriveBasic | iDriveLab / Console |
|-------------|-------------|---------------------|
| Package | `lab.idrive.basic` | `lab.idrive.console` |
| APK | `iDriveBasic-debug.apk` | `iDriveLab-debug.apk` |
| Rolle | Feld-/Fahrzeug-App | Forschungsinstrument |
| PiDrive | ja | nein |
| Menü/Profil | ja | Forschungs-UI |
| RHMI-Forschung | über Basic-Debugkanal | direkte Forschungsoberfläche |
| F20 akzeptierter Pfad | ja | historisch abgelehnt |
| zukünftiges Endprodukt | Basis | nein |

Die frühere Aussage, iDriveBasic sei lediglich eine Variante der Console mit Tabs wie „Debug/RHMI/Research“, war falsch.

Diese beiden Apps dürfen in zukünftigen Berichten, Feldtests und Reproduktionsanweisungen nicht mehr vermischt werden.

---

## 3. Langfristige Zielarchitektur

Das Projekt entwickelt sich auf eine klare Trennung von Forschungsinstrument, operativer Fahrzeug-App und späteren unabhängigen Funktionen zu.

```text
                    Forschungs-/Entwicklungshost
                             Cursor
                               │
             ┌─────────────────┴─────────────────┐
             │                                   │
      Research Engine                      Capability Map
             │
             ▼
      iDriveLab / Console
      Forschungsinstrument
             │
             │ Forschungs-/Debugkanal
             ▼
       iDriveBasic
       operative App
             │
             ▼
        BMW F20 HU
```

Parallel sollen künftig eigenständige Funktionsmodule bzw. Apps entstehen:

- PiDrive
- Navigation
- Kamera
- Fahrzeugdaten
- Dashboard
- Medien
- Vollbild-/Screen-Mirror-Anwendungen

Damit ist iDriveBasic nicht das Endprodukt, sondern die derzeit praktischste operative Basis.

---

## 4. F20-/NBT-Evo-Basis

Untersucht wird ein BMW 118d F20 LCI mit NBT-Evo-/ID5-nahem RHMI-Verhalten.

Gemessene Capability-Daten:

- Display: `800 × 480`
- `vehicle.type = F20`
- `hmi.type = BMW ID6L`
- `rhmi_getCapabilities`: 176 Keys
- Capability-Payload: ca. 5306 Bytes

`hmi.type=BMW ID6L` ist dabei als interner Capability-/Protokollwert zu behandeln und nicht automatisch als Marketingbezeichnung des Head Units.

---

## 5. Zwei Transportzugänge

Ein wichtiger Punkt der bisherigen Dokumentation ist die klare Trennung der beiden Zugangswege.

### 5.1 Produktionsnaher myBMW-/Connected-Tunnel

**FACT / MEASURED:**

Es existiert ein produktionsnaher Transportpfad über den Connected-/myBMW-Kontext.

Dabei können lokale TCP-Endpunkte wie beispielsweise:

- 4004
- 4005
- 4006
- 4007
- 4008

beteiligt sein.

AAIdrive bzw. die zugrunde liegende CarApp-/Connection-Infrastruktur erkennt bzw. verwendet diesen Tunnel.

Dieser Weg ist für die Reproduktion produktionsnaher Abläufe besonders wichtig.

### 5.2 Direkter Labor-RFCOMM-Zugang

Daneben existiert ein direkter Laborzugang:

- Bluetooth RFCOMM
- SPP
- SCN 6
- Fallback SCN 10

Transportbasis:

- BCL HANDSHAKE v5
- `instanceId=14`
- `bufferSize=16384`
- Etch in BCL DATA
- Watchdog `5001`
- ca. 2,5 s
- MTU 667/666

Bei parallelen Verbindungen kann myBMW den SPP-Zugang blockieren; für bestimmte Laborversuche muss deshalb die konkurrierende Verbindung beendet werden.

### 5.3 Bedeutung

Die beiden Wege sind keine zwei unterschiedlichen RHMI-Protokolle.

Sie sind zwei Zugangs-/Transportwege zur gleichen Fahrzeugkommunikation.

In zukünftigen Feldberichten muss deshalb explizit angegeben werden:

```text
ACCESS_PATH = MYBMW_TUNNEL
```

oder

```text
ACCESS_PATH = DIRECT_RFCOMM
```

---

## 6. RHMI-Autorisierung – die zentrale Erkenntnis

Die RHMI-Forschung hat gezeigt, dass mehrere Ebenen voneinander getrennt werden müssen.

Eine vereinfachte Kette lautet:

```text
Android applicationId
        ↓
SecurityModule / SecurityContext
        ↓
APP PKCS#7 / SAS
        ↓
Car-Application / Etch-Slot
        ↓
rhmi_create metadata ID
        ↓
rhmi_checkResource
        ↓
HU verifyResource
        ↓
rhmi_setResource
        ↓
rhmi_initialize
```

Diese Ebenen dürfen nicht zusammengeworfen werden.

---

## 7. `checkResource` ist keine Berechtigung

Ein besonders wichtiger Befund:

`rhmi_checkResource(true)`

bedeutet sinngemäß, dass die Ressource bereits gecacht ist.

`rhmi_checkResource(false)`

bedeutet lediglich:

Cache Miss.

Es bedeutet nicht:

Resource rejected / unauthorized.

Die eigentliche Berechtigungsprüfung liegt in der nachgelagerten Resource-Verifikation.

---

## 8. SHA-256-Digests und autorisierte RHMI-Ressourcen

Die Untersuchung von AAIdrive/IDriveConnectKit zeigt, dass RHMI-Ressourcen über autorisierte Digest-Sätze abgesichert werden.

Relevant sind unter anderem:

- `SAS.Digests.RHMIDescriptions`
- `ImageDatabases`
- `TextDatabases`

Daraus folgt:

> Eine RHMI-Ressource kann technisch korrekt aufgebaut sein und trotzdem vom realen HU abgelehnt werden, wenn ihr Digest nicht zu einer autorisierten Zertifikats-/SAS-Kette gehört.

Das erklärt die historischen Unterschiede zwischen eigenem Lab-RHMI und akzeptierten OEM-/Spotify-Ressourcen.

---

## 9. AAIdrive-/IDriveConnectKit-Referenz

Für die Source-Analyse wurden insbesondere betrachtet:

- AAIdrive Commit `18a19de`
- IDriveConnectKit Commit `95492b0`
- `CarAppAssetResources.kt`
- `MusicApp.kt`
- `carapplications/`

Relevante Asset-Slots umfassen beispielsweise:

- `multimedia`
- `smartthings`
- `spotify`
- `basecoreOnlineServices`
- `bmwone`
- `calendar`
- `news`
- `cdsbaseapp`

Wichtig ist:

Verschiedene logische Funktionen können unterschiedliche SAS-/Car-Application-Kontexte verwenden.

Ein erfolgreiches `am_registerApp` beweist daher nicht automatisch, dass eine beliebige RHMI-Musikressource über dieselbe Security-Session akzeptiert wird.

---

## 10. Der entscheidende Vergleich: Console vs. Basic

### 10.1 Historischer iDriveLab-/Console-Pfad

Verwendet wurde:

```text
lab.idrive.console
lab.idrive.console.rhmi
eigene RHMI-Beschreibung
Lab-SAS / eigene Ressourcen
```

Ergebnis:

```text
setResource failed
```

Die eigene RHMI-Beschreibung wurde vom F20 nicht akzeptiert.

Das ist ein realer negativer F20-Befund.

### 10.2 Akzeptierter iDriveBasic-Pfad

Der reproduzierbare erfolgreiche Pfad ist:

```text
lab.idrive.basic
lab.idrive.basic.rhmi
Spotify SAS / sas-app-spotify.p7b
autorisierte ID5-RHMI-Ressourcen
```

Ergebnis:

- `rhmi_setResource` erfolgreich
- `rhmi_initialize` erfolgreich
- READY
- sichtbarer Menüeintrag
- sichtbare Ansicht
- bedienbare Controls

Das ist die derzeit wichtigste praktische F20-Basis.

---

## 11. Spotify-ID5-Ressourcen

Gemessene ID5-Ressourcen:

- DESCRIPTION: ca. 92.085 Bytes
- TEXTDB: 393 Bytes
- IMAGEDB: 162.483 Bytes
- DESCRIPTION SHA-256 beginnt mit `8e1d0b21…`

Spotify:

- Asset-Slot: `spotify`
- APP leaf serial: `0x5865`
- Digest-Satz passt zu den beobachteten ID5-Ressourcen.

SmartThings:

- APP leaf serial: `0x36A7`
- passt nicht zu den verwendeten ID5-Ressourcen.

Die kleine selbst erzeugte `basic-minimal`-Ressource:

- ca. 933 Bytes
- SHA `7a68e6b5…`

wurde gegen den SmartThings-Kontext nicht akzeptiert.

---

## 12. Konsequenz für eigene RHMI-Anwendungen

Das System zeigt derzeit folgende Matrix:

| Ressource | Security-/SAS-Kontext | Ergebnis |
|-----------|-----------------------|----------|
| AAIdrive/OEM unverändert | passender autorisierter Kontext | Referenz |
| Spotify ID5 Ressourcen | Spotify SAS | akzeptiert |
| eigene Lab-RHMI-Ressource | Lab-SAS | abgelehnt |
| beliebig modifizierte autorisierte XML/ZIP | alter Digest | erwartbar nicht autorisiert |

Damit ist die derzeit wahrscheinlichste Route für eine dauerhaft eigene produktive RHMI-Anwendung:

eine vom Fahrzeug akzeptierte/autorisierten Ressourcenbasis bzw. entsprechende OEM-Autorisierung.

Das Projekt darf nicht davon ausgehen, dass lediglich ein anderes `applicationId` oder ein anderes `rhmi_create` genügt.

---

## 13. Sicherheitsmaterial

PKCS#7-Dateien, private Schlüssel und OEM-Sicherheitsmaterial gehören nicht in Git.

Die Repository-Regel bleibt:

- keine privaten Schlüssel
- keine geheimen Zertifikatsmaterialien
- keine produktiven OEM-Signaturen

Die vorhandenen P7B-/SAS-Artefakte sind als Forschungs-/Laufzeitmaterial zu behandeln.

---

## 14. E21/E22 – RHMI-Funktionsnachweis

Die E21/E22-Forschung hat die entscheidende Brücke von „Ressource wird akzeptiert“ zu „sichtbare RHMI-Anwendung funktioniert“ hergestellt.

### E16b / Run #27

Gemessen:

```text
MISS ×3
→ setResource OK ×3
→ initialize OK
```

### Run #33

- Basic 0.2.11
- Music-AM-Identität
- READY
- Ansicht schloss wieder

Damit war der Ressourcen-/Initialize-Pfad grundsätzlich erfolgreich, aber die sichtbare Lebensdauer der View noch nicht stabil.

### Run #34

Profil:

`id5-spotify-basic-rhmi`

Basic-Identität.

Kein Debug-RPC:

```text
launch=NORMAL
```

Ergebnis:

- READY
- View geöffnet
- `ICON_VISIBLE`
- `ENTRY_VISIBLE`
- `VIEW_OPENED=true`
- `CONTROLS_WORK=true`
- `actionId=-1`
- kein nachgewiesenes Produkt-ACK

Das ist einer der wichtigsten F20-Feldnachweise.

---

## 15. E22 Action Research

Die Action-Forschung zeigte:

`actionId=-1`

Für den F20-Handler ist die explizite Angabe von:

`actionId=-1`

erforderlich.

Das Weglassen führt zu:

`HU_EXCEPTION`

### Run #38

Toolbar-Aktionen wurden beobachtet.

Unter anderem:

- Select: 238–243
- Press: 198–213

Controls reagierten.

Ein normatives Produkt-ACK wurde jedoch nicht nachgewiesen.

### Run #42

Debug-ACKs für:

- 238
- 198

wurden beobachtet.

Wichtig:

Diese Debug-ACKs sind kein Nachweis eines normativen HU-Produkt-ACKs.

### Run #41

Profil:

`id5-basic-lab`

mit:

```text
launch=NORMAL
```

führte zu:

```text
reference_unavailable
```

Daraus darf nicht geschlossen werden, dass Basic RHMI grundsätzlich nicht funktioniert.

Der Befund betrifft genau diese Start-/Profilkombination.

---

## 16. Normatives ACK

Noch **UNKNOWN**:

```text
rhmi_ackActionEvent
confirmId=1
```

Der Nachweis muss über einen Vergleich zwischen:

1. gesendetem Action Event
2. HU-Reaktion
3. möglichem normativem ACK
4. sichtbarer Produktreaktion

geführt werden.

Ein Debug-Wire-ACK reicht dafür nicht.

---

## 17. State24 – aktueller F20-Feldstand vom 28.12.2026

Autoritativer aktueller Feldbericht:

[`docs/lab-results/lab-results-20261228-f20-basic-state24-menu-lab-field.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/lab-results/lab-results-20261228-f20-basic-state24-menu-lab-field.md)

Commit:

`0b7506d`

Profil:

`id5-spotify-basic-rhmi`

Nachmittags-Feld-APK:

```text
0.3.12
versionCode 88
```

Aktuelle Distribution:

```text
0.3.13
versionCode 89
```

Wichtig:

Der State24-Feldlauf vom Nachmittag war kein PiDrive-Feldtest.

Er war ein E22-/`id5-spotify-basic-rhmi`-Test.

---

## 18. State24 Toolbar

State24 hat sich als besonders interessante RHMI-Fläche erwiesen.

Gemessen:

| Model | Funktion |
|------:|----------|
| 465 | Toolbar |
| 467 | Toolbar |
| 469 | Toolbar |
| 471 | Toolbar |
| 473 | Toolbar |
| 475 | Toolbar |

Alle sechs Modelle akzeptierten Runtime-IMAGEID und zeigten sichtbare Änderungen.

Beispiel:

```text
465 → 1000
467 → 153
469 → 160
471 → 161
473 → 152
475 → 1007
```

Auch die vollständige Ersetzung aller sechs Symbole war sichtbar.

---

## 19. IMAGEID-1000-Befund

Besonders wichtig:

```text
State24
Model 465
IMAGEID 1000
```

war sichtbar.

Das ist ein **MEASURED**-Befund.

Er beweist nicht:

```text
Model 616
IMAGEID 1000
```

und auch nicht:

IMAGEID 1000 funktioniert überall.

---

## 20. Tooltips und Text

Die Modelle:

```text
464
466
468
470
472
474
```

akzeptierten `rhmi_set_data`.

Textänderungen wurden sichtbar.

Damit ist dynamische Textausgabe im State24-Kontext praktisch nachgewiesen.

---

## 21. Titel / Artist / Shell-Metadaten

Gemessen:

- Model 447 → Titel
- Model 445 → Artist
- 446 → Album/Status-Kontext
- 456 → Cover
- 455 → weitere Bild-/Coverfunktion

`rhmi_shell_apply` auf 447/445 erzeugte sichtbar geänderte Überschriften.

Das ist allerdings von der neuen dynamischen Listenselektion zu unterscheiden.

---

## 22. State24-Listen

Im Feldversuch konnten Listenmodelle mit Daten befüllt werden.

Nachgewiesen bzw. verwendet:

- 515
- 554
- 530
- 570

Ein verwendetes Zeilenformat war:

```text
Punkt N – Beschreibung
```

Weitere Modelle:

- 513
- 514

wurden bisher nur wire-seitig beobachtet.

---

## 23. Wichtiger Unterschied: Host-Manipulation vs. App-Logik

Im Feldversuch konnte der Host über:

```text
rhmi_shell_apply
```

einen Titel sichtbar setzen.

Das beweist:

HU akzeptiert diese Shell-Änderung.

Es beweist aber noch nicht:

```text
List selection → App callback → metadata update → HU
```

vollständig.

Genau deshalb ist die Fähigkeit:

```text
selection_to_metadata
```

weiterhin **UNKNOWN**.

Die neue 0.3.13 enthält dafür die entsprechende Handler-Logik, muss aber im Fahrzeug reproduziert werden.

---

## 24. State23 und Model 616

Ein autonomer P0-Versuch untersuchte:

```text
State23
Model616
IMAGEID154
```

Der Wire-Transfer wurde akzeptiert.

Ein neues sichtbares Icon erschien jedoch nicht.

Der Versuch wird deshalb als:

**REJECTED – scoped**

klassifiziert.

Er bedeutet ausschließlich:

> `Model616 + State23 + IMAGEID154` zeigte unter den getesteten Bedingungen keine sichtbare Änderung.

Er bedeutet nicht:

> Model 616 funktioniert niemals.

State23 besitzt eine andere Toolbar-Achse und weitere Modelle, deren Verhalten noch **UNKNOWN** ist:

- 615
- 622
- 624
- 625
- 626

---

## 25. State23-FM-Detour

Während des State23-Versuchs kam es zeitweise zu einem Wechsel in eine FM-Radioansicht.

Die genaue Ursache ist:

**UNKNOWN**.

Der Effekt muss nicht zwangsläufig bedeuten, dass das gesetzte IMAGEID selbst die Ursache war.

Mögliche Einflussfaktoren sind:

- State-Wechsel
- HU-Kontext
- Action
- Session-Recovery
- Toolbar-/Media-State
- parallele HU-Logik

Daher wird der FM-Detour derzeit als Beobachtung dokumentiert, nicht als kausale Erklärung.

---

## 26. E22-Recovery am 28.12.

Nach dem kurzzeitigen HU-Ausfall wurde E22 neu aufgebaut.

Danach:

- READY
- Handle 21
- neue Debug-Session

Listen wurden erneut übertragen.

Das ist wichtig für die Interpretation von Session-State:

Ein HU-/Transport-Reconnect darf nicht automatisch als Fortsetzung derselben Session behandelt werden.

---

## 27. PiDrive

PiDrive ist Bestandteil von:

iDriveBasic

und ausdrücklich nicht Bestandteil von iDriveLab/Console.

Profil:

```text
id5-pidrive-basic-rhmi
```

Commit:

`be75373`

Der Code wurde gepusht.

PiDrive ist zum Berichtstand noch nicht am realen F20 feldgetestet.

---

## 28. PiDrive State24-Konzept

Geplante State24 Toolbar:

| Model | Funktion |
|------:|----------|
| 465 | Sources |
| 467 | Media |
| 469 | Actions |
| 471 | Now Playing |
| 473 | Diagnosis |
| 475 | PiDrive |

Tooltips:

- 464
- 466
- 468
- 470
- 472
- 474

---

## 29. PiDrive Screens

Vorgesehen sind:

**Sources**

- Titel 511
- Liste 515
- Actions 198 / 238 / 336

Quellen:

- FM
- DAB
- WEBRADIO
- MP3
- AIRBAND
- SCANNER

**Media**

- Titel 550
- Liste 554
- Actions 201 / 239 / 298

**Actions**

- Titel 569
- Liste 570
- Actions 207 / 241

**Now Playing**

- Titel 524
- Liste 530
- Actions 204 / 240

**Diagnosis**

- Titel 511
- Liste 517
- Actions 210 / 242

**PiDrive**

- Titel 550
- Liste 519
- Actions 213 / 243

Metadaten:

- 447 Titel
- 445 Artist
- 446 Album/Status
- 456/455 Cover

---

## 30. PiDrive-Logik

Die geplante App-Logik besitzt:

```text
selectedSource
selectedMedium
lastActionId
screen
```

Auswahlaktionen sollen anschließend Shell und Metadaten aktualisieren.

Beispiel:

```text
List selection
    ↓
selectedSource / selectedMedium
    ↓
screen change
    ↓
447 / 445 / 446
    ↓
455 / 456
```

Das ist derzeit **CODE/PLAN**, noch kein F20-Feldnachweis.

---

## 31. PiDrive Capability Status

Derzeit **UNKNOWN**:

- `pidrive.state24.ui`
- `pidrive.list.dynamic_content`
- `pidrive.list.image_data`
- `pidrive.list.selection`
- `pidrive.source_switching`
- `pidrive.now_playing.metadata`
- `pidrive.action_dispatch`
- PiDrive F20 insgesamt

Der erste Feldtest muss deshalb bewusst minimal sein:

1. State24
2. Toolbar
3. Liste
4. eine Auswahl
5. Titel 447
6. danach weitere Funktionen

---

## 32. Screen-Mirror / Vollbild

Screen Mirroring ist ein eigenständiger Forschungszweig.

Es handelt sich nicht um eine normale Cover- oder Toolbar-Grafik.

Der relevante Mechanismus ist:

```text
VirtualDisplay
    ↓
ImageReader
    ↓
Bitmap
    ↓
JPEG
    ↓
RaImageModel
    ↓
IMAGEDATA
    ↓
rhmi_setData
```

---

## 33. State19 / Model531

Für den AAIdrive-Mirror-Pfad ist besonders relevant:

```text
State19
Model531
```

Dies entspricht der `FullImageView`-/VirtualDisplay-Schiene.

Das ist ausdrücklich von:

```text
Basic Model456
```

zu unterscheiden.

Model 456 ist der Cover-/Media-Image-Pfad.

Es ist nicht der Screen-Mirror-Kanal.

---

## 34. FullScreenImageRequest

Die Mirror-Forschung muss `FullScreenImageRequest` ausdrücklich berücksichtigen.

Der Fullscreen-Pfad ist eine eigene Untersuchung und darf nicht aus dem Cover-Modell 456 abgeleitet werden.

---

## 35. AAIdrive VirtualDisplay

Die Source-Analyse zeigt bei AAIdrive:

- `VirtualDisplayScreenCapture`
- `FrameUpdater`
- `FullImageView`

Die View startet die Aktualisierung bei Fokus und beendet sie bei Fokusverlust.

Damit ist ein kontinuierlicher dynamischer Bildpfad grundsätzlich source-seitig belegt.

Eine feste Bildrate von 30 oder 60 FPS ist daraus jedoch nicht ableitbar.

---

## 36. BimmerGestalt Screen Mirror

Daneben existiert ein eigener Add-on-Pfad:

```text
io.bimmergestalt.idriveconnectaddons.screenmirror
```

Beobachtet wurden große RHMI-SetData-Bursts.

Ein Beispiel lag bei ungefähr:

```text
216 KiB
```

bei einer beobachteten Größenordnung von:

```text
324 × 666
```

Das ist ein unabhängiger Hinweis darauf, dass große IMAGEDATA-Übertragungen über den RHMI-Transport praktisch möglich sind.

---

## 37. JPEG-/PNG-Mechanismus

Der relevante Schluss lautet:

Es gibt keinen nachgewiesenen HDMI-artigen Rohbildkanal.

Vollbild-/Mirror-Funktionalität muss vielmehr über RHMI-Bildmodelle und Bilddaten laufen.

Die genaue Datenrate, Kompression, Auflösung und Refresh-Rate sind abhängig vom sichtbaren Model und der Implementierung.

Die bisherigen Forensikdaten sprechen für JPEG/PNG-basierte Übertragung.

---

## 38. gmap vs. nomap

Die AAIdrive-Forensik unterscheidet insbesondere:

```text
gmap
```

und

```text
nomap
```

Das Vorhandensein bzw. Fehlen von:

```text
screen-mirror-journal.jsonl
```

ist dabei diagnostisch relevant.

Fehlt die Datei, kann dies auf:

- falsche APK
- nomap-Build
- fehlende Frames
- falschen Mirror-Pfad

hindeuten.

Sie darf nicht automatisch als „Mirror funktioniert nicht“ interpretiert werden.

---

## 39. id5-mirror-lab

`id5-mirror-lab` ist derzeit ein Konzept-/Forschungsprofil.

Es ist kein bereits ausgeliefertes oder F20-feldvalidiertes Profil.

Geplante Phasen:

- M1
- V0
- V1
- V2
- weitere M2–M8

Erst nach Feldnachweis darf daraus eine reale Capability werden.

---

## 40. Cover vs. Screen Mirror

Die aktuelle Trennung lautet:

```text
Model 456
    → Cover / Media Image
```

gegenüber:

```text
State19 / Model531
    → FullImageView / Screen Mirror
```

Das ist eine zentrale Architekturgrenze.

Ein erfolgreicher Test von Model 456 ist kein Mirror-Nachweis.

---

## 41. CDS – eigener Forschungszweig

CDS darf nicht als Nebenpunkt des RHMI-Berichts behandelt werden.

Es existiert eine eigene CDS-Forschung mit:

- Probe
- 48er-Batches
- post-SAS reads
- Capability-/Etch-Reads
- Scheduling
- Write-Fail-Fragen

Relevanter Audit:

`A-2026-189`

Die CDS-Schicht soll langfristig eine eigene Capability- und Simulationsbasis bilden.

---

## 42. Zielbild CDS

Die spätere CDS-Forschung soll nicht nur einzelne Werte abfragen.

Ziel ist eine strukturierte Beschreibung:

```text
CDS Key
   ↓
Register / Value
   ↓
Read semantics
   ↓
Timing
   ↓
Session context
   ↓
Simulation fixture
```

Damit können Fahrzeugdaten später reproduzierbar simuliert werden.

---

## 43. Audio

Die Audio-Forschung hat ebenfalls einen klaren Negativbefund geliefert.

Audit:

`A-2026-192`

Die AAIdrive-Source zeigt keinen End-to-End-PCM-Transport über:

```text
Connected / BCL / Etch
```

Der Etch-Kanal transportiert vielmehr:

- SAS
- RHMI
- AM
- CDS
- AV Control/State

Die Android-Wiedergabe erfolgt über MediaSession-/OS-Audiomechanismen.

---

## 44. AV Context / A2DP

Audit:

`A-2026-193`

`AVContextHandler.av_requestContext` wählt eine MediaSession und fordert anschließend:

```text
av_requestConnection(ENTERTAINMENT)
```

an.

Damit ist Music-Source-/Entertainment-Selection source-seitig belegt.

Noch **UNKNOWN**:

```text
av_requestConnection
    ↓
granted
    ↓
PLAY
    ↓
AVDTP START
    ↓
sustained A2DP media
```

Dieser Zusammenhang muss noch mit Bluetooth-HCI-/A2DP-Forensik korreliert werden.

---

## 45. Audio-Schlussfolgerung

Die derzeit zulässige Aussage lautet:

Audio kann über die Fahrzeugarchitektur wiedergegeben bzw. gesteuert werden.

Nicht belegt ist:

AAIdrive transportiert PCM-Audio über Etch/BCL.

Das wurde durch die Source-Analyse gerade nicht bestätigt.

Der wahrscheinliche Audio-Datenpfad ist getrennt von der RHMI-/Etch-Steuerung.

---

## 46. Debugkanal

Der Debugkanal gehört zu:

iDriveBasic

und ist ein Telefon-/Laborkanal.

Er ist nicht der HU-RHMI-Kanal.

Typischer Host:

```text
Cursor / DebianCursor
192.168.178.187
```

Aktueller Feldtest-Telefonendpunkt:

```text
192.168.178.205:18765
```

---

## 47. Debugkanal-Architektur

Der Host spricht nicht direkt Etch/BCL.

Stattdessen:

```text
Cursor
  ↓ TCP 18765
iDriveBasic DebugChannel
  ↓
bestehende Etch-/BCL-Sitzung
  ↓
F20 HU
```

Das ist eine wichtige Sicherheits- und Architekturgrenze.

---

## 48. Debugkanal-Modi

Vorhanden sind:

- OFF
- TRACE
- RPC
- RAW_ETCH

Befehle umfassen unter anderem:

- diagnose
- logs
- profile list/select/sync
- menu register
- shell apply/publish
- set data/image
- fullscreen
- ACK
- trigger event
- set state
- reregister handlers
- raw_etch_send

Dabei gilt:

```text
debug_result.ok
```

bedeutet lediglich, dass Basic den Frame angenommen/gesendet hat.

Es bedeutet nicht automatisch:

```text
HU sichtbar
```

---

## 49. Operator-Protokoll

Der Debugkanal besitzt außerdem ein Human-in-the-loop-Protokoll.

Eine `debug_instruction` enthält unter anderem:

- instructionId
- experimentId / missionId
- stepId
- title
- text
- response options
- status

Antworten:

- ERLEDIGT
- JA/NEIN
- KOMMENTAR
- NÄCHSTES
- ZURÜCK
- BEENDEN

Das ermöglicht kontrollierte visuelle Beobachtungen, ohne technische Forschungszustände über Chat zu manipulieren.

---

## 50. Chat vs. Debug-RPC

Der Chat ist Kommunikation.

Der Debugkanal ist der technische Steuerkanal.

Das soll strikt getrennt bleiben.

Insbesondere dürfen Chat-Nachrichten nicht implizit:

- Wire-Zustände ändern
- Forschungszustände ändern
- Roh-Frames senden
- Missionsstatus verändern

---

## 51. Research Engine

Die Research Engine bildet die nächste Abstraktionsebene.

Sie trennt:

```text
Research State
Mission State
Connection State
```

Eine Mission besitzt beispielsweise:

```text
mission.json
commands.jsonl
responses.jsonl
trace.jsonl
classification.json
capability-update-proposed.json
```

---

## 52. Capability Map

Die Capability Map liegt unter:

- [`docs/basic/capability-map.yaml`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/capability-map.yaml)
- [`docs/basic/capability-map.json`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/capability-map.json)

Sie ist keine Sammlung von Vermutungen.

Standard:

```text
Messung
  ↓
Classification
  ↓
Proposal
  ↓
Review
  ↓
Capability Map
```

Unreviewte Ergebnisse dürfen die normative Capability Map nicht automatisch verändern.

---

## 53. Aktuelle Capability Map – wichtige Beispiele

**MEASURED**

- `platform.rhmi.lab_idrive_basic.session`
- `platform.rhmi.id5_resources.install`
- `rendering.cover_model_456.runtime_image`
- `rendering.text.dynamic_setdata`
- `rendering.imageid.wire_dispatch`
- `states.rhmi.state_24.audio_toolbar`
- `interaction.action_events.observed`
- `interaction.toolbar.controls_run34`
- `media.rhmi.track_artist_album_cover`
- `vehicle.cds.etch_read`
- `states.rhmi.state_23.reachable`
- `rendering.state24.toolbar.imageid.runtime_visible`
- `rendering.state24.tooltips.setdata`
- `media.state24.shell_metadata.apply`
- `lists.state24.phone_menu.host_populate`
- `rendering.state24.toolbar.imageid_1000.visible`

---

## 54. REJECTED

Scoped negative Befunde:

```text
rendering.model_616.imageid_154.runtime_visible
```

für die getestete Kombination:

```text
F20 / ID5 / State23 / Model616 / IMAGEID154
```

Außerdem:

```text
audio.transport.aaidrive_pcm_over_etch
```

ist als Hypothese verworfen.

---

## 55. UNKNOWN

Unter anderem:

- `interaction.list.selection_to_metadata`
- `rendering.runtime_image_switching`
- `interaction.action_semantics.f20_normative`
- `interaction.e22.run34_reproducible`
- `lists.dynamic_population`
- `lists.state24.image_data`
- `rendering.fullscreen.bounds`
- `rendering.performance.image_refresh_rate`
- `audio.transport.av_request_to_a2dp_media`
- PiDrive-Fähigkeiten
- State23-Inhalte
- normative ACK-Semantik
- Fullscreen-Feldpfad

Die Liste ist nur ein Ausschnitt der vollständigen Capability Map.

---

## 56. iDriveSim

Der Simulator ist ein eigener Entwicklungszweig.

Er soll nicht lediglich ein Mockup der aktuellen UI sein.

Ziele:

- gemessene Capabilities reproduzieren
- gemessene RHMI-Ergebnisse reproduzieren
- Auth-/SAS-Ablauf modellieren
- CDS-Werte simulieren
- RHMI-Fixtures verwenden
- E21/E22-Verhalten reproduzieren
- realistische Fehlerfälle abbilden

Geplant bzw. dokumentiert:

- FSW-like Trigger
- Sweep
- Frequency
- Display
- ACQUIRE
- CAP16 Tabs
- neutrales Vehicle Asset

---

## 57. Simulator und F20

Wichtig:

Der Simulator kann eigene DESCRIPTIONs, Models und Testressourcen verwenden.

Er ersetzt aber nicht die F20-Autorisierung.

Daher:

```text
Simulator success
≠
F20 authorization
```

und:

```text
F20 rejection
≠
simulator bug
```

Beide Systeme müssen bewusst getrennt bewertet werden.

---

## 58. Field-Lab Operations

Der Feldbetrieb wird zunehmend automatisiert.

Wichtige Bestandteile:

- `publishBasicDist`
- Update holen
- Ablauf holen
- `probe-f20-lab.json`
- Inbox `basic-debug-probes/`
- Session Upload
- Debug-APK-Verteilung
- Evidence Bundles
- Research Session Engine
- RHMI Lab Executor

Evidence Bundles liegen beispielsweise unter:

```text
~/idrive-lab/inbox/basic-debug-probes/
```

Lokale APK-/Temporary-Dateien:

```text
~/idrive-lab/dist/
```

Diese gehören nicht ins Git.

---

## 59. RHMI Lab Executor

Wichtige Komponenten:

- [`tools/rhmi_lab/runner.py`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/tools/rhmi_lab/runner.py)
- [`tools/rhmi_lab/wire.py`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/tools/rhmi_lab/wire.py)

Der Runner übergibt `modelId`/`imageId` erneut an `rhmi_set_data`.

Das war erforderlich, um den früher fehlenden `modelId` sauber abzubilden.

`wire.py` unterstützt unter anderem:

- `PHONE_MENU_B64`
- `PLAYLIST_B64`

---

## 60. Host-seitiges Phone Menu

Mit:

```text
raw_etch_phone_menu
```

können Host-seitige Phone Menus erzeugt werden, ohne jedes Mal eine neue APK-RPC-Funktion zu benötigen.

Zusätzlich existiert:

```text
rhmi_set_phone_menu
```

mit:

- Handle
- modelId
- pipe-separated labels

Damit werden Shell- und Wire-Zustand synchronisiert.

---

## 61. Fresh APK vs. Host-only Experiments

Die Forschung unterscheidet:

**Host-only**

Wenn die vorhandene App bereits die notwendige RPC-/Debug-Funktion besitzt.

**Fresh APK**

Wenn eine neue App-Logik erforderlich ist.

Diese Trennung reduziert die Anzahl von Variablen bei F20-Feldtests.

---

## 62. Aktueller Research-Workflow

Der bevorzugte Ablauf ist:

1. Hypothese definieren
2. Profil bestimmen
3. Access Path bestimmen
4. Ausgangszustand erfassen
5. genau eine Variable ändern
6. Wire-Resultat erfassen
7. HU-Reaktion erfassen
8. menschliche Sichtprüfung falls notwendig
9. Classification
10. Capability Proposal
11. Review
12. erst dann Capability Map ändern

---

## 63. Human Observation

Technische Messungen können weitgehend autonom laufen.

Visuelle Fragen müssen dagegen als:

```text
HUMAN_REQUIRED
```

behandelt werden.

Beispiel:

„Ist das neue Icon sichtbar?“

ist nicht durch:

```text
debug_result.ok
```

beantwortbar.

---

## 64. Mission-Prioritäten

Vorgesehen:

- P0 – direkte technische Nachweise
- P1 – kontrollierte Sweeps
- P2 – Performance
- P3 – definierte Experimente

Grundregel:

eine Variable nach der anderen.

Vorher-/Nachher-Snapshot, Timing und Fehlerzustände werden aufgezeichnet.

---

## 65. Keine Blind-Retries

Nach Reconnect oder unklarem Delivery-Zustand darf nicht blind erneut gesendet werden.

Stattdessen:

```text
Delivery unknown
    ↓
Session prüfen
    ↓
HU-Zustand prüfen
    ↓
erst dann fortsetzen
```

Das verhindert, dass ein zweiter Versuch einen bereits teilweise erfolgreichen Versuch verfälscht.

---

## 66. Audits und zentrale Quellen

Der Gesamtstand basiert unter anderem auf folgenden Untersuchungen:

**SAS / Security**

- `A-2026-186`
- [`DEVELOPER-SAS-MYBMW.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/DEVELOPER-SAS-MYBMW.md)
- F20-SAS Developer Guides

**Tunnel / Transport**

- `A-2026-187`

**RHMI Graphics / Screen Mirror**

- `A-2026-188`
- [`DEVELOPER-RHMI-GRAPHICS.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/DEVELOPER-RHMI-GRAPHICS.md)
- [`ID5-MIRROR-LAB-PROFILE-CONCEPT.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/ID5-MIRROR-LAB-PROFILE-CONCEPT.md)
- [`ID5-VOLLBILD-TAB-SPEC.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/ID5-VOLLBILD-TAB-SPEC.md)
- [`ID5-VOLLBILD-UI-SPEC.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/ID5-VOLLBILD-UI-SPEC.md)

**F20 / SAS / CDS / Resource Authorization**

- `A-2026-189`

**E21 / E22 / State24**

- `A-2026-191`
- [`E22-ACTION-RESEARCH.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/E22-ACTION-RESEARCH.md)
- [`RHMI-EVIDENCE.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/RHMI-EVIDENCE.md)
- aktueller Feldbericht vom 28.12.2026

**Audio**

- `A-2026-192`
- `A-2026-193`

**RHMI Technologie**

- `technology-audit/technologies/bmw-rhmi/SHEET.md`

**Bluetooth / Screen Mirror Forensik**

- `bt-analyzer/docs/analysis/DEEP_FORENSIC_RHMI_SCREENMIRROR_20261117.md`

---

## 67. Wichtigste Source-of-Truth-Dokumente

Besonders relevant sind:

- [`docs/basic/RHMI-EVIDENCE.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/RHMI-EVIDENCE.md)
- [`docs/basic/E22-ACTION-RESEARCH.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/E22-ACTION-RESEARCH.md)
- [`docs/basic/DEVELOPER-RHMI-DEBUG-CHANNEL.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/DEVELOPER-RHMI-DEBUG-CHANNEL.md)
- [`docs/DEVELOPER-RHMI-GRAPHICS.md`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/DEVELOPER-RHMI-GRAPHICS.md)

- [`docs/lab-results/`](https://github.com/MPunktBPunkt/iDriveLab/tree/main/docs/lab-results)
- [`docs/basic/capability-map.yaml`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/capability-map.yaml)
- [`docs/basic/capability-map.json`](https://github.com/MPunktBPunkt/iDriveLab/blob/main/docs/basic/capability-map.json)

- [`tools/rhmi_lab/`](https://github.com/MPunktBPunkt/iDriveLab/tree/main/tools/rhmi_lab)
- `iDriveSim/`
- `technology-audit/`
- `bt-analyzer/`

Der aktuelle State24-Feldbericht vom 28.12. ist gegenüber älteren generischen Beschreibungen maßgeblich für die dort tatsächlich beobachteten F20-Ergebnisse.

---

## 68. Was heute als sicher gilt

**FACT / MEASURED**

1. iDriveBasic und iDriveLab/Console sind zwei getrennte Apps.
2. iDriveBasic ist die operative Feld-/Fahrzeug-App.
3. iDriveLab/Console ist das Forschungsinstrument.
4. PiDrive gehört zu iDriveBasic.
5. Der F20 akzeptiert den autorisierten Basic-/Spotify-ID5-RHMI-Pfad.
6. Basic kann READY erreichen.
7. Eine sichtbare RHMI-View kann geöffnet werden.
8. Controls funktionieren in den erfolgreichen E22-Runs.
9. `actionId=-1` ist für den F20-Handler relevant/erforderlich.
10. State24 ist im F20 erreichbar.
11. State24 Toolbar-Modelle 465–475 können Runtime-IMAGEIDs sichtbar darstellen.
12. State24 Tooltips können dynamisch gesetzt werden.
13. Titel/Artist können über 447/445 sichtbar geändert werden.
14. State24-Listen können mit Daten befüllt werden.
15. Model456 kann Runtime-Bilddaten darstellen.
16. Model616/IMAGEID154 unter State23 zeigte im definierten Test keine sichtbare Änderung.
17. Debug-ACK ist nicht gleich Produkt-ACK.
18. AAIdrive transportiert nach aktueller Source-Analyse kein nachgewiesenes PCM über Etch.
19. Screen-Mirror ist technisch als RHMI-IMAGEDATA-Konzept source-seitig belegt.
20. PiDrive ist noch nicht F20-feldvalidiert.

---

## 69. Was heute nicht behauptet werden darf

Nicht behaupten:

- „Model 616 funktioniert nicht.“
- „IMAGEID 1000 funktioniert überall.“
- „State23 ist vollständig verstanden.“
- „List Selection funktioniert im F20 bereits end-to-end.“
- „PiDrive läuft im F20.“
- „Model456 ist Screen Mirror.“
- „RHMI kann direkt HDMI/Raw Video transportieren.“
- „AAIdrive transportiert PCM über Etch.“
- „Debug-ACK ist das HU-ACK.“
- „Simulator-Erfolg beweist F20-Berechtigung.“
- „Ein Cache Miss ist eine Autorisierungsablehnung.“
- „iDriveBasic und iDriveLab sind dieselbe App.“
- „`id5-mirror-lab` ist bereits ein produktives Profil.“

---

## 70. Nächste Prioritäten

### P0 – Basic/PiDrive F20

Frischer 0.3.13-Feldtest:

```text
State24
→ Toolbar
→ Liste
→ genau eine Auswahl
→ 447 Titel
→ 445 Artist
→ 446 Status
```

Ziel:

```text
selection → callback → metadata
```

ohne Host-`shell_apply`.

### P0 – PiDrive

Danach:

```text
Sources
→ Media
→ Actions
→ Now Playing
→ Diagnosis
→ PiDrive
```

Zunächst nur eine Auswahl und eine sichtbare Reaktion.

### P0 – normative Action/ACK-Forschung

Gezielt:

```text
action event
→ HU
→ rhmi_ackActionEvent?
→ confirmId=1?
→ sichtbare Produktreaktion?
```

### P1 – State23

Gezielte Untersuchung:

- 615
- 622
- 624
- 625
- 626

Nicht erneut nur Model616 testen.

### P1 – IMAGEDATA in Listen

Untersuchen:

```text
list model
→ IMAGEDATA
→ IMAGEID
→ text
```

Dabei insbesondere Modell 570.

### P1 – Screen Mirror

Forschungsfolge:

```text
M1
→ State19
→ Model531
→ FullScreenImageRequest
→ statisches Bild
→ dynamisches Bild
→ IMAGEDATA
→ Performance
```

Dabei `gmap`/`nomap` und `screen-mirror-journal.jsonl` sauber trennen.

### P1 – CDS

CDS-Forschung als eigener Track weiterführen:

- Keys
- Register
- Timing
- Reads
- Writes
- Sessionabhängigkeit
- Simulator-Fixtures

### P2 – Audio

Bluetooth-HCI korrelieren:

```text
av_requestConnection
→ granted
→ PLAY
→ AVDTP START
→ sustained A2DP media
```

---

## 71. Strategische Schlussfolgerung

Das Projekt hat inzwischen eine wesentlich solidere Basis als ein gewöhnliches „Android-App-an-BMW“-Experiment.

Die entscheidende Erkenntnis ist:

```text
Transport
≠
Autorisierung
≠
RHMI-Ressource
≠
View
≠
Action
≠
ACK
≠
Media Transport
```

Diese Ebenen müssen weiterhin getrennt untersucht werden.

Gleichzeitig ist ein echter praktischer Durchbruch erreicht:

```text
lab.idrive.basic
        +
autorisierter Spotify-ID5-RHMI-Kontext
        +
reale F20 HU
        ↓
READY
        ↓
sichtbare View
        ↓
bedienbare RHMI
        ↓
State24
        ↓
dynamische Toolbar
        ↓
dynamische Texte
        ↓
Listen
        ↓
Basis für PiDrive
```

Damit ist die Frage

> „Kann überhaupt eine eigene operative Anwendung über den akzeptierten RHMI-Pfad auf dem F20 sichtbar und bedienbar werden?“

praktisch beantwortet:

Ja – unter dem derzeit nachgewiesenen autorisierten Ressourcenpfad.

Die nächste Forschungsstufe besteht nicht mehr darin, grundsätzlich RHMI zum Laufen zu bringen.

Sie besteht darin, die tatsächlich verfügbaren UI-, Action-, Daten-, Bild-, Vollbild-, CDS- und Medienfähigkeiten systematisch zu vermessen und daraus eine belastbare eigene Anwendung zu bauen.

---

## 72. Endziel

Das langfristige Ziel bleibt eine eigene, frei gestaltbare Fahrzeuganwendung, die aus den tatsächlich nachgewiesenen Möglichkeiten des F20/NBT-Evo-Systems aufgebaut wird.

Dazu gehören perspektivisch:

- eigenes Menü
- PiDrive
- Navigation
- Kamera
- Fahrzeugdaten
- Dashboard
- Medien
- dynamische Grafiken
- Vollbild
- Screen Mirror
- weitere Fahrzeugfunktionen

Die technische Strategie lautet dabei:

```text
Forschung
   ↓
Messung
   ↓
Capability Map
   ↓
Simulator
   ↓
kleiner F20-Feldtest
   ↓
Reproduzierbarkeit
   ↓
Produktfunktion
```

Nicht:

```text
Annahme
   ↓
große Implementierung
   ↓
Hoffnung
```

Der aktuelle Stand erlaubt damit erstmals eine klare Trennung zwischen dem, was am realen F20 bereits nachgewiesen, dem, was widerlegt, und dem, was noch offen ist.
