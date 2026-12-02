<p align="center"><img src="../../assets/header.svg" alt="TCL Update Research" width="100%"></p>

# Test Plan: On-Device ADB Session

> **Framing.** This does **not** contradict the negative result in
> [RESEARCH_STATE.md](RESEARCH_STATE.md). It works through the few points that
> were so far **assumed** rather than **measured live** — above all the
> `adb sideload` finding. Only the **vendor-signed** package
> `V8-R75PT01-LF1V648.zip` is used; nothing is re-signed and no signature check
> is bypassed. We are solving the **transport/cache gate**, not the signature
> gate.

Connection this evening: **USB-cable ADB**. "Without USB" means *without a
removable block medium* (stick/card); the data cable is allowed.

## Order (likelihood × low risk)

1. **Baseline & cheap new probes** — re-capture state; test whether `shell` can
   write `/cache/recovery`, whether `uncrypt`/`update_engine` are reachable, and
   dump factory/crypto/update props + listening sockets. *(no risk)*
2. **`adb sideload`, done right (TOP).** The old "no `adbd` in recovery" verdict
   likely came from the wrong test. Use `adb reboot sideload-auto-reboot`, then
   watch `adb devices` for a `sideload` entry, then
   `adb sideload V8-R75PT01-LF1V648.zip`. Fallbacks: `adb reboot sideload`, and
   `adb reboot recovery` → "Apply update from ADB". If it works it streams the
   signed package with **no `/cache` copy** and `verifyPackage` passes — a
   **positive** answer to this repo's core question. *(low risk; don't cut power)*
3. **APK greps + helper scripts (PC).** Hunt for an overlooked exported,
   permission-free `SystemProperties.set` sink (2A) or a writer to `/data/fota` /
   the ttvs `filePath` pref (2B); extract the factory-mode entry and the
   `127.0.0.1:27856` byte protocol (2C → `factory_sock.py`) and the
   `UpgradeBean` fields (2D → `upgrade_server.py`). *(no device risk)*
4. **Factory mode → `setprop` via port 27856.** Only if 2C finds an entry: open
   the port, set `persist.system.update.test.flag true`, confirm after reboot.
   *(medium risk — set only that one property; touch no calibration items)*
5. **Cleartext test server → `/data/fota`.** Only once a `persist` property is
   set: the client then speaks plain HTTP, so the TLS-trust wall is gone. Point
   `testfilter-upgrade.huan.tv` at `upgrade_server.py`, which returns an
   `UpgradeBean` with `fileurl=http://<pc>/…V648.zip`; the client (as `system`)
   downloads to `/data/fota`, `uncrypt` maps it, recovery installs cache-free.
   Signature stays intact. *(medium risk)*
6. **Sourcing (parallel):** a small **incremental** OTA (≤~89 MB, fits the
   `/cache` copy → plain `/sdcard` path), a signed **A/B** package
   (`payload.bin`, `ota-type=AB`), or a **service PIN** from TCL
   (dnum `REDACTED_DNUM`). R75PT01 / 0008T01 is new — availability uncertain.
7. **Cheap leftovers:** recovery `command`/BCB write (only if step 1 showed the
   dir writable — likely dead under FBE), `update_engine_client --status`,
   `setupwizard` vs `manual` logcat diff. *(low risk)*

## Do NOT attempt (hopeless / brick risk)

root/Magisk · TLS user-CA · bootloader unlock/fastboot · repartitioning `/cache`
· `adb backup/restore` · self-built/re-signed `payload.bin` · identity DB ·
fake server over TLS · `Update.img` without a USB bootloader burn · DVB channel
update.
