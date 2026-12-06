<p align="center"><img src="../../assets/header.svg" alt="TCL Update Research" width="100%"></p>

# Field Log — the night we chased the final leads

> **2 December 2026, ~21:40–22:20 CET.** The television was connected over a USB
> cable (ADB, authorized). This is the live companion to the static
> [Research State](RESEARCH_STATE.md): the assumptions that still read
> "to be verified" were taken to the device and settled, one by one. Every step
> was read-only or reverted. Nothing was flashed. Device identifiers are
> redacted.

Think of this as the last chapter — the detectives finally in the room with the
locked door, trying each key on camera.

---

## 21:40 — Baseline: confirming the room

```
ro.software.version_id  = V8-R75PT01-LF1V548      (installed)
ro.build.type           = user
ro.boot.flash.locked    = 1
ro.boot.verifiedbootstate = green
ro.crypto.state         = encrypted   (FBE)
/cache                  = 93 MB  (89 MB free)
slot                    = _a         (this is an A/B device)
```

Three cheap probes that had only ever been *assumed*:

- **`/cache/recovery` writable by shell?** → `Permission denied`. The idea of
  writing the recovery command ourselves is **dead**, confirmed, not assumed.
- **`uncrypt` / `update_engine_client` reachable by shell?** → *inaccessible*.
- **Factory service present?** → `init.svc.tcl-factory-1-0: running`, and
  `ro.feature.factory_grading_machine: true`. A thread worth pulling (below).

## 21:41 — Lead #1: `adb sideload`, done correctly

The earlier note "recovery has no `adbd`" came from the *wrong* test
(`reboot recovery` never shows a sideload device, even on hardware that supports
it). The correct test:

```
adb reboot sideload-auto-reboot
adb devices        → (empty)
adb devices        → (empty)      # after 45 s
```

On the TV: the `No command` screen with the little gear. `adb` sees **nothing**.
The recovery genuinely starts no `adbd`. The cleanest possible win — streaming the
*real signed* package over the cable, no `/cache`, no stick — **does not exist on
this unit.** Lead closed, this time from the device itself.

*(Recovery exits with a 10-second power-cycle; nothing was written.)*

## 21:49 — Lead #2: the factory back door (`127.0.0.1:27856`)

The theory: in factory mode a native middleware listens on `27856` and offers a
root-level property channel. If merely launching the factory UI opened it, we'd
have a lever. Tested live:

```
netstat | grep 27856      → (closed)
am start …com.tcl.factory.view/.MainMenu
netstat | grep 27856      → (still closed)
ps: vendor.tcl.factory@1.0-service  → running as root
getprop …USER_PMODE / shopmode      → 0 (off)
```

So: the root service *runs*, but the socket stays **closed** until the TV is
actually in P-mode — which is only reachable through the factory menu's own
toggle (the dangerous calibration screens). And even with the socket open, the
channel writes *factory* properties, never the Android `persist.*` the fake-server
route would need. **Double-locked.** Closed.

## 21:57 — Lead #3: does the server offer anything *now*?

The one path that needs no trickery: if TCL's server offered the update, the
client would download it to `/data/fota` itself — no media. We asked it, live:

```
am start …CheckoutVersionActivity      # the one update entry shell may call
logcat → clientType = TCL-EU-RTD75P-S1, country = 4
         (no download, no upgrade offered)
```

Nothing on offer for this device right now. That leaves the **service PIN** as the
deliberate way to make the server say yes.

## 22:05 — Lead #4: re-reading the *installed* client, not the old notes

The research was done against an older `ttvs`. So we pulled the **currently
installed** one and read it fresh:

```
com.tcl.ttvs  versionName = 10.65.12_…_261112_overseaTV
targetSdkVersion = 35          → user-installed CAs are NOT trusted
usesCleartextTraffic = true    → cleartext allowed, but endpoints are https://
```

`targetSdk 35` makes the "install our own CA and fake the server" idea **more**
impossible than the old notes claimed, not less.

Then the exported attack surface, read from the real manifest:

- **Every** update component — `SystemUpdateService`, `SystemUpdateReceiver`,
  `BootBroadcastReceiver`, the app-store `AppProvider` — is guarded by
  `com.tcl.permission.START_CHECK_SYSTEMUPDATE`. Shell is denied (verified:
  `Error: Requires permission com.tcl.permission.START_CHECK_SYSTEMUPDATE`).
- The only components exported **without** a permission are content providers:
  - `MyContentProvider` — the device-identity row. Writable (as the old research
    found), but it has no effect on update selection.
  - `IdentifierProvider` — returns nothing to a bare query.
  - `ProxyBusinessProvider` — **new since the old analysis.** We decompiled the
    installed APK and read it: it is a benign key-value cache over one SQLite
    table (`t_common`) for a small whitelist of apps. No file write, no `exec`,
    no `/data/fota`, no download. **Inert.**

