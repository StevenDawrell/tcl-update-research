# Changelog — case history

All notable changes to this investigation. Format based on
[Keep a Changelog](https://keepachangelog.com/); dates are CET.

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
