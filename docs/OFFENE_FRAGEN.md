<p align="center"><img src="../assets/header.svg" alt="TCL Update Research" width="100%"></p>

# Offene Fragen & bewusst nicht versucht

> Zur Vollständigkeit: die nach dem 6.12.2026 offen gebliebenen Fäden und die
> bewusst nicht angegangenen. Jeder Punkt nennt **was** er ist, **warum** er so
> steht und **was es bräuchte**, um ihn zu schließen. Nichts hier ist eine
> versteckte Lücke — es ist die ehrliche Kante der Untersuchung.

## A. GTS-Fetch-Client nachbauen — *offen, nicht abgeschlossen*
- **Ziel:** die Gateway-`RequestId` nachspielen, damit eine selbst gebaute
  Anfrage (Heimatzone oder Fremdzone) eine echte Antwort liefert statt
  `{"code":"111007","RequestId is nil"}`.
- **Stand:** nicht erledigt. Der GTS-/HTTP-DNS-Client (`d.a().c(host, headers, sync)`)
  ist im Dekompilat bis auf Bean-Klassen obfuskiert (`GtsConfigBean`,
  `GtsServerConfig`, `ServerGtsResponse`, `HttpsReqInfo`); die Fetch-Logik steckt
  in umbenannten Klassen und endet evtl. in einer nativen Lib.
- **Was es bräuchte:** das dekompilierte APK (nur lokal) + den GTS-Config-Endpunkt,
  sein Request-Format und seine eigene Signatur — womöglich native RE.
- **Erwarteter Ertrag:** gering. Selbst nachgespielt entscheidet der Server nach
  `dnum`/Region und liefert für dieses Gerät höchstwahrscheinlich weiter kein Angebot.

## B. Live-Fremdzonen-Abfrage über den Hersteller-Override — *blockiert*
- TCL liefert den exakten Schalter in `g9/b0.java`:
  `persist.tcl.update.testCliType` (lenkt das Gerät auf eine andere Zone, mit
  echter GTS-/RequestId-Maschinerie) und `persist.tcl.update.testDebug` (volles
  HTTP-Wire-Log, das die `RequestId` zeigen würde).
- **Blockiert:** beide sind `persist.tcl.update.*`-Properties; die Shell kann sie
  nicht setzen (live getestet: `Failed to set property`, `u:r:shell:s0`, SELinux
  Enforcing).
- **Was es bräuchte:** System-UID oder root — vom gesperrten verified-boot-Gerät
  verwehrt.

## C. Frida / dynamische Instrumentierung am TV — *ausgeschlossen (nicht machbar)*
- Würde erlauben, die echte Anfrage (inkl. `RequestId`) zur Laufzeit mitzulesen,
  statt sie nachzubauen.
- **Hier nicht möglich:** `frida-server` braucht root (keins; kein bekannter
  Exploit für diesen Build), und `frida-gadget` braucht ein neu gepacktes,
  **neu signiertes** APK — `com.tcl.ttvs` ist aber `debuggable=false` und
  plattform-signiert, Resignieren bräuchte TCLs Plattformschlüssel. Dieselbe Wand.

## D. „Bieten US/CN-Server diesem Gerät ein Update?" — *unentscheidbar (nicht „nein")*
- Das Gerät ist über den read-only `clientType` auf die Heimatzone festgenagelt;
  der Override, der es umlenken würde (B), ist blockiert; und die Fremd-Gateways
  sind von außen nicht ohne die GTS-`RequestId` (A) abfragbar.
- **Was es bräuchte:** root oder den Hersteller-Testschalter — also A oder B.

## E. Service-PIN per Brute-Force — *bewusst NICHT versucht*
- Die PIN (`md5id`) wird **serverseitig bei TCL** geprüft. Brute-Force heißt:
  automatisiertes Durchprobieren von Zugangscodes gegen TCLs Produktiv-Infrastruktur.
- **Aus Prinzip abgelehnt:** das ist unbefugter Zugriff / Missbrauch eines fremden
  Dienstes (nicht „Forschung am eigenen Gerät"), serverseitig ratenbegrenzt, und
  liefe ohnehin gegen dieselbe GTS-/`RequestId`-Wand.
- **Legitimer Weg:** die PIN beim TCL-Support anfragen — kostenlos, für genau
  diesen Zweck ausgegeben, an die Gerätenummer gebunden.

## F. Signiertes A/B- oder Delta-Paket beschaffen — *offen (ein Kanal ungeprüft)*
- Kein öffentliches `payload.bin` / A/B- / Delta-Paket für `R75PT01` (`0008T01`)
  im offenen Netz gefunden; die Plattform ist neu.
- **Ungeprüft:** der TCL-Telegram-„Firmware-Bot" / Community-Kanal ist die eine
  verbliebene Quelle und wurde nicht abgefragt (Telegram-seitig, durch dich).
- Ein echtes signiertes Delta ≤ ~89 MB liefe über den normalen `/sdcard`-Weg; ein
  signiertes A/B-Paket über das Datenkabel — beides ohne USB-Stick, falls auffindbar.

---

**Fazit:** Jeder rein softwareseitige Weg, die signierte Firmware ohne
Wechselmedium zu installieren, mündet weiter in eines der drei Tore (Wechsel-
Blockmedium, Hersteller-OTA-Server oder Hersteller-Signierschlüssel). Die obigen
offenen Punkte brauchen entweder root/den Hersteller-Testschalter oder sind die
legitimen Hersteller-Wege (Service-PIN, ein beschafftes signiertes Paket).
