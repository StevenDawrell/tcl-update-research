# Changelog — case history

All notable changes to this investigation. Format based on
[Keep a Changelog](https://keepachangelog.com/); dates are CET.

## 2026-12-21 — Open-questions ledger (completeness)

### Added
- [docs/en/OPEN_QUESTIONS.md](docs/en/OPEN_QUESTIONS.md) ·
  [docs/OFFENE_FRAGEN.md](docs/OFFENE_FRAGEN.md): the threads left open, blocked,
  or deliberately not attempted after 6 Dec — each with what/why/what-it-would-take.
  Covers GTS fetch-client reconstruction (open), the vendor test-override
  (blocked), Frida (ruled out), the US/CN question (undetermined, not "no"),
  service-PIN brute-force (declined on principle), and sourcing a signed A/B /
  incremental package (open). Linked from both READMEs.

### Status
- Investigation documented end to end: what was done, what was confirmed live,
  and now what remains untried and why. The repository is a complete record.

## 2026-12-06 — API deep-dive & honest re-audit

### Verified live (previously assumed from docs)
- Shell cannot set `persist.tcl.update.*` or `persist.system.update.test.flag`
  (`Failed to set property`, context `u:r:shell:s0`, SELinux enforcing).
- `/data/fota` is `system`-only (`Permission denied`); `clientType` is read-only.

### New ground
- The upgrade servers' blanket `403` is a TLS-fingerprint filter and is
  **bypassable** with a browser-fingerprint-impersonating client; the app's
  `XTCL-HMAC-SHA256` signature was reproduced and accepted.
- The app's log obfuscation (reversible running-XOR, seed `0x12`) was cracked;
  the **real request is a POST JSON body** (`upgradeIncrRequest`), not a flat GET.
- Hand-built requests are blocked by a gateway `RequestId` injected by TCL's
  obfuscated **GTS / HTTP-DNS** layer (not reconstructable from the decompile).
- Found built-in vendor overrides in `g9/b0.java` —
  `persist.tcl.update.testCliType` (on-device zone/clientType spoof), `testDnum`,
  `testVersion`, `testPid`, `testDebug` (full wire logging) — **all system-only
  properties the shell cannot set.** The zone-spoof is a real, locked-away feature.

### Result
- "Do US/CN servers offer an update?" is **undetermined from here, not 'no'** —
  it needs root or the vendor test switch. Full write-up: Field Log II
  ([EN](docs/en/FIELD_LOG.md) · [DE](docs/FELDPROTOKOLL.md)).

## 2026-12-02 — Live session & case file redesign

### Added
- **Field Log** of the live on-device session, EN + DE
  ([docs/en/FIELD_LOG.md](docs/en/FIELD_LOG.md) ·
  [docs/FELDPROTOKOLL.md](docs/FELDPROTOKOLL.md)): `adb sideload`, the factory
  socket, the live update check, and a fresh read of the *installed* client.
- **Test plan** for the on-device verification battery, EN + DE
  ([docs/en/TEST_PLAN.md](docs/en/TEST_PLAN.md) · [docs/TESTPLAN.md](docs/TESTPLAN.md)).
- Visual identity: a hand-drawn smart-TV banner (EN/DE) and a slim page header
  across the docs ([assets/](assets/)).

### Verified live (previously assumptions)
- `adb sideload` — recovery starts **no `adbd`**; the TV halts on `No command`.
- Factory socket `127.0.0.1:27856` — **closed** unless the TV is in P-mode;
  merely launching the factory UI does not open it.
- The update server offers **nothing** to this device right now
  (`getUpgrade() == null`).
- `/cache/recovery` is **not** shell-writable; `uncrypt` / `update_engine_client`
  are not shell-reachable.
- Re-read the **installed** client `com.tcl.ttvs 10.65.12` (`targetSdk 35`):
  every update component is permission-locked; the one new exported provider
  (`ProxyBusinessProvider`) is a benign key-value cache — **inert**.

### Changed
- README (EN + DE) rebuilt as a structured, accessible **case file** — expert
  underneath, readable on top.

### Result
- The live findings **confirm** the static conclusion: no software-only install
  without a removable block medium, the vendor OTA server, or the vendor key.

## 2026-11-11 — Research complete (initial public release)

### Added
- Full static reverse-engineering study (EN synthesis + DE originals), the
  findings catalogue, reproducible scripts, `data/summary.json`, `llms.txt`.
- Contextual disclosure of **CVE-2025-55971** (blind SSRF via UPnP) — confirmed,
  but **not** usable for update manipulation.

### Result
- A well-evidenced negative, with the three gates identified and the practical
  routes documented.
