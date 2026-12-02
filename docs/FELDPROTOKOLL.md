<p align="center"><img src="../assets/header.svg" alt="TCL Update Research" width="100%"></p>

# Feldprotokoll — die Nacht, in der wir die letzten Spuren verfolgten

> **2. Dezember 2026, ~21:40–22:20 Uhr.** Der Fernseher hing per USB-Kabel am
> ADB (autorisiert). Dies ist die Live-Ergänzung zum statischen
> [Recherchestand](RECHERCHE_STAND.md): Die Annahmen, die bislang „zu prüfen"
> waren, wurden ans Gerät getragen und einzeln geklärt. Jeder Schritt war
> read-only oder wurde zurückgesetzt. Nichts wurde geflasht. Geräte-IDs sind
> redigiert.

Das ist das letzte Kapitel — die Ermittler endlich im Raum mit der verschlossenen
Tür, jeder Schlüssel wird vor laufender Kamera ausprobiert.

---

## 21:40 — Baseline: den Raum bestätigen

```
ro.software.version_id  = V8-R75PT01-LF1V548      (installiert)
ro.build.type           = user
ro.boot.flash.locked    = 1
ro.boot.verifiedbootstate = green
ro.crypto.state         = encrypted   (FBE)
/cache                  = 93 MB  (89 MB frei)
Slot                    = _a         (A/B-Gerät)
```

Drei billige Proben, die bislang nur *angenommen* waren:

- **`/cache/recovery` für Shell schreibbar?** → `Permission denied`. Die Idee,
  das Recovery-Kommando selbst zu schreiben, ist **tot** — bestätigt, nicht
  vermutet.
- **`uncrypt` / `update_engine_client` für Shell erreichbar?** → *nicht
  zugänglich*.
- **Factory-Dienst da?** → `init.svc.tcl-factory-1-0: running`, dazu
  `ro.feature.factory_grading_machine: true`. Eine Spur, die es zu verfolgen galt
  (unten).

## 21:41 — Spur 1: `adb sideload`, diesmal korrekt

Der frühere Vermerk „Recovery hat kein `adbd`" stammte aus dem *falschen* Test
(`reboot recovery` zeigt nie ein Sideload-Gerät, selbst auf Hardware, die es kann).
Der korrekte Test:

```
adb reboot sideload-auto-reboot
adb devices        → (leer)
adb devices        → (leer)      # nach 45 s
```

Am TV: das `No command`-Bild mit dem kleinen Zahnrad. `adb` sieht **nichts**. Die
Recovery startet wirklich kein `adbd`. Der sauberste denkbare Treffer — das
*echte signierte* Paket über das Kabel zu streamen, ohne `/cache`, ohne Stick —
**existiert auf diesem Gerät nicht.** Spur geschlossen, diesmal vom Gerät selbst.

*(Die Recovery verlässt man mit 10 s Netzstecker-Ziehen; nichts wurde geschrieben.)*

## 21:49 — Spur 2: die Werks-Hintertür (`127.0.0.1:27856`)

Die Theorie: Im Werksmodus lauscht eine native Middleware auf `27856` und bietet
einen root-Property-Kanal. Würde schon das Starten der Factory-UI den Port öffnen,
hätten wir einen Hebel. Live getestet:

```
netstat | grep 27856      → (zu)
am start …com.tcl.factory.view/.MainMenu
netstat | grep 27856      → (immer noch zu)
ps: vendor.tcl.factory@1.0-service  → läuft als root
getprop …USER_PMODE / shopmode      → 0 (aus)
```

Also: Der root-Dienst *läuft*, aber der Socket bleibt **zu**, bis der TV
tatsächlich im P-Modus ist — und dorthin kommt man nur über den Umschalter im
Werksmenü (die gefährlichen Kalibrier-Bildschirme). Und selbst mit offenem Socket
schreibt der Kanal *Factory*-Properties, nie die Android-`persist.*`, die der
Fake-Server-Weg bräuchte. **Doppelt verriegelt.** Geschlossen.

## 21:57 — Spur 3: Bietet der Server *jetzt* etwas an?

Der eine Weg, der keinen Trick braucht: Böte TCLs Server das Update an, lüde der
Client es selbst nach `/data/fota` — ohne Medium. Wir haben live gefragt:

```
am start …CheckoutVersionActivity      # der einzige Update-Einstieg, den Shell darf
logcat → clientType = TCL-EU-RTD75P-S1, country = 4
         (kein Download, kein Update angeboten)
```

Derzeit nichts im Angebot für dieses Gerät. Damit bleibt die **Service-PIN** der
bewusste Weg, den Server zum Ja zu bewegen.

## 22:05 — Spur 4: den *installierten* Client lesen, nicht die alten Notizen

Die Recherche entstand an einem älteren `ttvs`. Also haben wir den **aktuell
installierten** gezogen und frisch gelesen:

```
com.tcl.ttvs  versionName = 10.65.12_…_261112_overseaTV
targetSdkVersion = 35          → selbst installierte CAs werden NICHT vertraut
usesCleartextTraffic = true    → Klartext erlaubt, aber Endpunkte sind https://
```

`targetSdk 35` macht die Idee „eigene CA installieren und Server fälschen" **noch**
unmöglicher als die alten Notizen behaupteten, nicht weniger.

Dann die exportierte Angriffsfläche, aus dem echten Manifest gelesen:

- **Jede** Update-Komponente — `SystemUpdateService`, `SystemUpdateReceiver`,
  `BootBroadcastReceiver`, der App-Store-`AppProvider` — ist durch
  `com.tcl.permission.START_CHECK_SYSTEMUPDATE` geschützt. Shell wird abgewiesen
  (verifiziert: `Error: Requires permission com.tcl.permission.START_CHECK_SYSTEMUPDATE`).
- Die einzigen **ohne** Permission exportierten Komponenten sind Content-Provider:
  - `MyContentProvider` — die Geräte-Identitäts-Zeile. Beschreibbar (wie die alte
    Recherche fand), aber ohne Wirkung auf die Update-Auswahl.
  - `IdentifierProvider` — liefert auf eine blanke Query nichts.
  - `ProxyBusinessProvider` — **neu seit der alten Analyse.** Wir haben das
    installierte APK dekompiliert und ihn gelesen: ein harmloser Key-Value-Cache
    über eine SQLite-Tabelle (`t_common`) für eine kleine App-Whitelist. Kein
    Dateischreiben, kein `exec`, kein `/data/fota`, kein Download. **Inert.**

Der letzte ungeprüfte Stein, umgedreht — am echten Binary, nicht an der Erinnerung
des Projekts.

---

## Das Urteil der Nacht

Vier Live-Spuren, vier Sackgassen, jede nun durch Beobachtung geschlossen statt
durch Annahme:

| Spur | Geschlossen durch |
|---|---|
| `adb sideload` | Kein `adbd` in der Recovery (live gesehen) |
| Werks-Socket `27856` | Port zu außerhalb P-Modus; Kanal kann `persist.*` nicht setzen |
| Server bietet es jetzt an | `getUpgrade() == null` für dieses Gerät |
| Übersehene exportierte Komponente | Alle Update-Komponenten permission-gesperrt; offene Provider inert |

Statischer und Live-Befund stimmen überein. Es bleiben die Wege, die das
[README](../README.de.md#das-urteil) nennt: ein **USB-Blockmedium**, eine
**Service-PIN**, das **A/B-Paket** (falls auffindbar) — oder schlicht **abwarten**
auf den Rollout. Nicht, weil die Ermittlung aufhörte — sondern weil die Schlösser
halten.
