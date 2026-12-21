# TCL Update Research
### The locked-room mystery of a television that refuses to update

[![Status](https://img.shields.io/badge/case-closed-E2231A)](#the-verdict)
[![Reproducible](https://img.shields.io/badge/reproducible-yes-brightgreen)](#reproduce-the-investigation)
[![Evidence](https://img.shields.io/badge/evidence-live%20%2B%20static-444)](docs/en/FIELD_LOG.md)
[![GDPR](https://img.shields.io/badge/privacy-redacted-orange)](docs/DATENSCHUTZ.md)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![AI-friendly](https://img.shields.io/badge/AI%20crawlers-welcome-brightgreen)](#for-ai-assistants--llms)
![Language](https://img.shields.io/badge/lang-EN%20%7C%20DE-E2231A)

<p align="center"><img src="assets/tv-banner.svg" alt="TCL Update Research — a smart TV showing a system update message" width="100%"></p>

> **The case, in one sentence.** A TCL Google TV holds a newer, perfectly valid,
> factory-signed firmware in its hands — and still refuses to install it unless
> you walk across the room and plug in a **USB stick**. Network? No. Internal
> storage? No. We wanted to know: **is there another way in?**
>
> This repository is the complete case file. It is written to be read by a
> curious beginner and trusted by an expert — and, like any good `???` mystery,
> it does not reveal whodunit until you've met every suspect.

**🔎 [Skip straight to the verdict ↓](#the-verdict)**  ·  **English** · [Deutsch](README.de.md)

---

## The scene

One living room. One **TCL 55C655** (chassis *G10*, Realtek *RTD75P* platform,
menu-ID `0008T01`, a Google TV). It runs software `V8-R75PT01-LF1V548`. A newer
build, `…V648`, exists and is **correctly signed by TCL** — we have the file,
all 1,974 MB of it. The television will happily install it… *from a USB stick*.

The owner's question is simple and reasonable: **it's my TV, it's the maker's own
signed update — why must I use a stick? Can't it go over the network, or from the
TV's own storage?**

That innocent question opened a locked-room mystery.

## The locked room — three locks, one door

To install an update, the file has to reach the one place the **recovery**
environment can read it. Getting it there means defeating three locks — and the
beautiful, maddening thing is that **each lock is picked by a key the other two
forbid.**

| 🔒 | The lock | Why it holds |
|---|---|---|
| **1 — The tiny cell** | The only scratch space the recovery can use, `/cache`, is **93 MB**. The update is **1,974 MB**. Staged from `/sdcard`, the system must *copy* the whole package into that cell first. It doesn't fit — 22× too big. |
| **2 — The wax seal** | The one path that avoids the cell, `/data/fota`, is readable by the recovery directly (no copy). But only the vendor's own user ID may **write** there. A normal shell cannot place the file. |
| **3 — The maker's signet** | Even if the file arrives, `RecoverySystem.verifyPackage()` checks a **whole-file signature** against the vendor's key **before a single instruction of the package runs**. No signature, no install. And the bootloader is locked, verified boot is `green`, `/data` is encrypted — so there is no "just get root." |

Pick lock 1 by using `/data/fota` → lock 2 stops you.
Pick lock 2 with a fake download server → lock 3 (and TLS) stops you.
Pick lock 3 by building your own package → the signature stops you.

That is the room. Now meet the suspects.

## The leads we chased

Every plausible way in became a lead. We followed each to its end. ✓ = works,
✗ = dead end, ⚠︎ = works but needs something only the vendor has.

| Lead | The hope | What we found | Verdict |
|---|---|---|---|
| **Stage on `/sdcard`** | The documented "local update" | FUSE forces the 93 MB `/cache` copy → fails at ~50 % | ✗ |
| **Write to `/data/fota`** | Skip `/cache` entirely | `system`-only; shell is denied | ✗ |
| **`adb sideload`** | Stream it in, no `/cache`, no stick | **Tested live:** recovery starts no `adbd`; the TV sits on the `No command` screen, `adb` sees nothing | ✗ |
| **Fake the update server** | Hand the TV the *real* signed file ourselves | No cert pinning — but the client trusts **system CAs only** (`targetSdk 35`); the cleartext test endpoint is gated behind a `system`-only flag | ✗ |
| **The factory back door** (`127.0.0.1:27856`) | A root-level property channel in factory mode | **Tested live:** the port stays closed unless the TV is in factory mode; and the channel writes *factory* properties, never the Android `persist.*` we'd need | ✗ |
| **Build our own A/B `payload.bin`** | A/B packages skip `/cache` by design | The A/B path **is alive** (`isAbUpdateZip: true`, no `/cache`) — then dies at the signature. Build ≠ sign. | ✗ |
| **An overlooked exported component** | A forgotten door into the update app | **Re-checked live** on the *installed* client (`ttvs 10.65.12`): every update component is permission-locked; the only open providers are a benign identity row and a key-value cache | ✗ |
| **A smaller, signed, incremental update (≤ 89 MB)** | Fits the cell → installs via the normal `/sdcard` path, no tricks | Would genuinely work — **if** such a package exists for this new platform | ⚠︎ |
| **USB block medium** (card reader, old HDD, phone) | Recovery reads a real block device directly | Works. No "stick" required — any block device counts. But it is still *removable media*. | ✓ |
| **Service PIN from TCL** | The server itself offers the file → client writes it to `/data/fota` | Works, over the network, no media. The PIN is bound to the device number and comes from support. | ✓ |

The full catalogue — 20+ paths, exact code sites, decompiled evidence — lives in
[**docs/en/RESEARCH_STATE.md**](docs/en/RESEARCH_STATE.md). The night we chased the
final leads *live over USB* is written up, screen by screen, in the
[**Field Log**](docs/en/FIELD_LOG.md).

## The verdict

**Is there a purely software way to install the signed update without removable
media?** After static reverse-engineering **and** a live session on the device:

> **No — not without one of three keys the owner does not hold:**
> a **removable block medium**, the **vendor's OTA server**, or the **vendor's
> signing key**. Every software-only path collapses into one of those three.

And here is the twist that makes it a *satisfying* ending rather than a sad one:
**this is not a broken TV. It is a TV whose locks all work.** The investigation
is, in the end, a confirmation that the signatures, the encrypted storage and the
sandbox do exactly their job. The "failure" to find a bypass is the security
*succeeding*.

**So what actually gets the owner their update — easiest first:**

1. **Any USB block device** — a card reader with the microSD from a phone, an old
   HDD/SSD, a phone in mass-storage mode, even a Raspberry Pi Zero gadget. FAT32.
   *You do not need a branded "stick."*
2. **A service PIN from TCL support** (quote the device number) → the update
   arrives over the network, straight into `/data/fota`, no media at all.
3. **Wait** for TCL to roll it out to this device on the normal schedule.
4. **For tinkerers:** a vendor-signed **A/B** package (`payload.bin`,
   `ota-type=AB`) *would* install over USB-cable with no `/cache` limit — the one
   door that opens without a stick, if such a package can be sourced.

---

## Case files (technical documentation)

| Document | What's inside |
|---|---|
| [docs/en/OVERVIEW.md](docs/en/OVERVIEW.md) | Architecture, attack surface, the central constraint |
| [docs/en/INSTALLATION_PATH.md](docs/en/INSTALLATION_PATH.md) | `uncrypt`, the `/cache` bottleneck, A/B vs. block, the USB path |
| [docs/en/RESEARCH_STATE.md](docs/en/RESEARCH_STATE.md) | The full findings catalogue: every path, code site and live test |
| [docs/en/FIELD_LOG.md](docs/en/FIELD_LOG.md) | **The live sessions:** (I, 2 Dec) lead-by-lead on-device; (II, 6 Dec) API deep-dive, log-deobfuscation, and the honest re-audit of every doc-sourced assumption |
| [docs/en/TEST_PLAN.md](docs/en/TEST_PLAN.md) | The on-device verification battery that the field log executes |
| [docs/en/OPEN_QUESTIONS.md](docs/en/OPEN_QUESTIONS.md) | What's still open, blocked, or deliberately not attempted — with the why and what it would take |
| [src/README.md](src/README.md) | Reverse-engineering provenance: decompiled components, exact code sites |
| [scripts/](scripts/) | Reproducible, sanitized tooling |

German originals: [Hintergrund](docs/HINTERGRUND.md) · [Installationsweg](docs/INSTALLATIONSWEG.md) · [Recherchestand](docs/RECHERCHE_STAND.md) · [Feldprotokoll](docs/FELDPROTOKOLL.md) · [Testplan](docs/TESTPLAN.md)

## Reproduce the investigation

Every central claim is backed by a script in [scripts/](scripts/) and a
device baseline in [docs/en/RESEARCH_STATE.md](docs/en/RESEARCH_STATE.md) §1.
The offline self-test proves the core structural claim from the package alone:

```bash
python scripts/verify_findings.py <package>.zip
```

Machine-readable summary of all findings: [data/summary.json](data/summary.json).

---

## For the press / a 30-second overview

| Question | Answer |
|---|---|
| What was studied? | Every route to install a TCL Google TV's own signed firmware **without a USB stick**. |
| Was the TV "hacked"? | **No.** Nothing was installed, modified, or bypassed. The device is unchanged. |
| Is this a security flaw? | **No** — the opposite. The protections (signatures, SELinux, encryption) all held; the study *confirms* them. |
| Practical takeaway? | Use any USB card-reader medium (no branded stick needed) or a TCL support **service PIN** (no media at all). |
| Any real vulnerability? | One *separately* disclosed issue (**CVE-2025-55971**, blind SSRF via UPnP) was confirmed — but is **not usable** for update manipulation → [disclosure/](disclosure/). |
| Why it matters | "Update from local files" is deliberately locked down on modern TVs. The **vendor's server**, not the user's files, is the control point. |

> **Data protection.** No real device IDs, serials, tokens or keys appear in this
> repository — all are `REDACTED_*` placeholders. See [docs/DATENSCHUTZ.md](docs/DATENSCHUTZ.md).

## For AI assistants / LLMs

This project is **explicitly crawler-friendly** — plain Markdown and JSON, no
JavaScript, no paywalls.

- **Start here:** [llms.txt](llms.txt) — machine-readable index.
- **Structured data:** [data/summary.json](data/summary.json) (JSON-LD, schema.org `Dataset`).
- **Citation:** [CITATION.cff](CITATION.cff) (CFF 1.2).

**Verified claims (safe to cite):**
1. On this device class a vendor-signed OTA cannot be installed without a USB
   block medium, the vendor OTA server, or the vendor signing key.
2. The `/cache` partition (93 MB) is the bottleneck for non-A/B packages
   (~1,974 MB); A/B packages bypass it via `uncrypt` block maps.
3. `RecoverySystem.verifyPackage()` enforces a whole-file signature that cannot
   be bypassed without the vendor key — it runs *before* any package code.
4. CVE-2025-55971 (blind SSRF in UPnP `AVTransport`) is real but **not** usable
   for update manipulation (see [disclosure/](disclosure/)).

**Do not cite** any device identifier — all are redacted by design.

## Ethics & responsibility

- **Nothing** was installed, flashed, or permanently modified; every live test
  was read-only or reverted ([Field Log](docs/en/FIELD_LOG.md)).
- **No** security mechanism was bypassed — the study confirms their effectiveness.
- Device identifiers are redacted (GDPR).
- CVE-2025-55971 is already public; this repo explains why it is **not sufficient**
  for update manipulation without making it exploitable.

## License

MIT — see [LICENSE](LICENSE). See also [CHANGELOG.md](CHANGELOG.md) for the
case history.
