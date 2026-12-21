# TCL-Update-Forschung
### Der Fall des Fernsehers, der sich partout nicht aktualisieren lässt

[![Status](https://img.shields.io/badge/Fall-geschlossen-E2231A)](#das-urteil)
[![Reproduzierbar](https://img.shields.io/badge/reproduzierbar-ja-brightgreen)](#die-ermittlung-nachstellen)
[![Belege](https://img.shields.io/badge/Belege-live%20%2B%20statisch-444)](docs/FELDPROTOKOLL.md)
[![DSGVO](https://img.shields.io/badge/Datenschutz-redigiert-orange)](docs/DATENSCHUTZ.md)
[![Lizenz](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
![Sprache](https://img.shields.io/badge/lang-DE%20%7C%20EN-E2231A)

<p align="center"><img src="assets/tv-banner.de.svg" alt="TCL Update Research — ein Smart-TV mit einer System-Update-Meldung" width="100%"></p>

> **Der Fall in einem Satz.** Ein TCL-Google-TV hält eine neuere, völlig gültige,
> **werkssignierte** Firmware in Händen — und weigert sich trotzdem, sie zu
> installieren, solange man nicht quer durchs Zimmer geht und einen **USB-Stick**
> einsteckt. Netzwerk? Nein. Interner Speicher? Nein. Die Frage war:
> **Gibt es doch einen Weg hinein?**
>
> Dieses Repository ist die vollständige Fallakte. Geschrieben so, dass eine
> neugierige Einsteigerin sie versteht und eine Expertin ihr traut — und wie in
> jedem guten `???`-Krimi verrät es die Auflösung erst, wenn du jeden Verdächtigen
> kennengelernt hast.

**🔎 [Direkt zum Urteil ↓](#das-urteil)**  ·  **Deutsch** · [English](README.md)

---

## Der Tatort

Ein Wohnzimmer. Ein **TCL 55C655** (Chassis *G10*, Realtek-*RTD75P*-Plattform,
Menü-ID `0008T01`, ein Google TV). Installiert ist `V8-R75PT01-LF1V548`. Eine
neuere Version, `…V648`, existiert und ist **korrekt von TCL signiert** — die
Datei liegt vor, alle 1.974 MB. Der Fernseher installiert sie bereitwillig …
*vom USB-Stick*.

Die Frage des Besitzers ist einfach und berechtigt: **Es ist mein Fernseher, es
ist das signierte Update des Herstellers — warum ein Stick? Geht das nicht übers
Netz oder aus dem eigenen Speicher?**

Diese harmlose Frage öffnete einen Kriminalfall im verschlossenen Raum.

## Der verschlossene Raum — drei Schlösser, eine Tür

Damit ein Update installiert wird, muss die Datei an den einen Ort gelangen, den
die **Recovery** lesen kann. Dorthin zu kommen heißt, drei Schlösser zu knacken —
und das Vertrackte daran: **Jedes Schloss öffnet nur ein Schlüssel, den die beiden
anderen verbieten.**

| 🔒 | Das Schloss | Warum es hält |
|---|---|---|
| **1 — Die winzige Zelle** | Der einzige Arbeitsspeicher der Recovery, `/cache`, ist **93 MB** groß. Das Update ist **1.974 MB**. Von `/sdcard` aus muss das System die ganze Datei erst dorthin **kopieren**. Passt nicht — 22× zu groß. |
| **2 — Das Wachssiegel** | Der Weg, der die Zelle umgeht, `/data/fota`, ist für die Recovery direkt lesbar (keine Kopie). Aber dort **schreiben** darf nur die User-ID des Herstellers. Eine normale Shell nicht. |
| **3 — Das Hersteller-Siegel** | Selbst wenn die Datei ankommt, prüft `RecoverySystem.verifyPackage()` eine **Ganzdatei-Signatur** gegen den Herstellerschlüssel — **bevor** auch nur ein Befehl des Pakets läuft. Keine Signatur, keine Installation. Und: Bootloader gesperrt, Verified Boot `green`, `/data` verschlüsselt — „einfach mal root werden" gibt es nicht. |

Schloss 1 über `/data/fota` knacken → Schloss 2 hält.
Schloss 2 mit einem Fake-Server knacken → Schloss 3 (und TLS) hält.
Schloss 3 mit einem selbstgebauten Paket knacken → die Signatur hält.

Das ist der Raum. Jetzt zu den Verdächtigen.

## Die verfolgten Spuren

Jeder plausible Weg wurde zur Spur. Jede wurde bis zum Ende verfolgt. ✓ = geht,
✗ = Sackgasse, ⚠︎ = geht, braucht aber etwas, das nur der Hersteller hat.

| Spur | Die Hoffnung | Der Befund | Urteil |
|---|---|---|---|
| **Ablage auf `/sdcard`** | Das dokumentierte „lokale Update" | FUSE erzwingt die 93-MB-`/cache`-Kopie → scheitert bei ~50 % | ✗ |
| **Schreiben nach `/data/fota`** | Die Zelle ganz umgehen | Nur `system`, Shell wird abgewiesen | ✗ |
| **`adb sideload`** | Hineinstreamen, ohne `/cache`, ohne Stick | **Live getestet:** Recovery startet kein `adbd`; der TV bleibt auf dem `No command`-Bild, `adb` sieht nichts | ✗ |
| **Den Update-Server fälschen** | Dem TV die *echte* signierte Datei selbst reichen | Kein Cert-Pinning — aber der Client vertraut **nur System-CAs** (`targetSdk 35`); der Klartext-Testendpunkt hängt an einem `system`-only-Schalter | ✗ |
| **Die Werks-Hintertür** (`127.0.0.1:27856`) | Ein root-Property-Kanal im Werksmodus | **Live getestet:** Der Port bleibt zu, solange der TV nicht im Werksmodus ist; und der Kanal schreibt *Factory*-Properties, nie die nötigen Android-`persist.*` | ✗ |
| **Eigenes A/B-`payload.bin` bauen** | A/B-Pakete umgehen `/cache` von Haus aus | Der A/B-Pfad **lebt** (`isAbUpdateZip: true`, kein `/cache`) — stirbt dann an der Signatur. Bauen ≠ signieren. | ✗ |
| **Eine übersehene exportierte Komponente** | Eine vergessene Tür in die Update-App | **Live nachgeprüft** am *installierten* Client (`ttvs 10.65.12`): alle Update-Komponenten permission-gesperrt; offen sind nur eine harmlose Identitäts-Zeile und ein Key-Value-Cache | ✗ |
| **Ein kleineres, signiertes Delta-Update (≤ 89 MB)** | Passt in die Zelle → läuft über den normalen `/sdcard`-Weg, ohne Tricks | Würde tatsächlich gehen — **wenn** es so ein Paket für diese neue Plattform gibt | ⚠︎ |
| **USB-Blockmedium** (Kartenleser, alte HDD, Handy) | Recovery liest ein echtes Blockgerät direkt | Geht. Kein „Stick" nötig — jedes Blockgerät zählt. Aber es ist eben *Wechselmedium*. | ✓ |
| **Service-PIN von TCL** | Der Server selbst bietet die Datei an → Client schreibt nach `/data/fota` | Geht, übers Netz, ohne Medium. Die PIN ist an die Gerätenummer gebunden und kommt vom Support. | ✓ |

Der vollständige Katalog — 20+ Wege, exakte Code-Stellen, Dekompilat-Belege —
steht in [**docs/RECHERCHE_STAND.md**](docs/RECHERCHE_STAND.md). Die Nacht, in der
wir die letzten Spuren *live über USB* verfolgt haben, ist Bild für Bild im
[**Feldprotokoll**](docs/FELDPROTOKOLL.md).

## Das Urteil

**Gibt es einen rein softwareseitigen Weg, das signierte Update ohne Wechselmedium
zu installieren?** Nach statischer Analyse **und** einer Live-Sitzung am Gerät:

> **Nein — nicht ohne einen von drei Schlüsseln, die der Besitzer nicht hat:**
> ein **Wechsel-Blockmedium**, den **OTA-Server des Herstellers** oder den
> **Signierschlüssel des Herstellers**. Jeder Software-Weg mündet in eines dieser
> drei Tore.

Und hier die Wendung, die aus dem Fall ein *befriedigendes* Ende macht statt eines
traurigen: **Das ist kein kaputter Fernseher. Es ist ein Fernseher, dessen
Schlösser alle funktionieren.** Die Ermittlung ist am Ende der Beweis, dass
Signaturen, Verschlüsselung und Sandbox genau ihre Arbeit tun. Das „Scheitern",
einen Bypass zu finden, ist die Sicherheit, die *gelingt*.

**Was den Besitzer wirklich zum Update bringt — einfach zuerst:**

1. **Beliebiges USB-Blockmedium** — Kartenleser mit der microSD aus dem Handy,
   alte HDD/SSD, Handy im Massenspeicher-Modus, sogar ein Raspberry-Pi-Zero-Gadget.
   FAT32. *Kein Marken-„Stick" nötig.*
2. **Service-PIN vom TCL-Support** (Gerätenummer angeben) → das Update kommt übers
   Netz direkt nach `/data/fota`, ganz ohne Medium.
3. **Abwarten**, bis TCL es regulär für dieses Gerät ausrollt.
4. **Für Bastler:** ein werkssigniertes **A/B**-Paket (`payload.bin`,
   `ota-type=AB`) *würde* über USB-Kabel ohne `/cache`-Grenze laufen — die eine
   Tür, die ohne Stick aufgeht, sofern man so ein Paket auftreibt.

---

## Fallakten (technische Doku)

| Dokument | Inhalt |
|---|---|
| [docs/HINTERGRUND.md](docs/HINTERGRUND.md) | Wie das Werkzeug arbeitet, die technischen Grundlagen |
| [docs/INSTALLATIONSWEG.md](docs/INSTALLATIONSWEG.md) | `uncrypt`, der `/cache`-Engpass, A/B vs. Block, der USB-Weg |
| [docs/RECHERCHE_STAND.md](docs/RECHERCHE_STAND.md) | Der vollständige Befundkatalog: jeder Weg, jede Code-Stelle, jeder Live-Test |
| [docs/FELDPROTOKOLL.md](docs/FELDPROTOKOLL.md) | **Die Live-Sitzungen:** (I, 2.12.) Spur für Spur am Gerät; (II, 6.12.) API-Tiefbohrung, Log-Deobfuskation und ehrliche Nachprüfung jeder aus der Doku übernommenen Annahme |
| [docs/TESTPLAN.md](docs/TESTPLAN.md) | Die Geräte-Testbatterie, die das Feldprotokoll abarbeitet |
| [docs/OFFENE_FRAGEN.md](docs/OFFENE_FRAGEN.md) | Was offen, blockiert oder bewusst nicht versucht ist — mit Begründung und was es bräuchte |
| [src/README.md](src/README.md) | RE-Herkunft: dekompilierte Komponenten, exakte Code-Stellen |
| [scripts/](scripts/) | Reproduzierbare, bereinigte Werkzeuge |

Englische Synthese: [OVERVIEW](docs/en/OVERVIEW.md) · [INSTALLATION_PATH](docs/en/INSTALLATION_PATH.md) · [RESEARCH_STATE](docs/en/RESEARCH_STATE.md) · [FIELD_LOG](docs/en/FIELD_LOG.md)

## Die Ermittlung nachstellen

Jeder zentrale Befund hat ein Skript in [scripts/](scripts/) und eine
Geräte-Baseline in [docs/RECHERCHE_STAND.md](docs/RECHERCHE_STAND.md). Der
Offline-Selbsttest beweist die strukturelle Kernaussage allein aus dem Paket:

```bash
python scripts/verify_findings.py <paket>.zip
```

Maschinenlesbare Zusammenfassung: [data/summary.json](data/summary.json).

---

## Für die Presse / 30 Sekunden

| Frage | Antwort |
|---|---|
| Was wurde untersucht? | Jeder Weg, die eigene signierte Firmware eines TCL-Google-TV **ohne USB-Stick** zu installieren. |
| Wurde der TV „geknackt"? | **Nein.** Nichts installiert, verändert oder umgangen. Das Gerät ist unverändert. |
| Ein Sicherheitsproblem? | **Nein** — im Gegenteil. Die Schutzmechanismen (Signaturen, SELinux, Verschlüsselung) hielten alle; die Studie *bestätigt* sie. |
| Praktische Folge? | Beliebiges USB-Kartenleser-Medium (kein Marken-Stick) oder eine TCL-**Service-PIN** (ganz ohne Medium). |
| Echte Schwachstelle? | Eine *separat* offengelegte (**CVE-2025-55971**, blindes SSRF über UPnP) wurde bestätigt — ist für Update-Manipulation **nicht nutzbar** → [disclosure/](disclosure/). |
| Warum es zählt | „Update aus lokalen Dateien" ist auf modernen TVs bewusst dichtgemacht. Der **Hersteller-Server**, nicht die Nutzerdatei, ist der Kontrollpunkt. |

> **Datenschutz.** Keine echten Geräte-IDs, Seriennummern, Tokens oder Schlüssel —
> alle `REDACTED_*`. Siehe [docs/DATENSCHUTZ.md](docs/DATENSCHUTZ.md).

## Ethik & Verantwortung

- **Nichts** installiert, geflasht oder dauerhaft verändert; jeder Live-Test war
  read-only oder wurde zurückgesetzt ([Feldprotokoll](docs/FELDPROTOKOLL.md)).
- **Keine** Sicherheitsfunktion umgangen — die Studie bestätigt ihre Wirksamkeit.
- Geräte-IDs redigiert (DSGVO).
- CVE-2025-55971 ist bereits öffentlich; dieses Repo erklärt, warum es für
  Update-Manipulation **nicht ausreicht**, ohne es ausnutzbar zu machen.

## Lizenz

MIT — siehe [LICENSE](LICENSE). Fallhistorie in [CHANGELOG.md](CHANGELOG.md).
