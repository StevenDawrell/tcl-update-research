<p align="center"><img src="../../assets/header.svg" alt="TCL Update Research" width="100%"></p>

# Open Questions & Deliberately Not Attempted

> For completeness: the threads left open after 6 Dec 2026, and the ones not
> attempted on purpose. Each entry says **what** it is, **why** it stands where
> it does, and **what it would take** to close. Nothing here is a hidden gap —
> it is the honest edge of the investigation.

## A. GTS fetch-client reconstruction — *open, not completed*
- **Goal:** replay the gateway `RequestId` so a hand-built request (to the home
  zone or a foreign one) returns a real answer instead of
  `{"code":"111007","RequestId is nil"}`.
- **Status:** not done. The GTS / HTTP-DNS client (`d.a().c(host, headers, sync)`)
  is obfuscated down to bean classes (`GtsConfigBean`, `GtsServerConfig`,
  `ServerGtsResponse`, `HttpsReqInfo`) in the decompile; the fetch logic sits in
  renamed classes and may bottom out in a native library.
- **What it would take:** the decompiled APK (local only) + resolving the GTS
  config endpoint, its request format and its own signing — possibly native RE.
- **Expected payoff:** low. Even if replayed, the server decides by
  `dnum`/region and most likely still returns no offer for this device.

## B. Live cross-region query via the vendor test-override — *blocked*
- TCL ships the exact switch in `g9/b0.java`:
  `persist.tcl.update.testCliType` (re-points the device to another zone, with
  its real GTS/RequestId machinery) and `persist.tcl.update.testDebug` (full HTTP
  wire logging, which would print the `RequestId`).
- **Blocked:** both are `persist.tcl.update.*` properties; the shell cannot set
  them (tested live: `Failed to set property`, `u:r:shell:s0`, SELinux enforcing).
- **What it would take:** system UID or root — denied by the locked, verified-boot
  device.

## C. Frida / dynamic instrumentation on the TV — *ruled out (infeasible)*
- Would let us read the real request (incl. `RequestId`) at runtime instead of
  rebuilding it.
- **Not possible here:** `frida-server` needs root (none; no known exploit for
  this build), and `frida-gadget` needs the target APK repackaged and **re-signed**
  — but `com.tcl.ttvs` is `debuggable=false` and platform-signed, so resigning
  needs TCL's platform key. Same wall as everywhere else.

## D. "Do US / CN servers offer an update to this hardware?" — *undetermined (not "no")*
- The device is pinned to its home zone by a read-only `clientType`; the override
  that would re-point it (B) is blocked; and the foreign gateways can't be queried
  from outside without the GTS `RequestId` (A).
- **What it would take:** root, or the vendor test switch — i.e. A or B.

## E. Service-PIN brute-force — *deliberately NOT attempted*
- The PIN (`md5id`) is validated **server-side at TCL**. Brute-forcing it means
  automated credential-guessing against TCL's production infrastructure.
- **Declined on principle:** that is unauthorized-access / abuse of a third
  party's service (not "research on one's own device"), it is rate-limited, and it
  would hit the same GTS/`RequestId` wall anyway.
- **Legitimate route:** request the PIN from TCL support — free, issued for exactly
  this purpose and bound to the device number.

## F. Sourcing a signed A/B or incremental package — *open (one channel unexplored)*
- No public `payload.bin` / A/B / incremental package for `R75PT01` (`0008T01`)
  was found on the open web; the platform is new.
- **Unexplored:** the TCL Telegram "Firmware Bot" / community channel is the one
  remaining source and was not queried (Telegram-side, user-driven).
- A genuine signed incremental ≤ ~89 MB would install via the normal `/sdcard`
  path; a signed A/B package would install over the data cable — both without a
  USB stick, if one can be obtained.

---

**Bottom line:** every software-only route to install the signed firmware without
removable media still resolves to one of the three gates (removable block medium,
the vendor OTA server, or the vendor signing key). The open items above either
need root/the vendor test switch, or are the legitimate vendor routes
(service PIN, a sourced signed package).
