<p align="center"><img src="../assets/header.svg" alt="TCL Update Research" width="100%"></p>

# Testplan: ADB-Sitzung am Gerät

> **Einordnung.** Dieser Plan widerspricht dem Ergebnis in
> [RECHERCHE_STAND.md](RECHERCHE_STAND.md) nicht. Er arbeitet die wenigen
> Punkte ab, die bisher **angenommen**, aber nicht **live gemessen** wurden —
> allen voran der `adb sideload`-Befund. Es geht ausschließlich um das
> **echte, hersteller­signierte** Paket `V8-R75PT01-LF1V648.zip`; es wird
> nichts umsigniert und keine Signaturprüfung umgangen. Gelöst werden soll nur
> das **Transport-/Cache-Tor**, nicht das Signatur-Tor.

Verbindung an diesem Abend: **USB-Kabel-ADB**. „Ohne USB" meint hier *ohne
Wechsel-Blockmedium* (Stick/Karte); das Datenkabel ist erlaubt.

---

## Reihenfolge (nach Erfolgsaussicht × geringem Risiko)

| # | Phase | Kernfrage | Risiko |
|---|---|---|---|
| 0 | Baseline & billige Neu-Proben | Stimmt der gemessene Zustand noch? | keins |
| 1 | `adb sideload` korrekt | War „kein adbd" ein Fehlschluss? | gering |
| 2 | APK-Greps + Helfer-Skripte | Gibt es einen übersehenen prop-/Datei-Hebel? | keins (PC) |
| 3 | Werksmodus → Port 27856 | Lässt sich eine `persist`-Property setzen? | mittel |
| 4 | Klartext-Testserver → `/data/fota` | Liefert der Client sich das Paket selbst? | mittel |
| 5 | Paketbeschaffung (parallel) | Gibt es ein kleineres/AB-Paket oder eine PIN? | keins |
| 6 | billige Reststücke | Recovery-Kommando/BCB, `update_engine` | gering |

---

## Phase 0 — Baseline & billige Neu-Proben

Zustand frisch erfassen und drei bisher ungetestete Dinge prüfen.

```bash
adb devices -l
adb shell getprop ro.software.version_id        # installierte Version (Namenspräfix)
adb shell getprop ro.build.display.id
adb shell getprop ro.product.clientType
adb shell getprop persist.sys.device.dnum        # erwartet: REDACTED_DNUM

# NEU 1 — darf shell in die Recovery-Kommandozone schreiben?
adb shell 'ls -ldZ /cache/recovery; touch /cache/recovery/_probe && echo WRITE_OK || echo WRITE_DENIED'
# NEU 2 — uncrypt / update_engine für shell erreichbar?
adb shell 'which uncrypt; uncrypt 2>&1 | head -3'
adb shell 'update_engine_client --status 2>&1 | head -5'
# NEU 3 — ein Dump fürs ganze Feldzeug
adb shell getprop | grep -iE "factory|pmode|dmode|design|aging|crypto|tcl.update|system.update|recovery"
adb shell service list | grep -iE "factory|update|recovery|ota"
adb shell 'netstat -an 2>/dev/null | grep -iE "2785|LISTEN"'
```

`WRITE_OK` bei NEU 1 macht Phase 6 interessant; die Dumps speisen Phase 3.

---

## Phase 1 — `adb sideload`, diesmal korrekt  *(Top-Priorität)*

Der frühere Befund „Recovery startet keinen `adbd`" stammt vermutlich aus dem
falschen Test (`reboot recovery` + `adb devices` zeigt **nie** ein Sideload-Gerät,
auch auf Geräten, die es können). `adbd` im Sideload-Modus wird erst durch den
Sideload-Boot **oder** die Menüauswahl gestartet.

```bash
adb reboot sideload-auto-reboot
# 25–30 s warten, dann mehrfach:
adb devices                 # Ziel: eine Zeile endet auf "sideload"
# falls ja:
adb sideload V8-R75PT01-LF1V648.zip      # % bis 100 beobachten, TV rebootet
```

Kein Sideload-Gerät? Vor dem Abhaken beide Varianten:

```bash
adb reboot sideload                      # ohne auto-reboot
adb reboot recovery                      # dann am TV: "Apply update from ADB"
```

**Bedeutung.** Zieht Phase 1, wäre das ein **positiver** Befund zur Kernfrage
des Repos: signiertes OTA ohne Wechselmedium. Sideload streamt das Paket in die
Recovery — **keine `/cache`-Kopie**, V648 ist ein Voll-OTA (kaum Stash), und
`verifyPackage` besteht, weil die echte Signatur unberührt bleibt. **Risiko
minimal** (Recovery ohne gültiges Paket bootet zurück) — **Strom nicht ziehen**.