The last unexamined stone, turned — against the real binary, not the project's
memory of it.

---

## The night's verdict

Four live leads, four dead ends, each now closed by observation rather than
assumption:

| Lead | Closed by |
|---|---|
| `adb sideload` | No `adbd` in recovery (seen live) |
| Factory socket `27856` | Port closed outside P-mode; channel can't set `persist.*` |
| Server offers it now | `getUpgrade() == null` for this device |
| Overlooked exported component | All update components permission-locked; open providers inert |

The static conclusion and the live conclusion agree. The remaining routes are the
ones the [README](../../README.md#the-verdict) names: a **USB block medium**, a
**service PIN**, the **A/B package** (if sourced), or simply **waiting** for the
rollout. Not because the investigation stopped — because the locks hold.

---

# Field Log II — the API deep-dive & an honest re-audit (6 Dec 2026)

> Prompted by a fair challenge: *which conclusions were only assumed from the
> documentation, never tested here?* This session re-tested the load-bearing
> assumptions live on the device, and pushed the "query another region's server"
> idea as far as it can go. Device identifiers, app keys and tokens are redacted.

## Assumptions re-tested live — all confirmed

| Claim (previously doc-sourced) | Live result (6 Dec) |
|---|---|
| Shell cannot set the update test-properties | `setprop persist.tcl.update.testCliType …` → `Failed to set property` |
| Shell cannot set the cleartext test flag | `setprop persist.system.update.test.flag true` → `Failed to set property` |
| `/data/fota` is vendor-only | `drwxrwx--- system system`; shell `touch` → `Permission denied` |
| `clientType` is read-only | `setprop ro.product.clientType …` → `Failed to set property` |
| Shell context is unprivileged | `u:r:shell:s0`, SELinux **Enforcing** |

So these are no longer assumptions: they are measured.

## Breaking into the update API (new ground)

The earlier research only ever hit a blanket `403` from the upgrade servers and
attributed it to a TLS-client-fingerprint filter. That was correct — and it is
**bypassable from a PC**:

- A TLS-impersonating client (curl's browser-fingerprint mode) gets **past the
  `403`** to the real application gateway.
- The app's request signature (`XTCL-HMAC-SHA256` over method, path, query,
  signed headers and body hash, keyed with the app secret) was **reproduced and
  accepted** — the gateway returns application-level errors, not auth errors.
- The app obfuscates sensitive fields in its own logs with a reversible
  running-XOR (seed `0x12`, `out[i] = out[i-1] XOR in[i]`, then `\n`/`\` escaped
  to words). Inverting it recovered the **exact request** the device sends:
  a **POST with a JSON body** (`upgradeIncrRequest { app, parameter { client },
  upmptype }`) — not the flat GET the old notes assumed — carrying the device's
  region (a single EU country), `systemver`, `devmodel` (= the clientType),
  and app/version fields.

## The wall: a gateway `RequestId`

Every hand-built request is rejected with
`{"error":{"code":"111007","info":"request parameter error:RequestId is nil"}}`.
`RequestId` is **not** a literal anywhere in the app, not the body's `callid`,
not a header we could name. The real client reaches the gateway through TCL's
**GTS / HTTP-DNS layer** (`HttpDnsInterceptor` → a `GtsConfigBean` that resolves
an `accessDomain` and injects server-provided `httpDNSNeedHeaders` and `g-*`
headers). That GTS client is obfuscated down to bean classes in this decompile —
not reconstructable here — so the `RequestId` it carries could not be replayed.

## The resolution — a built-in override, locked away

Reconstructing GTS turned out to be unnecessary to *answer the question*. The
app (`g9/b0.java`) ships explicit **test overrides**:

```
persist.tcl.update.testDebug    → full HTTP wire logging (would print RequestId)
persist.tcl.update.testCliType  → overrides clientType  ⇒ on-device zone spoof
persist.tcl.update.testDnum     → overrides the device number
persist.tcl.update.testVersion  → overrides the reported version
persist.tcl.update.testPid      → overrides the project id
```

This is exactly the "pretend to be an Asian/US unit and ask that region's
server" lever — built by the vendor, legitimate, and it would make the TV itself
issue the cross-region query with its real GTS/RequestId machinery (and, via
`testDebug`, log the whole thing). But all five are `persist.tcl.update.*`
properties, and (as measured above) the shell cannot set them: `Failed to set
property` under an enforcing `u:r:shell:s0` context. Setting them needs system
UID or root, which the locked, verified-boot device denies.

## Honest status of "do US / CN offer an update?"

**Undetermined from here — not "no".** The device is pinned to its home region by
a read-only `clientType`; the override that would re-point it is a system-only
property we cannot set; and the foreign gateways cannot be queried from outside
without replaying the GTS-layer `RequestId`. Answering it for real needs either
root or the vendor's test switch. What *is* firmly established: the home-region
server returns no offer for this device, and the signature/transport/storage
gates documented elsewhere all hold.