---

## Phase 2 — APK-Greps + Helfer-Skripte *(PC, parallel, kein Geräterisiko)*

Gezielte Mustersuche über die Dekompilate — die Lücken, die der bisherige
Datei-Schreiber-Sweep offen ließ:

- **2A (Jackpot):** exportierter, permission-freier Component, dessen Code
  `SystemProperties.set(` / `.setProperty(` mit steuerbarem Schlüssel erreicht →
  setzt `persist.system.update.test.flag` **ohne** Werksmodus.
- **2B:** exportierter Schreiber nach `/data/fota`, `/data/UpdatePlatformType.txt`
  oder in die ttvs-Pref `filePath`/`pin_code`.
- **2C:** wer macht `getPModeStatus/getDModeStatus` wahr, und das exakte
  Byteprotokoll von Port **27856** → daraus `scripts/factory_sock.py`.
- **2D:** Felder von `UpdateResponseBean/UpgradeBean` (version, fileurl, fileMd5,
  size) → daraus `scripts/upgrade_server.py` (LAN-Antwortserver).

Ergebnis: Befund je Hebel + zwei einsatzbereite Skripte.

---

## Phase 3 — Werksmodus → Root-`setprop` über Port 27856  *(mittleres Risiko)*

Nur wenn 2C einen Einstieg findet. Werksmodus-Kandidat auslösen → `netstat` auf
27856 → bei offenem Port `factory_sock.py set persist.system.update.test.flag true`,
zurücklesen, rebooten, mit `getprop` bestätigen.

> **Risiko.** Das Werksmenü zeigt Panel-/HDCP-/Key-Kalibrierung. **Nur die eine
> Property setzen** — an diesen Punkten nichts verstellen.

---

## Phase 4 — Klartext-Testserver → `/data/fota`

Nur wenn eine `persist`-Property gesetzt wurde (aus Phase 3 oder 2A). Dann spricht
der Client **unverschlüsseltes HTTP** zum Testendpunkt — die einzige verbliebene
Wand (TLS-System-CA) entfällt damit.

`testfilter-upgrade.huan.tv` per `adb reverse`/DNS auf `upgrade_server.py` zeigen,
der eine `UpgradeBean` mit `fileurl=http://<pc>/V8-R75PT01-LF1V648.zip` liefert →
der Client (als `system`) lädt nach `/data/fota` → `uncrypt` erzeugt die block.map
→ Recovery installiert cache-frei. **Signatur bleibt intakt.** Vollständige Kette
ohne Wechselmedium; hängt allein am Setzen *einer* Property.

---

## Phase 5 — Paketbeschaffung *(parallel, ohne Gerät)*

- **5A — kleines inkrementelles OTA (≤ ~89 MB):** passt in die `/cache`-Kopie →
  läuft über den schon funktionierenden `/sdcard`-Weg, ganz ohne Exploit.
- **5B — signiertes AB-Paket** (`payload.bin`, `ota-type=AB`): `adb push` →
  lokales Update, cache-frei (live bewiesen). Kandidaten mit
  `scripts/inspect_package.py` prüfen.
- **5C — Service-PIN** von TCL (dnum `REDACTED_DNUM`): offizieller Netzpfad nach
  `/data/fota`.

> R75PT01 / Menü-ID 0008T01 ist eine neue Plattform — Community-Verfügbarkeit von
> 5A/5B ist unsicher. Prüfen, nicht darauf verlassen.

---

## Phase 6 — billige Reststücke

Nur falls Phase 0 `WRITE_OK` ergab: Recovery-`command` + BCB selbst schreiben
(block.map für FBE-`/data` braucht aber weiterhin `uncrypt`/root — wahrscheinlich
tot, 5 Min Gewissheit). Dazu `update_engine_client --status` gegenchecken und
`setupwizard` vs. `manual` im logcat vergleichen.

---

## Ausdrücklich NICHT antasten *(aussichtslos / Brick-Risiko)*

root/Magisk · TLS-User-CA · Bootloader-Unlock/fastboot · `/cache` neu
partitionieren · `adb backup/restore` · selbst gebautes/neu signiertes
`payload.bin` · Identitäts-DB · Fake-Server über TLS · `Update.img` ohne
USB-Bootloader-Burn · DVB-Channel-Update.
