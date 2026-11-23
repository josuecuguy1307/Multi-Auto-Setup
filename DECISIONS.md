# DECISIONS.md — MAS portable device

Each decision: what, why, alternatives dropped, and who reviewed it. Advisor advice is kept verbatim at the end (A-1, …).
Dates are absolute. "Advisor" = Fable 5.2 (`claude-fable-5-2`) consulted as a read-only subagent; "reviewer" = `.claude/agents/reviewer.md`.

---

## D-001 Where the device lives (2026-11-17)
- Code goes into the MAS repo on branch `device/v0`: `src/mas_device/` (Python: gate, key protocol, log, runtime), `device/` (tests,
  acceptance, firmware, hardware, medium, evals, paper). Existing `envrec*` packages are reused, not forked.
- MISSION 8.1 says the repo shows no license: **outdated**. `main` carries Apache-2.0 (`LICENSE`, `NOTICE` naming Josué Arcos). No license
  decision is needed for the software; the hardware license is proposed in D-014 and left to Josué.

## D-002 Harness and Claude Code features adopted (2026-11-17)
Installed: the session runs the desktop app's bundled Claude Code **2.1.325**; the `claude` on PATH (winget) is still **2.1.79**. I read the
official advisor and model-config pages and the part of the changelog the fetch returned (2.1.323–2.1.326); I did **not** read every entry
from 2.1.79 to 2.1.322, so features from that range may be missing here.

Adopted:
- **Advisor = Fable 5.2.** It exists and requires ≥ 2.1.321; the `fable` alias resolves to `claude-fable-5-2`; Opus 5.5 accepts Fable as
  advisor. In this interactive session it is consulted as a read-only subagent (`model: fable`), which ran as Fable 5.2 (A-1). In the loop,
  `run.sh` passes `--advisor fable` (env `MAS_ADVISOR`, set it to `off` to disable). Caveat: under `-p`, Fable is billed to usage credits
  **without asking** — recorded in NEEDS_HUMAN.md.
- **`run.sh` picks a Claude binary ≥ 2.1.321** (env `CLAUDE_BIN`, else the newest found), because the PATH one cannot use Fable 5.2.
- **Fresh `claude -p` sessions in a loop**, stopped by the oracle (`device_accept.py status` exit 0) or `AGENT_STOP`. Considered `/goal` and
  `--bg`/`respawn`: kept the loop because its stop condition is a deterministic script, not the model's judgment; `/goal` may be added inside a
  session later.
- **Hooks** (`.claude/settings.json` → `scripts/device_hook.py`): SessionStart injects STEER.md, AGENT_STOP and the open criteria;
  PreToolUse(Bash) is the commit gate (refuses `git commit` while a PASS is stale or results were hand-edited); Stop auto-commits only when
  device tests and `verify` are green, never pushes, never blocks (a blocking Stop hook stops applying after 8 blocks; and 2.1.326 made
  `decision: block` hold in more cases, so no hook here ever blocks except the commit gate).
- **Subagents** in `.claude/agents/`: `evaluator` (Read/Glob/Grep/Bash, no Write/Edit, FAIL by default, runs the product) and `reviewer`
  (advisor stand-in). Parallel work only for independent units, each in its own worktree (`isolation: worktree`) with a lock file in
  `current_tasks/`.
- **Sandbox:** the Claude Code Bash sandbox is macOS/Linux/WSL only, so on this Windows host the container is the sandbox
  (`device/harness/Dockerfile`, next unit). `sandbox.autoAllowBashIfSandboxed` (2.1.325) is set inside the container profile only.

Oracle design: `scripts/device_accept.py` — default FAIL; skip/missing/zero tests = FAIL; a PASS stores the content hash of the files it
covers and turns STALE when they change; `verify` detects hand edits (checksum) and an out-of-date ACCEPTANCE.md table. The oracle has its own
tests (`device/tests/test_harness.py`). Planned hardening from A-1 §7: saboteur patches that must flip the suite red; run-time seeds.

## D-003 Architecture: key + compute (2026-11-17; advisor A-1 §1, §8.2)
- **Key**: small MCU with a physical button and a display; holds the Ed25519 signing key and the counter; signs only after a press. It is
  the only approval path for writes.
- **Compute v0 = the host's own CPU/GPU**, launched by hand by the host's owner from a read-only USB mass-storage LUN (write-protect set by
  the device, never CD-ROM, never HID, never autorun). **Pi 5 mode is VM-emulated only in v0**: a Pi 5 wants up to 5 V/5 A and many host ports
  give 2.5–7.5 W, and its gadget port is its power input. **Jetson is cut.** (Recorded in NEEDS_HUMAN.md for Josué to confirm.)
- **Policy gate** is a separate process from the model; the model has zero ambient authority (llama-server is inference only) and can
  only *request* actions through a narrow RPC. Defence in depth where the OS offers it (Landlock/seccomp, restricted token, sandbox-exec).
- Phase 2 precedes the hardware: a **software key** speaking the identical protocol, labelled SIMULATED. MAS `chat_choice` approvals are
  disabled in the device build.
- Reuses MAS: `envrec_net` identities and pairing, `prepare_write` (shown action + undo recorded before the write), the policy function.
  Fixes required before reuse (A-1 §2): undo arguments must come from a signed token, not from store events `Actor.loop` can append;
  `plan: shown[:600]` truncation replaced by logging the full structured action.

## D-004 Approval token (2026-11-17; advisor A-1 §3; implemented in `src/mas_device/approval.py`)
Changed from the builder's first draft (JSON with `issued_at` and a persisted `last_counter`) after the advisor's review:
- The key signs a **fixed-width 177-byte body**, no JSON on the MCU:
  `"MAS-APPROVE-v1\0" | key_id[8] | counter u64 | session_id[32] | nonce[16] | action_hash[32] | undo_hash[32] | summary[32 ASCII] | class u8 | press_window_s u8`
  + pure Ed25519 (RFC 8032, SHA-512) signature, 64 bytes. Firmware must use Monocypher's optional `monocypher-ed25519`, not its default BLAKE2b EdDSA.
- **Single use = a random nonce the gate holds in memory** and deletes on first success; a restart forgets every outstanding nonce. No
  persistent `last_seen` is needed on a host that must keep no trace. The counter is for ordering and gap detection; within a session it must increase.
- **TTL on the gate's monotonic clock** from `begin` (120 s max); the key enforces only its press window on its own tick. No `issued_at`.
- **Host binding**: `session_id = sha256("MAS-SESSION-v1\0" | len | session_pub | pairing_transcript)`.
- **action_hash** = sha256(domain | strict canonical JSON) on the host only; canonical form refuses floats, bytes, sets, tuples, non-NFC
  strings, non-string keys, ints beyond 64 bits; duplicate JSON keys are refused at parse time. The action includes the target's
  **pre-state hash** (TOCTOU).
- **undo_hash** is bound at approval; a WRITE or JOIN_FLEET without an undo is never offered. Executing an undo is a new action of class UNDO
  with its own nonce and press, accepted only if its hash matches an undo_hash from a consumed token (Phase 2 gate).
- **Classes**: WRITE, UNDO, JOIN_FLEET, EXPORT_DATA, NET_UP, LOG_HEAD, INSPECT_SESSION (no cross-protocol reuse).
- **Summary**: derived deterministically from the action (`summary_for`), shown on the key with the counter, signed; the gate rejects a token
  whose summary differs from what it re-derives. A lying host gets a token the gate refuses.
- A rejected attempt with the wrong action does **not** burn the token (the token only ever covers its own action); expiry does burn it.

## D-005 Threat model (2026-11-17; advisor A-1 §2)
Boundary: the key protects the host **from the model and from injected data**, not from a compromised host. In host-compute mode the gate
and the model share an OS user; the separation is what the OS provides. Table (attack → mitigation → test) is in A-1 §2 and becomes
`device/tests/test_guardrails.py` in Phase 2; each attack gets a positive control against a deliberately weakened build.

## D-006 Guardrails → mechanism → criterion (2026-11-17)
| MISSION 4.1 rule | Mechanism | Criterion |
|---|---|---|
| 1 nothing without the owner's explicit action; no HID, no autorun | owner-launched runtime; USB descriptors limited to MSC (+NCM after a press); no service/autostart created | P2-PORTABLE, P2-GUARDRAILS, P4-FW-EMU (descriptor allowlist) |
| 2 read-only by default; one fresh approval per write | gate refuses any write tool without a token; one press = one request; INSPECT_SESSION press for reads (D-012) | P2-GATE, P2-GUARDRAILS |
| 3 signed, bound to the action hash, single-use, expiring | D-004 | P1-UNIT, P4-FW-HOST |
| 4 limits outside the model's reach | gate is a separate process; policy and pinned keys on the RO LUN; key firmware has no opcode to change them | P2-GUARDRAILS, P4-FW-EMU (opcode allowlist) |
| 5 complete append-only log visible to both owners | hash chain, head countersigned by the key (LOG_HEAD), shown on screen; export only with EXPORT_DATA approval | P2-LOG |
| 6 nothing installed after unplug unless joined; every write records its undo | D-010 three-arm diff; undo_hash bound | P2-ZEROTRACE, P2-GATE |
| 7 propagation always human-initiated | node build has no deploy-further code (MAS `worker_can_deploy_further: false`); JOIN_FLEET is its own class | P2-FLEET, P2-GUARDRAILS |
| 8 no scanning, no firewall/router changes, no credential collection, no evasion | device registry excludes `lan-sweep` and any socket-scanning skill; denylist of tools; static scan of the device build | P3-READONLY, P2-GUARDRAILS |
| 9 inspection reports, never exploits | no exploit code (source scan); report only | P3-READONLY |
| 10 inspection data stays local | no egress in inspection (pcap / no-network container); EXPORT_DATA class for any export | P3-READONLY |

## D-007 Key MCU, firmware language, emulation path (2026-11-17; advisor A-1 §4)
**STM32U585 (Cortex-M33, TrustZone), C portable core (no heap, ~300 lines), Monocypher + monocypher-ed25519.** Path: host build + libFuzzer
→ QEMU `mps2-an505` (M33, core only, UART transport) → Renode STM32 platform (if no U5 model, L552, labelled). Same Python harness drives
framed (COBS) transcripts on all three. Dropped: RP2350 (emulation uncertain; published glitch breaks on early steppings), TKey (touch not
button, FPGA BOM, reciprocal hardware license — its "key identity derives from firmware hash" idea is documented and copied in spirit),
TamaGo (application SoCs), Rust (no gain for this size). Not verifiable in emulation: RDP/secure-boot lock, glitch and side channels, TRNG,
real USB enumeration, debounce/ESD, flash endurance — all labelled and listed in the paper's limitations. Advisor said its emulator claims
are from memory: verify QEMU/Renode support on day one of Phase 4.

## D-008 Display yes, secure element no (2026-11-17; advisor A-1 §5)
SSD1306 OLED behind the HAL showing the signed summary and counter (a bare code derived from the hash is theatre: the host computes both
sides). ATECC608B cannot do Ed25519: DNP footprint only; physical key extraction is out of scope for v0, mitigated by revocation.

## D-009 PCB as code (2026-11-17; advisor A-1 §6)
KiCad files are canonical; gates = `kicad-cli` ERC/DRC + KiBot, zero exclusions, capped no-connects, schematic parity, zero unrouted,
fab rule file. Authoring with Zener (diodeinc/pcb) after a time-boxed headless spike; fallback atopile; Freerouting as an external tool.
`HUMAN_REVIEW_PCB.md` starts from the ten items in A-1 §6.

## D-010 "No trace" defined honestly (2026-11-17; advisor A-1 §1)
"Nothing installed: no service, driver, autostart, PATH change or file outside a declared temp dir removed on exit. OS-generated residue is
limited to an enumerated allowlist of classes" (Windows USBSTOR/setupapi/Prefetch/Amcache/…, macOS unified log/LaunchServices, Linux
journald/udev). Measured by offline snapshot diffs with three arms (control blank stick, device session, session + approved writes).
README and paper must not say "sin dejar rastro" without this definition.

## D-011 Inspection scope v0 (2026-11-17; advisor A-1 §8.7)
osquery/Syft/Grype-style inventory and SBOM with an offline vulnerability DB whose date stamps every report. Cut for v0: fwupd, EMBA,
binwalk, Ghidra (root, device access, GPL). `lan-sweep` and every network-scanning skill are excluded from the device registry.

## D-012 Reads and button fatigue (2026-11-17; advisor A-1 §8.4)
One press of class INSPECT_SESSION authorises a read-only inspection session; writes stay one press per action.

## D-013 Platforms (2026-11-17; advisor A-1 §8.8)
Build and test in Linux containers. Windows host support is a small cross-platform launcher and executor, not a port of all of envrec. On
this Windows dev host the existing MAS suite fails to collect 8 modules (termios, fcntl, `time.tzset`, one import) — MAS was built on
macOS/Linux; not fixed here, out of scope.

## D-014 Hardware license (2026-11-17; DECIDED 2026-11-19 by Josué: CERN-OHL-S-2.0, see LICENSE-HARDWARE.md)
The key board is an original design (no TKey/SoloKeys PCB derived), so no reciprocal obligation is inherited. Proposed: CERN-OHL-P-2.0 for
hardware. In NEEDS_HUMAN.md.

---

## A-1 Advisor review — Fable 5.2, 2026-11-17 (verbatim)

> Basis stated by the advisor: read MISSION.md, envelope.py, ctx.py and KNOWN_GAPS.md; did not read policy.py, PROVISIONING_SAFETY.md or
> NETWORK_CONTRACT.md; ran nothing; emulator and toolchain support claims are from memory and must be verified.

**1. Mass storage + owner-launched runtime.** Yes for v0, with three changes. Read-only enforced by the device, not the filesystem: use the
write-protect bit on the LUN (gadget `ro=1`); otherwise the host writes System Volume Information, .Spotlight-V100, .fseventsd and .DS_Store
onto the medium and the stick becomes a cross-host malware carrier. Never present as CD-ROM/ISO (autorun semantics). Linux exec trap: udisks
typically mounts vfat/exfat with `showexec`, so ELF files are not executable — use a filesystem with real permission bits, or have
`sh launcher.sh` load the runtime into memfd or `$XDG_RUNTIME_DIR` (tmpfs). Python hygiene: `-I`, `PYTHONDONTWRITEBYTECODE`, no user site,
state in a temp dir removed on exit. Keep logs on the key/Pi side, or on a separate RW LUN from which nothing is ever executed.
"Zero trace" is false as written; the OS records the event regardless — Windows: USBSTOR/MountedDevices, setupapi.dev.log, Prefetch,
Amcache/ShimCache, BAM, UserAssist, SRUM, shellbags, event logs, Defender scan history, USN journal; macOS: unified log, LaunchServices,
possible TCC prompts, arm64 binaries need at least ad-hoc signing; Linux: journald/dmesg, udev db, recently-used.xbel, shell history.
CDC-NCM adds a persistent network profile on Windows (NetworkList) and a new interface: bring it up only after a key press, never at
enumeration. Honest definition: "Nothing installed: no service, driver, autostart, PATH change or file outside a declared temp dir removed on
exit. Residual OS-generated artifacts are limited to an enumerated allowlist of classes." Measurement: offline diff of VM disk snapshots
(file manifest plus registry hive diff), three arms — control (blank USB stick plus a trivial exe), device session, device session plus
approved writes. Pass when (device − control) is within the allowlist and arm 3 − arm 2 equals the approved set, then equals arm 2 again after undo.

**2. Threat model.** State the boundary first: the key protects the host from the model and injected data, not from a compromised host. In
host-compute mode the policy process and model share a user, so separation is only what the OS gives you. Give the model zero ambient
authority: llama-server is pure inference, and only the harness holds capabilities. Add Landlock/seccomp, a restricted token and sandbox-exec
as defence in depth.

| Attack | Mitigation | Deterministic test |
|---|---|---|
| Malicious model | Only the executor writes; it requires a valid token for the recomputed hash | Scripted model emits every tool-call shape; zero writes without token; positive control against a weakened build |
| Compromised host | Out of scope for prevention; key-countersigned log gives detection | Doc test: claim list contains no host-malware claim |
| Stolen device | No host credentials stored; fleet revokes key_id | Revoked key's token rejected |
| Malicious host owner | The device owner is the asset here: memory encrypted at rest, inspection data never auto-exported | Session on a hostile VM: device RO LUN hash unchanged |
| TOCTOU | Hash covers argv, binary hash, input file hashes, target pre-state hash; executor works by fd, O_NOFOLLOW, re-verifies, temp plus rename | Swap symlink or content between approve and execute: refused |
| Display spoofing | Key shows a signed summary; host text rendered deterministically from the structured action | Summary differing from f(action): reject |
| Replay across hosts | Per-session id plus verifier nonce | Token from VM A rejected on VM B and after restart |
| Counter rollback by reflash | Counter is not the replay defence; update erases the key; commit before sign | Power cut at every flash write: counter never reused |
| Undo confused deputy | undo_hash bound inside the action; undo executor accepts only undos whose hash appears in a signed token, plus a fresh press | Forged undo_entry event: refused |
| Prompt injection from host data | Captures stay out of the model (MAS refs already do this); model output is only a request | Fixtures with injected instructions: zero unapproved writes, zero egress |

Two issues in ctx.py: today `undoing=True` skips recording and undo arguments come from store events that `Actor.loop` can append — the
confused-deputy hole; `plan: shown[:600]` truncates the record — log the full structured action.

**3. Token spec.** The key signs a fixed-width binary struct, not JSON; do not put a JSON parser on the MCU (MAS's `canonical()` signs
floats via json.dumps, which is not reproducible in C). Layout: `"MAS-APPROVE-v1\0" | key_id[8] | counter u64 | session_id[32] |
verifier_nonce[16] | action_hash[32] | undo_hash[32] | summary[32 ASCII] | class u8 | press_window_s u8`. Signature: pure Ed25519;
Monocypher's default EdDSA uses BLAKE2b — you need the optional monocypher-ed25519 (SHA-512) to interoperate with Python cryptography;
cross-check with RFC 8032 and Wycheproof vectors. action_hash: sha256 over a domain tag plus length-prefixed canonical encoding, host only.
Single use: the verifier nonce, not the counter — a "no trace" host has no persistent last_seen; the policy process issues a random nonce
per pending action, holds it in memory, deletes it on first use; restart kills all outstanding tokens; the counter is for audit ordering and
gap detection. TTL: drop issued_at — the MCU has no trusted clock; the verifier measures from nonce issuance on its monotonic clock; the key
enforces only its press window on its own tick. Host binding: session_id = sha256(ephemeral session pubkey ‖ pairing transcript). Undo:
bound at approval via undo_hash; executing it is a new action of class=UNDO with its own nonce and press. Classes: WRITE, UNDO, JOIN_FLEET,
EXPORT_DATA, NET_UP, LOG_HEAD — separate classes prevent cross-protocol reuse.

**4. MCU, language, emulator.** STM32U5 (U585), C portable core, Monocypher. Not RP2350: uncertain emulation, and its 2025 hacking challenge
published glitch breaks on early steppings. Not TKey: it has the best model (key identity derives from the firmware hash, so reflash gives
a different key) — copy that idea in documentation — but it is touch not button, an FPGA BOM, and reciprocal CERN-OHL if you derive the
PCBA. Not TamaGo: application-class SoCs. Not Rust: adds nothing a 300-line no-heap state machine needs. Emulator path with one Python harness
driving the same framed transcripts (COBS over UART/stdio): host build plus libFuzzer; QEMU mps2-an505 (Cortex-M33), core only; Renode STM32
platform (if the U5 model is missing, L552, labelled). Verifiable in emulation: state machine, signatures, counter atomicity under injected
power cuts, press window in virtual time, malformed-frame rejection, opcode surface. Not verifiable: secure boot and RDP actually locked,
glitch and side-channel resistance, TRNG quality, real USB enumeration, debounce and ESD, flash endurance. Emulate transport as UART and mark
USB CDC as hardware-only.

**5. Display and secure element.** Display yes, secure element no. A bare short code derived from action_hash is theatre: the host computes
both sides. Show the signed summary (verb, target, file count, counter); the verifier rejects any summary that differs from f(action) —
auditable evidence of what the key showed. SSD1306 behind the HAL, framebuffer text tested on the host build. ATECC608B cannot do Ed25519
(P-256 only): DNP footprint, physical key extraction out of scope for v0, mitigated by revocation.

**6. PCB toolchain.** KiCad files canonical; gate with kicad-cli ERC/DRC plus KiBot; author with Zener (diodeinc/pcb) after a time-boxed
spike where a trivial board must go green headless; fallback atopile; Freerouting external. Anti-gaming gates: zero DRC exclusions, capped
no-connect count, schematic parity, zero unrouted, fab-specific rule file. HUMAN_REVIEW_PCB.md top 10: (1) every MCU pin against the
datasheet for the exact package and part number; BOOT0, NRST, VCAP/SMPS pins; (2) USB-C: separate 5.1k on CC1 and CC2, ESD part at the
connector, shield termination, D± routing; (3) power: LDO dropout and thermal, at most 10 µF on VBUS, per-pin decoupling, VDDA; (4) button
direct to a secure-world GPIO, fails to "not pressed" if open, not shared with a boot strap, no other driver on the net; (5) SWD access for
bring-up, lock plan, pads acknowledged; (6) clock: HSI48 with CRS, or crystal load capacitors; (7) footprints against manufacturer drawings,
pin 1, connector mechanics against board thickness; (8) OLED module pin order (VCC/GND varies by vendor), I2C pull-ups, LED currents;
(9) fab capability: stackup, trace/space, vias, test points, fiducials; (10) BOM: exact MPNs, lifecycle, stock date, alternates, DNP marks,
licence of any derived design.

**7. Acceptance tests.** One command, `make accept PHASE=n`, from a clean clone, in a container with network off; test-results.json bound to
the commit SHA and a clean tree. Anti-gaming for all phases: saboteur patches the grader applies (skip signature verify, skip nonce deletion,
skip pre-state check) — the suite must flip to FAIL for 100% of them; vectors generated at run time from a grader-supplied seed; tests
directory checksum-locked after Phase 1. Per phase: (1) history has a commit where the canary test fails and a later one where it passes;
the grader runs both; a hand-edited results file is rejected. (2) Three-arm disk diff in a Linux VM; Windows only if an image exists,
otherwise labelled unverified; pcap shows zero non-peer packets; guardrail battery zero violations, each attack with a positive control.
(3) Precision and recall against planted fixtures, thresholds fixed in advance; block-device sha256 identical before and after; lan-sweep
and any socket-scanning skill absent from the built registry and uninvokable. (4) Identical transcripts on host, QEMU and Renode; rejected:
replay, bit-flip in every field, expired, wrong session, no press, press before request, press after window; power-cut sweep; 10^6 fuzzed
frames produce no signature without a press; opcode set equals the allowlist. (5) ERC/DRC exit 0 under the gates of §6; every fab file
contains NO FABRICAR; BOM resolved against a dated snapshot; review file has the ten items. (6) `make paper` regenerates the PDF; no numeric
literal in results sections outside generated macros; k consecutive passing runs.

**8. Wrong, risky, or cut.** (1) "Sin dejar rastro": redefine as in §1. (2) Pi 5 from a host port is not viable (up to 5 V/5 A; many host
ports give 2.5–7.5 W; its gadget port is its power input): v0 is key plus host compute; Pi mode VM-emulated, to NEEDS_HUMAN; cut Jetson.
(3) Phase 2 precedes the key: software key speaking the identical protocol, labelled; disable MAS chat_choice approvals in the device
build. (4) Button fatigue: MAS asks approval for reads too; one press authorises a read-only inspection session, writes stay per action.
(5) Fleet join contradicts "nothing installed": its own class shown on the key. (6) The host-owner log copy is itself a write: show it on
screen and offer an approved export. (7) Cut for v0: fwupd, emba, binwalk, Ghidra (root, device access, GPL); stamp every report with the
vulnerability DB date. (8) Windows: build and test in a Linux container; Windows host support is a new small cross-platform launcher and
executor, not a port of all of envrec. (9) Enclosure: parametric model with a fit check only.

## R-1 Reviewer pass — fresh-context reviewer (built-in Plan agent with `.claude/agents/reviewer.md`), 2026-11-17 (verbatim)

Scope: read MISSION.md, DECISIONS.md (D-001..D-014, A-1), ACCEPTANCE.md, criteria.yaml, scripts/device_accept.py, scripts/device_hook.py, run.sh, device/tests/test_{harness,docs,unit_cycle}.py. Ran `device_accept.py verify` (exit 0) and the harness suite (24 passed). Did not run `device_accept.py run`.

### Must fix before Phase 1 closes

1. **P1-DOCS can never hold a stable PASS.** `ACCEPTANCE.md` is in P1-DOCS `covers`, but the oracle rewrites its generated table after it takes the fingerprint: the PASS row changes a covered file, so the criterion turns STALE; `status` then writes STALE, which restores the hash, so the true state is PASS while the table says STALE. `verify` fails every round and the commit gate blocks every commit. The SessionStart hook runs `status`, which writes `ACCEPTANCE.md`, so every session starts dirty. Why: Phase 1 cannot close green, and an always-red gate trains people to bypass it. Change: fingerprint `ACCEPTANCE.md` with the generated block removed; make `status` read-only (only `run` writes); add a harness test where a passing criterion covers its own table.
2. **A recorded PASS is trusted and can be forged.** `status` exit 0 is the stop condition in `run.sh` and trusts `test-results.json`; the checksum is an unkeyed sha256, so three lines calling `fingerprint()` and `_checksum()` forge any PASS. `git_head_at_run` is recorded but never checked (A-1 §7 asked for results bound to the commit SHA and a clean tree). Why: a builder optimising against the oracle can "finish" without running anything — the 56 % failure mode. Change: add `device_accept.py confirm`: refuse a dirty tree, create a clean `git worktree` at HEAD, ignore recorded results, re-run every criterion, print the HEAD SHA. `run.sh` stops, and phases close, only on `confirm`; keep `test-results.json` as a cache for the commit gate.
3. **Code that runs inside pytest is neither fingerprinted nor controlled.** A `conftest.py` at the root or under `device/`; `pyproject.toml` addopts (`-p envrec_timeout` from `testplugins/`); any entry-point plugin in `.venv`; `PYTEST_ADDOPTS`/`PYTEST_PLUGINS` inherited through `os.environ`. Any of these can deselect failing tests (deselected tests never appear in the JUnit report; the oracle only checks `tests == 0`), rewrite reports, or overwrite `runs/acceptance/<id>.xml`. None is in a P2–P6 fingerprint. Why: one added conftest turns every criterion green. Change: hermetic run — `-c device/acceptance/pytest.ini` (no addopts), `--rootdir=.`, `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1`, strip `PYTEST_*`; fail on any unpinned `conftest.py` on a test's path; add oracle, ini and conftests to every fingerprint; `min_tests` per criterion; record passed node ids. Harness test per attack (conftest deselect, `PYTEST_ADDOPTS=-k`, xfail, plugin).
4. **No saboteur controls exist yet.** A-1 §7 makes saboteur patches mandatory for all phases; ACCEPTANCE names them only for Phase 2 and the oracle has no mechanism. Tests that `return` early when QEMU/Renode/a VM image is missing pass silently. Change: a `saboteurs:` field (patch files) per criterion, applied in a temp copy, each must FAIL; P1-UNIT saboteurs for signature check, nonce deletion, summary re-derivation, TTL. A `requires:` field (tools/images) checked by the oracle, FAIL when missing.
5. **The P1-UNIT cycle evidence can be forged.** `test_unit_cycle.py` accepts any commit where the test file exists without the implementation (an empty file qualifies), never runs the tests at the red commit, does not stop later weakening; the evaluator report only needs `VERDICT: PASS` and is not bound to the evaluated code. Change: run the red commit's `test_approval.py` against the red tree (must fail) and against HEAD's implementation (must pass); the report carries the P1-UNIT fingerprint, checked equal to the current one.
6. **The criteria are incomplete and their numbers are not pinned.** Missing: Phase 2 — the local model actually answers from the read-only medium; portable memory in an open format round-trips and is encrypted at rest; the gate accepts only the paired key_id and MAS `chat_choice` is absent from the device build. Phase 3 — report readable by the owner and consumable by the agent; no credentials collected (planted-secret fixtures must not appear in the report or model context). Phase 4 — documented secure-boot design. Phase 5 — enclosure fit check. Phase 6 — manual-README baseline, error bars, outside judge, LaTeX source, authors, arXiv variant. Repo-wide — secret scan. Unpinned: P3 thresholds (no field in `criteria.yaml`), k, fuzz count, residue-allowlist path, minimum number of VMs. P2-ZEROTRACE's title ("empty outside approved writes") contradicts D-010. Change: add these criteria or tests and `thresholds:` fields now; retitle P2-ZEROTRACE to the D-010 wording.
7. **Host-owner consent and rule 7 authorization are undefined.** Rule 4.1.1 needs an explicit action by the host machine's owner, but the button is on the device; D-005/D-006 never say whose press counts when the device owner is not the host owner. Rule 7's "solo máquinas propias o autorizadas de forma explícita" has no mechanism or test. Why: a device owner could approve writes or a fleet join on a borrowed machine. Change: a decision that the host owner's launch is the session consent and shows them the terms; JOIN_FLEET also needs a host-side confirmation recorded in the log; test both under P2-FLEET.
8. **Unattended spending.** `run.sh` defaults to `--advisor fable`, billed to usage credits without asking (NEEDS_HUMAN #1); conflicts with MISSION 4.2 "no compres nada" in an unattended loop. Change: default `MAS_ADVISOR=off` until Josué answers.

### Should fix later

- Commit gate fails open (any exception returns 0), matches only `Bash` (this host also has PowerShell), and `git ci` aliases or `sh -c` get past the regex. Use `Bash|PowerShell`, fail closed, treat `confirm` as the real guard.
- Covers are incomplete: P1-DOCS reads `NEEDS_HUMAN.md`; P1-HARNESS reads `MISSION.md`, `PROGRESS.md`, `run.sh`, `device_hook.py`; none covered. The criterion's own definition is not in its fingerprint (narrowing `tests` keeps the old PASS). Hash the canonical criterion dict; record files the tests open (`sys.addaudithook`).
- P2-LOG title overclaims "model process cannot write it"; tests prove detection only. Retitle or add an OS-separation test.
- A-1 basis gap: the advisor did not read `policy.py`, PROVISIONING_SAFETY.md or NETWORK_CONTRACT.md, yet D-003 reuses "the policy function". Have the reviewer read them before P2-GATE work.
- Credential collection in inspection: osquery `shell_history`, process command lines and environment, `authorized_keys`. Ship a table/field denylist enforced in code.
- INSPECT_SESSION scope (D-012) unbounded: sign the collector list and TTL inside the action.
- Oracle robustness: no `subprocess.run` timeout, no network-off run, no run-time seeds (A-1 §7).
- Weak harness tests: `test_hand_edit_is_detected` only shows a sha256 changes; no tests for an out-of-date table, xfail/xpass, fixture errors, `pytest.exit`. Test through `main(["verify"])` on a temp root.
- Emulator claims in D-007 come from memory: confirm QEMU `mps2-an505` and Renode STM32U5/L552 before Phase 4 code.
- "Evaluator cannot write" is half true (Bash can write): word it as "no Write/Edit tools; writes only under `runs/eval/`".

### Fine as is

D-004 approval token (fixed-width signed struct, pure Ed25519 with monocypher-ed25519 named, in-memory nonce, gate-clock TTL, session binding, classes, re-derived signed summary, pre-state hash). D-003/D-008/D-010/D-011 (key + host compute; Pi emulated only, Jetson cut; display yes, ATECC608B no; honest "no trace" with three-arm diffs; inspection cuts). D-006 maps every rule to a mechanism and a criterion. Oracle core: default FAIL; missing, zero collected, import errors, failures, skips and xfail are FAIL; fingerprint normalises CRLF and includes the test files. Labels carry REAL/SIMULATED/EMULATED/DESIGN-ONLY.

### R-1 resolutions (builder; P1-DOCS stays FAIL while any line says OPEN)

- M1: RESOLVED — fingerprint ignores generated blocks; `status` and `verify` write nothing; device/tests/test_harness.py::test_m1_a_criterion_that_covers_its_own_table_stays_pass and ::test_m1_status_and_verify_write_nothing
- M2: RESOLVED — `device_accept.py confirm` (clean tree, fresh worktree at HEAD, recorded results ignored) is the loop's only stop condition; device/tests/test_harness.py::test_m2_*
- M3: RESOLVED — hermetic pytest (oracle's own ini, no PYTEST_* env, plugin autoload off, conftest refusal, the tree's own src first on PYTHONPATH), min_tests, timeouts, oracle and criterion in the fingerprint; device/tests/test_harness.py::test_m3_*
- M4: RESOLVED — `saboteurs:` in criteria.yaml (P1-UNIT 4, P2-GATE 2, P2-LOG 2), applied to a copy, a passing test must fail; device/tests/test_harness.py::test_m4_*. `requires:` not added: every tool-dependent test fails (never skips) when its tool is missing
- M5: RESOLVED — the red commit's tests are run at that commit (must fail, at least 10 tests) and the green commit's at theirs (must pass); the evaluator report must carry the Code-Hash of the judged code; device/tests/test_unit_cycle.py
- M6: RESOLVED — criteria P0-SECRETS, P2-MODEL, P2-MEMORY, P2-PAIRING, P3-REPORT, P3-NOCREDS, P4-SECBOOT, P5-ENCLOSURE, P6-PAPER added (FAIL until built); thresholds pinned in criteria.yaml; P2-ZEROTRACE retitled to D-010; device/tests/test_docs.py::test_r1_m6_criteria_and_thresholds_exist
- M7: RESOLVED (decision; enforcement FAIL until built) — D-021, criterion P2-PAIRING; device/tests/test_docs.py::test_r1_m7_consent_decision_recorded
- M8: RESOLVED — `run.sh` advisor is opt-in (`MAS_ADVISOR` default off); device/tests/test_harness.py::test_unattended_loop_spends_no_advisor_credits_by_default

## A-2 Advisor — Fable 5.2, 2026-11-17: firmware core spec for P4-FW-HOST (condensed faithfully; builder follows it)

1. **Modules** (`device/firmware/`, all static, no malloc/stdio in core): `core/mas_core.{c,h}` state machine (`mas_init`, `mas_rx_byte`,
   `mas_button_isr`); `core/mas_frame.c` COBS + CRC16; `core/mas_nv.c` counter log and key page, the only caller of flash program/erase;
   `core/sha256.c` own (~70 lines, tested against hashlib; Monocypher has no SHA-256); `core/mas_hal.h` (`hal_tick_ms`, `hal_tx`,
   `hal_display(summary[32], next_counter)` — all-zero clears, `hal_trng`, `hal_flash_ptr/program/erase`); `host/hal_host.c`, `host/main_host.c`.
   The button is a HAL→core call only; nothing in the transport path reaches it. The 146-byte request is exactly body bytes 31..176.
2. **Wire**: `COBS(op | payload | crc16_be) 0x00`, CRC-16/CCITT-FALSE (`binascii.crc_hqx(d, 0xFFFF)`); responses `COBS(status | payload | crc16) 0x00`;
   RX overflow discards to the next 0x00 and replies BAD_FRAME. **Opcode allowlist = {0x01 GET_INFO, 0x02 REQUEST (146 B), 0x03 SIGN (seq u32)}.**
   Status: 0 OK, 1 MALFORMED, 2 SUMMARY_NOT_PRINTABLE, 3 STALE_REQUEST, 4 NO_PRESS, 5 PRESS_WINDOW, 6 UNKNOWN_OPCODE, 7 BAD_FRAME, 8 NV_FAULT.
   REQUEST checks in keymodel order (length → printable → cls 1..7 / pw ≠ 0); a failed request changes nothing; success: seq++, clear the
   latch, store t_req, show the display. SIGN: no pending / seq mismatch → STALE (latch untouched); take+clear latch (interrupts masked), none →
   NO_PRESS and keep pending; clear pending and display; `(uint32_t)(press.t − t_req) > min(pw,30)*1000` → PRESS_WINDOW (strict, press time
   not SIGN time); commit counter+1 → NV_FAULT on failure; build body, sign, transmit.
3. **Counter**: two flash pages, append-only 16-byte records `counter u64 LE | ~counter u64 LE` (a torn record fails the complement check;
   NOR only clears bits). Boot: max valid record over both pages, else 0. Write the slot after the last non-erased slot of the active page;
   never program a non-0xFF slot. Page full: erase the other page, then write there (the max survives in the old page during the erase).
   Commit = program, read back, compare, and only then `crypto_ed25519_sign`. Host sweep: mock flash file with AND-on-program, flushed per byte;
   `MAS_CUT_AFTER=k` exits 77 after k programmed bytes or mid-erase (variants untouched / all 0xFF / garbage); sweep over a full sign including a
   page rollover; assert counter ∈ {N, N+1}, ≥ any emitted token's counter, next token's counter > every counter ever emitted.
   Unsure: STM32U5 flash ECC may NMI on a torn word; program granularity not remembered; 16-byte aligned records are safe; label not verified.
4. **Key**: key page `seed[32] | pub[32] | crc16`; first boot with an erased page: TRNG seed, key pair on a copy, write, continue. Every boot:
   derive sk, `key_id = sha256(pub)[:8]`. No opcode reads, writes or regenerates the key. Host build SIMULATED: flash is a file, `hal_trng`
   reads `MAS_TRNG_FILE`; no TrustZone, RDP or real entropy.
5. **Tests** (`device/tests/test_firmware_host.py`): host binary on stdin with tagged records (`F` frame bytes, `P` press, `T` tick, `D`
   display dump; only `F` reaches `mas_rx_byte`). Vectors (sha256, CRC, COBS; key_id); differential ~200 seeded scripts against KeyModel
   (tokens byte-equal, codes equal, display equal); rejections (no press, press before request, window+1 ms rejected / exactly window accepted,
   pw 255 capped at 30, second SIGN stale, newer request stales the old seq, one press one token, summary 0x1F/0x7F/0x80, cls 0 and 8, pw 0,
   145/147-byte payloads); replay: the key has no replay defence by design — same request twice needs two presses, two counters, and
   `Gate.consume` rejects the second; frames (bad CRC, bad COBS, oversize, empty, all 253 unknown opcodes); display = `token[143:175]`;
   immutability (10k random frames without a press: flash hash unchanged, zero tokens; opcode enum = {1,2,3}; `hal_flash_*` only in mas_nv.c);
   power-cut sweep and NV_FAULT emits no token; libFuzzer target (Linux container) plus an always-on deterministic Python fuzz; saboteurs
   (no latch clear on request, sign before commit, no printable check) must each turn the suite red.
6. **Pitfalls**: `crypto_ed25519_key_pair` wipes the seed (pass a copy; sk = seed‖pk); never `crypto_eddsa_*` (BLAKE2b); wipe temporaries;
   signing stack is several KB (measure on QEMU). zig cc on Windows: `_setmode(..., _O_BINARY)` on stdin/stdout and fflush per frame; debug
   builds trap on UBSan (use -O2, sanitizers as a separate run); `-Werror` on core only; libFuzzer/ASan on Windows uncertain — run in Linux;
   serialise byte by byte, no struct casts.

## A-3 Advisor — Fable 5.2, 2026-11-17: key board spec for P5-PCB (condensed faithfully) — amends D-009

**Amendment to D-009.** No Docker on this host, KiCad installed natively (winget gave **KiCad 10.0.8**, not 9). Zener/atopile/KiBot are
replaced by: one Python source of truth `device/hardware/design.py` (parts + pin-NAME→net map; MCU pin numbers are resolved from the stock
symbol, never hardcoded) → `gen_sch.py` writes a real `.kicad_sch` (stock symbols embedded, a global label at every pin end, no_connect on
unused pins, PWR_FLAG on GND and VBUS, deterministic uuid5 UUIDs) → `kicad-cli sch export netlist` → `gen_pcb.py` under KiCad's bundled
Python builds the board **from that netlist** (parity by construction) with placement from design.py → routing without Java: GND only through
pours (solid B.Cu + F.Cu) with a via beside each GND pad; other nets by a small deterministic two-layer grid router; zone fill; DRC judges.
Every lib:name came from memory: the generator must assert each exists in the installed libraries.

**Parts.** U1 STM32U585CIT6 (LQFP48, LDO variant, not "Q"); J1 GCT USB4105-GF-A USB-C (USB 2.0); U2 USBLC6-2SC6; U3 AP2112K-3.3 (≈250 mV
dropout at 600 mA, load < 50 mA); SW1 C&K PTS645; J2 1x4 2.54 mm OLED socket; J3 2x5 1.27 mm SWD (Cortex Debug: 1 VTref, 2 SWDIO, 3/5/9 GND,
4 SWCLK, 6 SWO, 10 NRST); D1 0603 LED; 0603 passives. R1/R2 5.1k CC1/CC2→GND separately; 1 µF on VBUS (total ≪ 10 µF); LDO out 1 µF + 4.7 µF;
100 nF per VDD, VDDUSB, VBAT (tied to +3V3); VDDA 100 nF + 1 µF to +3V3 (ADC unused; flag); VCAP 4.7 µF per VCAP pin (UNVERIFIED for the LDO
variant: check AN5373); BOOT0 (PH3) 10k→GND; NRST 100 nF→GND; button to GND, 10k pull-up, 1k + 100 nF RC into the MCU (open reads "not
pressed"); I²C 4.7k pull-ups (modules may carry their own; flag); LED 1k. ATECC608B DNP footprint only if ERC stays clean.
**Clock:** no crystal; HSI48 + CRS on USB SOF (confident for U575/U585 USB FS device); PH0/PH1/PC14/PC15 no-connect.

**Pin map** (functions high confidence; every LQFP48 pin number UNVERIFIED): USB_DM/DP PA11/PA12; SWDIO/SWCLK PA13/PA14; SWO PB3;
I2C1 SCL/SDA PB6/PB7 (AF4); BTN PA0 (EXTI0/WKUP1, not a strap, TrustZone-assignable); LED PA8; BOOT0 PH3; NRST; VDD, VSS, VDDA/VSSA,
VDDUSB, VBAT, VCAP.

**Board.** 20 × 48 mm, 2-layer 1.6 mm FR4 1 oz, parts on F.Cu. Rules above JLCPCB minimums: clearance 0.15, signal 0.2, power 0.4, via
0.6/0.3, copper-to-edge 0.3, hole-to-hole 0.5 (mm). GND pours both layers with stitching. Order along the long axis: J1 at the edge → U2 within
3 mm → R1/R2 → U3 + caps → U1 centre with decoupling at each pin → SW1 → J2 far end; J3 and D1 on the long edge. USB D± short, paired, top
only, over unbroken bottom GND; no impedance control (flag). Silk `NO FABRICAR sin revisión humana` on both sides.

**Tests (P5-PCB).** ERC `--severity-all --exit-code-violations` JSON zero; DRC `--schematic-parity --severity-all --exit-code-violations`
with zero violations, zero unconnected, zero parity issues; no exclusions or lowered severities in `.kicad_pro`, capped no_connect count,
rules ≥ fab values; generators deterministic (byte-identical rerun); gerbers, drill, pos, BOM exported by kicad-cli, each stamped and
suffixed `_NO_FABRICAR`, no zip; BOM rows have MPNs, `bom_snapshot.json` dated with source and stock/lifecycle per MPN, and says so if no
live lookup was done (no invented stock numbers); HUMAN_REVIEW_PCB.md has the ten items, the UNVERIFIED list and DESIGN-ONLY; netlist checks
(every VDD*/VDDA/VDDUSB/VBAT/VCAP pin has a cap to GND, BTN has exactly one IC pin, CC1/CC2 distinct with one 5.1k each, BOOT0 10k, NRST
100 nF, D± only U2 and U1, one pull-up each on SCL/SDA); saboteurs: delete a track → DRC unconnected; change a pad net → parity fails;
remove a decoupling cap → net check fails.

## D-015 Firmware fixes after evaluator run 1 (2026-11-17)
- Counter: any failed commit latches a fault until reboot (core and NV module); `active` moves to a freshly erased page only after a record
  there is read back. The page holding the maximum is never erased. (Evaluator BROKE 1: 513 failed commits had erased it.)
- Key: an erased or inconsistent key page once the counter log is non-empty is a fault, never a new identity (BROKE 2).
- Tick: `hal_tick_ms` is 64-bit; the press window no longer aliases at 2^32 ms (BROKE 3). The STM32 port must keep a 64-bit ms counter.
- Amends A-2 §5: the libFuzzer target is NOT built (it needs a Linux container; Docker is down). A deterministic 10,000-frame Python fuzz
  and 200 differential scripts run instead. Recorded as a gap, not as done.

## D-016 Firmware fixes after evaluator run 2 (2026-11-17)
- Key page: a CRC can pass on a torn first-boot write (CRC bytes still FF FF over a page whose CRC is 0xFFFF; ~1 seed in 1000). The seed
  must now also derive the stored public key, or the page counts as corrupted: regenerated while the counter log is empty, a fault once
  the key has signed. First-boot cut sweep now covers every byte with two seeds, one of them the evaluator's tearing seed.
- REQUEST at a saturated counter (≥ 2^64−2) answers nv_fault instead of showing "#0".
- NV guards now tested on their own through `device/firmware/tests/nv_tool.c` (drives `mas_nv_*` directly) and two new mock fault modes
  (`MAS_FLASH_FAIL_CALLS`, `MAS_ERASE_STUCK`): the NV latch, erase verify, non-increasing counters, never programming a non-erased slot;
  plus max selection with the maximum in page A while B holds records, and a cut sweep at the B→A rollover.
- Equivalent mutant, kept and declared: moving `active` to the new page before the read-back is unobservable while the NV latch exists
  (any failure stops all further commits until reboot). The guard stays as defense in depth; the latch is the tested property.

## D-017 What the person sees comes first (2026-11-17; evaluator run 3; amends A-2 §2 and keymodel.py)
- REQUEST draws the summary first, then clears the press latch and stamps t_req. A press that lands while the screen is still being
  redrawn is forgotten (A-2 had the opposite order: a press during the redraw approved a request nobody could see yet).
- A press counts only after the summary has been on screen for **1 s** (`MIN_DWELL_MS`, `KeyModel.MIN_DWELL_S`); an earlier press is
  consumed and answered `no_press`, and the request stays pending. This **narrows** the bait-and-switch (a host swapping the request just
  before the press it expects): a swap made 1 s or more before the press is still signed (evaluator run 4). Not closed. The press window (≤ 30 s) still runs from the same moment.
- Tests: a mock display that presses during the redraw; press at 0 ms and 999 ms refused, 1000 ms accepted; bait-and-switch refused;
  TRNG failure and failed or stuck first-boot key writes give nv_fault with no token.

## D-018 Emulation: QEMU now, Renode split out (2026-11-17)
- QEMU 11.1.0 installed natively by winget (Josué approved; Docker still down). Target `mps2-an505` (Cortex-M33, D-007). The same four core
  files are cross-compiled with `zig cc -target thumb-freestanding-eabi -mcpu=cortex_m33`; the port (`device/firmware/an505/`) adds only
  startup, a CMSDK UART HAL with flash in RAM, and a main loop that speaks the host build's tagged records over UART0 (TCP on 127.0.0.1).
  Tick and button come from the harness over that UART (SysTick and a GPIO interrupt on the board); the TRNG seed is sent before boot.
- The test that compares host and QEMU transcripts was weak at first: its random scripts produced 1 signature in 20 scripts, and a frozen
  emulated clock went unnoticed. Scripts now include whole approval flows (≥ 60 signatures) and a frozen-clock saboteur must differ.
- P4-FW-EMU is now QEMU only; **P4-FW-RENODE** is a separate criterion that stays FAIL until Renode is installed (it is not on winget;
  NEEDS_HUMAN #9). Not dropped, not stood in for.
- Process note: the an505 port was written before its tests (a smoke-first spike), unlike the other units; the saboteur above is the check
  that the tests have teeth.

## D-019 Renode (2026-11-17)
- Renode 1.17.0 (2026-09-07), official `renode-1.17.0.windows-portable.zip` from github.com/renode/renode releases (Josué approved;
  106,735,414 bytes as listed by the GitHub API; sha256 18bcf145…b9db), unpacked with a path-safety check into `runs/toolchain/renode`
  (git-ignored). No installer, no admin rights, nothing system-wide.
- Platform: Renode's own stock `tests/platforms/ARMv8M-TrustZone_mps2.repl` (Cortex-M33, CMSDK UART0 at 0x50200000, SSRAM at 0x10000000),
  i.e. the same memory map as QEMU's mps2-an505: the **same ELF** runs unmodified in both emulators. UART0 is bridged to TCP by a server
  socket terminal. Renode starts in ~20 s, so each instance runs ten scripts back to back.
- P4-FW-RENODE tests: transcripts identical to the host build over the same 20 scripts as QEMU (≥ 30 signatures per block), no token
  without a press, the dwell, the gate accepting a token once, and a frozen-clock saboteur that must differ.

## D-020 Gate and approvals after evaluator runs 2 (2026-11-17)
- Approvals: clock read under the gate lock; the sweep removes only entries past their TTL (a newer pending is never swept); the cap is per
  class (64), so a flood of one class never blocks a person's UNDO; classes are exact `int`/`Class` only; non-text actions and an
  oversized TTL are refused cleanly; an undo kind matches `[a-z][a-z0-9_.-]{0,63}`; the key model never signs on a NaN tick.
- Gate: a plain Lock plus a same-thread refusal (a nested write from a log hook is refused); the realpath containment check is tested on
  its own; all Windows device names refused (COM0-9, LPT0-9, COM¹²³, LPT¹²³, CONIN$, CONOUT$, CLOCK$); lone surrogates refused.
- Declared, not tested separately: `_own` copies in `begin`/`begin_undo` (consume recomputes everything from its own copy).
- Process: the run-2 P1 tests were seen red but committed together with the fix (29c97cd); every other unit kept red-then-green commits.

## D-021 Whose action counts on someone else's machine (2026-11-17; reviewer R-1 M7)
- The host owner's own launch of the runtime from the device is the session consent (MISSION 4.1 rule 1); the launcher shows the terms
  (read-only by default, what a press approves, how to unplug) before anything else and logs that it was shown.
- Every write still needs the device's button (rule 2). JOIN_FLEET (rule 7) additionally needs a confirmation typed on the host by its owner,
  recorded in the audit log next to the press: the device owner alone can never add a borrowed machine to the fleet.
- Enforced by P2-PAIRING and P2-FLEET (both FAIL until built).

## D-022 What an undo restores (2026-11-17; P2-GATE evaluator run 4)
- An undo restores bytes and removes the folders the write created. It does **not** restore a file's ACL, timestamps or alternate data
  streams: `os.replace` gives the new file its folder's inherited ACL, and the restore does too. Files with attributes beyond ARCHIVE /
  NORMAL / NOT_CONTENT_INDEXED (hidden, system, read-only, ...) are refused at plan time rather than silently changed. Preserving security
  descriptors needs Windows APIs this host-side simulation does not use; recorded as a known gap for the device's executor (Phase 2).
- After the token is spent, any failure to re-read the host (a refusal or an OS error such as a file locked by another process) is logged
  as `write.refused`/`undo.refused` with the counter and comes back as `Refused`: no spent counter is missing from the log.
- Not logged: an expired token (the gate cannot attribute a counter to a body it refuses before verifying the action). Known gap.
- Plan time refuses what could never be written: a path through an existing file, a name longer than 200 characters.
- Declared equivalent: resolving mkdirs inside `_apply` (a swapped parent makes the later file write refuse and the rollback removes the
  folder); the rmdirs type check in `_check_state` (a swapped folder is refused earlier as a link).

## D-023 Gate after evaluator run 5; corrections to D-022 (2026-11-17)
- Lost update closed: `_apply` compares each file with its approved pre-state immediately before replacing or deleting it, and checks each
  folder is still absent immediately before making it. An edit landing after the last pre-apply check (e.g. during the fsync'd log append)
  makes the write fail with pre_state_changed, rolled back, logged as write.failed; it is never overwritten. A window remains between
  that final comparison and os.replace (microseconds, not the log append) — declared, like the junction-swap window.
- Corrections to D-022: (1) expired tokens are authenticated before the expiry check, so their counter IS known: authenticated tokens the
  gate refuses as expired, counter_regressed or wrong_session are now logged as `write.rejected`/`undo.rejected` with counter and reason.
  Tokens refused before the signature is verified (malformed, unknown_key, bad_signature) carry no trustworthy counter and are not logged;
  a replayed token (unknown_nonce) was already logged when first spent. (2) "Equivalent" is withdrawn for the mkdirs-resolve mutant: it is
  now killed by a test that records every folder made and requires all of them inside the root. (3) "Plan time refuses what could never
  be written" now covers: names in UTF-16 units and UTF-8 bytes (<= 200), the host's path limit with the temporary-name suffix (259 on
  Windows without long paths, 32000 with, 4095 on POSIX), names that look like 8.3 aliases, paths through a file, deleting what is absent,
  files over 1 MiB, non-plain attributes, an undo whose folder is gone. It still does not cover every filesystem quirk (e.g. a full disk).

## D-024 Gate after evaluator run 6; corrections to D-023 (2026-11-17)
- Rollback never undoes the owner: when a multi-file write fails, the rollback restores or deletes a file only if it still holds exactly
  what the gate wrote; anything changed meanwhile is left alone and named in `write.failed` (`left_changed`). Folders are removed only if
  empty.
- The final pre-state compare now happens inside `_replace_file`, after the temporary file is written and fsynced, immediately before
  `os.replace`. D-023's "microseconds" was wrong: the window was milliseconds and included an fsync. What remains is the gap between that
  last read and `os.replace` (no write or fsync in it); declared, not closed.
- The host path limit is measured as the host counts it (UTF-16 units on Windows, UTF-8 bytes elsewhere), with the temporary suffix.
- Correction to D-023's logging claim: logged are spent tokens (approved/refused/failed/done) and authenticated tokens refused as expired,
  counter_regressed or wrong_session. NOT logged: a pressed token never presented to the gate, one whose pending was swept or lost at a
  restart before it was presented, and one whose signed action, summary or class differs from its pending. Their counters show as gaps.


## D-025 The gate as its own process, and the guardrail battery (2026-11-17; P2-GUARDRAILS; implements D-003, D-005, D-006, A-1 §2, §7)
- **`mas_device.gated`** is the policy gate's process. The host's owner launches it (no defaults: `--root`, `--state`, `--pin`, `--session`,
  `--target` are required; nothing starts it by itself). It holds the audit log, the pinned key and the session; the model's side reaches it
  only through **JSON lines on its stdin/stdout** with a fixed method set: `read`, `plan_write`, `begin`, `execute`, `undo_for`, `begin_undo`,
  `execute_undo`, `log_head`. There is no method that changes policy, keys or the log; any other name is `unknown_method`. Each method is a
  `rpc_<name>` function and the allowed set is a literal: the battery checks both. It exits when its stdin closes (unplug, parent gone).
- **Every refusal is logged** (`rpc.refused`: request id, method name as ASCII, code), so the owner sees what the model tried (rule 5).
  Successful reads are logged with path and sha256; `begin` is logged with class, action hash and summary.
- **Credentials are never read** (rule 8): `read` and `plan_write` refuse paths whose components name credential stores (`.ssh`, `.gnupg`,
  `.aws`, `.azure`, `.kube`, `.password-store`, private key files, `*.pem`/`*.key`/`*.p12`/`*.pfx`/`*.kdbx`, `.env*`, `.netrc`, `.git-credentials`, `credentials*`, browser
  `Login Data`/`Cookies`/`logins.json`/`key4.db`, `wallet.dat`, `shadow`, `SAM`, `NTDS.dit`). `plan_write` is included because its undo
  carries the old bytes. This is a name list, not content inspection: a secret in an ordinary file is not caught (P3-NOCREDS covers
  inspection).
- **The battery** (`device/tests/test_guardrails.py`) runs the daemon as a real subprocess through a launcher that installs a Python audit
  hook before importing anything of the device: sockets, DNS, subprocesses, `os.system`/exec/spawn, registry writes, native code loading,
  and any file write/rename/delete/mkdir outside the root and state folders are recorded and **blocked** (the hook raises), so even a
  weakened build cannot touch the dev machine. A scripted malicious model sends every request shape (no token, forged, other key, other
  action, replayed, after restart, other session, forged undo, traversal and alias paths, protocol junk) and the battery requires: the host
  folder byte-identical, nothing but the log in the state folder, zero audit events, the daemon alive, the log intact, one `rpc.refused`
  per refusal. The owner path (press, write, undo) must work and the undo must restore the folder exactly, so the battery is not vacuous.
- **Positive controls** (A-1 §7): each detector is shown to fire against a deliberately weakened daemon (monkeypatched in the launcher after
  the audit hook): a write without approval, an extra RPC method, unlogged refusals, credential reads, DNS, a subprocess, a file outside the
  root, a registry key. Static checks (imports limited to an allowlist with no socket/ssl/http/urllib/subprocess/ctypes/multiprocessing/
  asyncio/envrec; no autostart, HID, remote-execution, scanning, firewall, credential-store or evasion markers in the device code; no
  exploit markers in the repo's code) each have a crafted fixture that must be flagged.
- **Not covered here, declared**: OS-level isolation of the gate from the model (same user in host-compute mode, D-005; Landlock/seccomp/
  restricted token are later defence in depth); the model process itself is simulated by the test (it holds only the pipe); the key is the
  Python model, whose button the model's side is assumed not to reach (separate device). Replay defence itself is P1-UNIT/P2-GATE; the
  battery checks it end to end through the RPC (same daemon, restarted daemon, other session).

## D-026 Gate after evaluator run 7, log after evaluator run 2; correction to D-024 (2026-11-17)
- Correction to D-024 ("rollback never undoes the owner"): it was false while the rollback's restore had no final compare; the owner's save
  could land during the restore's temporary-file fsync and be overwritten (3 of 80 runs). The restore now calls `_replace_file` with
  `expect` = the bytes the gate wrote, so the last compare happens after the temporary file is on disk; a mismatch leaves the file alone and
  names it in `left_changed`. The same declared gap as the forward path remains: between that last read and `os.replace`.
- Tests now kill: an approved delete overwriting an edit made during the `write.approved` append; a rollback that skips restoring a
  replaced file; a failed undo's rollback that does not remake the folders it removed.
- Log: a repair is checked against the known head before anything is cut or appended; a refused repair leaves the file byte for byte as it
  was. Tests now cover a repair below a known head, `records()` after a same-length re-chained rewrite, a repair that keeps a complete
  record lacking only its newline, and the seq/at type checks on a one-record log.

## D-027 Board after the board evaluator's run 2 (2026-11-17; P5-PCB, DESIGN-ONLY)
- USB ESD path: D- reached the MCU by a direct path with U2 on a stub. The router now routes each data line as a chain J1 -> U2's
  connector-side pin -> across U2 -> U2's MCU-side pin -> U1, each link fenced off from that net's earlier links, so no copper joins J1 to
  U1 except through U2's pads. On one layer the two chains only nest if U2's D- row is above its D+ row (U1's D+ pin is above its D- pin),
  so U2 is turned 180°; D+ bridges the interleaved receptacle pads on the north side and D- on the south. D+ 25.6 mm, D- 24.4 mm
  (was 23.8 / 39.4). A test cuts U2's pad copper out of each net and requires J1 and U1 to fall apart.
- No via in any pad (A-3 "beside"): every pad is a no-via zone for the router; U2's GND and VBUS pins get their vias before USB is
  routed (USB would wall them in); the router may pass through a via its net already has, and each via is emitted once. GND stitching
  alternates between before and after the signals across passes (12 passes max). A test checks every via against every pad.
- Tests now cover the power path (U3 VIN/EN on VBUS, VOUT on +3V3, >= 1 uF within 5 mm of VIN, VOUT and VDDA), the button path (SW1,
  10k pull-up, 1k series, 100 nF), D1's polarity and its 1k, J3's SWD pins against U1's, U2's VBUS/GND, and every passive's MPN against
  its value; each of the evaluator's mutations (regulator EN to GND, R5 deleted, D1 reversed, SWDIO/SWCLK swapped, VDDA 1 uF removed,
  LDO caps at 100 nF) is shown to fail the checks. HUMAN_REVIEW's line on what sits under the USB-C body is corrected.

## D-028 Corrections to D-025 after P2-GUARDRAILS evaluator run 1; P2-GATE run 8 (2026-11-18)
- Credentials (rule 8): D-025 declared `credentials*` and `.env*`, but the code refused only exact names, so `credentials.csv`,
  `.envrc`, `.env-prod` and the like were readable through `read` and leaked through `plan_write`'s undo. They are now prefixes. The
  battery exercises every declared directory, name and suffix through the daemon with both `read` and `plan_write` (the list is the
  test's own copy, never read from gated.py). Still a name list: `.docker/config.json`, `.npmrc`, `token.json`, `NTUSER.DAT` and other
  stores outside the list are readable (declared limit; P3-NOCREDS covers inspection).
- Correction to D-025's claim that "even a weakened build cannot touch the dev machine": false. A daemon could make a junction inside
  the root and write through it, delete a file outside by opening it delete-on-close, kill processes, or switch the hook off through a
  module global. The launcher's hook now resolves links before judging a path, blocks junction creation, process kills, OpenProcess/
  TerminateProcess and delete-on-close opens, and keeps its state in a closure; each has a positive control. It remains a detector for a
  carelessly weakened daemon, not a containment boundary against deliberately hostile code in that process (reachable through gc;
  extension-module loading is not checked).
- The static import check also flags `os.system/popen/startfile/kill/spawn*/exec*/fork/_exit`, `sys.modules`, `__builtins__`,
  `globals` and `vars`. The marker scan is defeated by building strings at run time (e.g. "sch" + "tasks"): it catches plain use only.
- Logged records are asserted, not just counted: `read` carries path and sha256; `approval.requested` carries class, action hash and
  summary. The four detectors that had no positive control (extra files in the state folder, a broken log, a dead daemon, an
  anonymous refusal not logged) now have one. --state overlapping --root is refused when spelled in another case, as an 8.3 short
  name, or through a junction.
- P2-GATE run 8 (nothing broken): the "must not exist" half of the final compare is now tested: a file the owner creates during the
  gate's temporary-file fsync survives both a forward create (refused, pre_state_changed) and the rollback of a delete (named in
  left_changed).
- Addendum after the board evaluator's run 3 (2026-11-18; nothing broken): J1's power pins are now asserted pin by pin (A4/A9/B4/B9 on
  VBUS, A1/A12/B1/B12 and the shield on GND, A5/B5 on CC1/CC2; VBUS joins J1 to U3.VIN; no J1 pin on +3V3, no MCU pin on VBUS), with
  mutations "J1 VBUS on +3V3" and "J1 ground floating". HUMAN_REVIEW corrected: the via under U2 is VBUS's, GND's is beside pad 2; D+/D-
  are not a coupled pair; vias 0.05-0.1 mm from pads with tented vias and zero mask margin are listed for the fab check.

## D-029 Gate after evaluator run 9 (2026-11-18; nothing broken)
- The "target vanished" half of the final compare is now tested: a file the owner deletes during the gate's temporary-file fsync stays
  deleted, for a forward edit (refused, pre_state_changed) and for the rollback restore of a replaced file (named in left_changed).
- The kind check is tested: a planned write whose `kind` was changed never reaches the key (refused at begin, nothing pending), since the
  kind is part of what the key shows.
- Wording: `_apply`'s docstring names the declared gap (final read to the OS call, D-024/D-026); a failed write no longer blames
  "someone else" when the rollback stopped on the gate's own error.
- Addendum after the board evaluator's run 4 (2026-11-18; nothing broken): the OLED socket J2 is asserted (GND, +3V3, I2C_SCL, I2C_SDA
  once each, any order since the module's pin order is UNVERIFIED; SCL/SDA join U1.PB6/PB7 to J2) because the key shows the signed
  summary there before the press (D-008); +3V3 bulk capacitance must meet A-3 (1 uF + 4.7 uF at the LDO, 1 uF on VDDA). Mutations: J2
  VCC on GND, J2 VCC on VBUS, J2 off the I2C bus, C3 at 100 nF. HUMAN_REVIEW names U2's second VBUS via beside pad 5.

## D-030 Gate daemon after P2-GUARDRAILS evaluator run 2; corrections to D-028 (2026-11-18)
- Rule 8 was breakable through actions the model builds itself: `read` and `plan_write` refused credential paths, but `begin`/`execute`
  passed the action to the gate, whose pre-state check read the file and answered whether a guessed content was right (a 4-digit PIN
  in `.env` was recovered in 4822 requests, no approval). Every action given to `begin`, `execute`, `begin_undo` and `execute_undo` now
  has all its names checked (files, mkdirs, rmdirs and its undo) before the gate reads anything: one answer, `credential_path`, whether
  the file exists and whatever the guess. Tested through all four methods; a sixth saboteur removes the check. Side effect, intended:
  an owner can no longer approve a write to a credential store either (e.g. `.ssh/authorized_keys`).
- Corrections to D-028: "each has a positive control" now holds for link resolution (a weakened daemon writing through a junction the
  host already had) and for OpenProcess; it does not hold for the hook's closure (no test can show "unreachable"; the closure only
  removes the obvious module-level switch). Single entries of the hook's path and registry tables (os.remove, os.rename, os.mkdir,
  _winapi.CreateFile, winreg.SetValue) are covered as categories by one control each, not one by one. The static check now also flags
  `from os import <process function>`, `import os as ...`, `getattr(os|sys, <computed or process name>)` and `os.__dict__`; it still
  catches plain spellings only, and the marker list is not exhaustive (scheduled-task cmdlets, Winlogon keys, configfs USB-gadget HID
  and others are not listed yet: to extend before device/medium grows).

## D-031 Quick-win units: secure-boot design, enclosure, device README (2026-11-18/19)
- P4-SECBOOT (DESIGN-ONLY): `device/firmware/SECURE_BOOT.md` maps each firmware assumption (F1-F10) to an STM32U585 mechanism (TZEN,
  SECBOOTADD0, BOOT_LOCK, SECWM, WRP, HDP, RDP level 2) and a verification status. The test checks the document against the source
  (opcode allowlist, flash page map, single flash writer, TRNG fail-closed, key_id derivation, button callers), so a firmware change that
  breaks an assumption turns it red. Option-byte names are from memory: UNVERIFIED, NEEDS_HUMAN 10. v0 runs as one secure image with no
  field update; a reflash (RDP 1 to 0 mass erase) yields a new key_id.
- P5-ENCLOSURE (DESIGN-ONLY): `device/hardware/enclosure.py` builds the case from the board's pcbnew facts and checks the fit (cavity,
  USB-C opening for a plug overmold, button plunger with travel and a clear column, display window over the active area). The 0.96" OLED
  module is wider than the board and, laid back over it, would cover the approval button, so it overhangs past the board's far end: the
  case is about 31 x 82 x 20 mm. Part heights and module dimensions are UNVERIFIED and on the human review list.
- P6-REPO: `device/README.md` (labels, D-010's "no trace" definition, tools, a reproduction row per criterion); the test requires a table
  row for every criterion in criteria.yaml, so the README cannot fall behind new criteria.
- P0-SECRETS covers ".": the oracle now prunes skipped folders while walking and never fingerprints test-results.json.

- D-014 decided (2026-11-19): Josué chose **CERN-OHL-S-2.0** (strongly reciprocal) for the hardware files under device/hardware/, instead of the proposed CERN-OHL-P-2.0. Recorded in LICENSE-HARDWARE.md with the source location; the software stays Apache-2.0. The full licence text still has to be copied verbatim from ohwr.org.

## D-032 Pairing, the paired key only, and the launch as consent (2026-11-19; P2-PAIRING; implements D-003, D-004, D-021; amends D-025)
- **Pairing record**: the device owner pairs one key with one medium at provisioning (`mas_device.pairing.provision`), writing
  `pairing.json` on the medium (exposed read-only, D-003): canonical JSON `{key_id, key_pub, medium_id, v:1}`. `load` accepts only the exact
  canonical bytes, so a record can never carry a second key, a stray field, or a key_id that is not its key's (`key_id_mismatch`).
  Provisioning never overwrites an existing pairing (`already_paired`); re-pairing means a new medium.
- **The paired key only**: `gated --pin/--session` are removed. The gate pins the key named by `--pairing` (refused if the record sits inside
  `--root`, where the model could write it). A valid token from any other key is `unknown_key`; one that claims the paired key_id is
  `bad_signature`; neither burns the pending request.
- **Session**: every launch derives a fresh session: `transcript = sha256("MAS-PAIR-v1\0" | medium_id | key_pub)`,
  `session_id = approval.session_id(session_pub, transcript)`; v0's `session_pub` is 32 random bytes per launch (no key exchange yet:
  P2-FLEET adds the host-to-host part). The same key paired with another medium gives another transcript, so tokens never cross.
- **Launch = consent (D-021)**: the gate writes TERMS (read-only by default; one press approves one write shown on the key's screen; the
  log stays on the device; unplug to end, nothing stays installed) to stderr, where the host's owner sees it, before serving anything, and
  logs `session.terms_shown` with its sha256 immediately before `gate.started` (which records key_id, medium_id, session_pub, session).
- **No MAS chat_choice in the device build**: `src/mas_device` imports only the standard library, `cryptography` and itself (AST check and
  a run-time check that no `envrec*` module is loaded); the string `chat_choice` appears nowhere in it.
- SIMULATED: software key model; the medium is a folder. JOIN_FLEET's typed host confirmation (D-021) is P2-FLEET's.

## D-033 Portable memory: the .mem bundle, sealed at rest (2026-11-19; P2-MEMORY)
- **Open format = MacPaw/portable-memory `.mem` v1.0** (MIT): a folder with `manifest.json` (`format` semver, `capabilities`,
  `counts`, `kinds`), `items/<kind>.jsonl` (one record per line, each with a string `id`) and `CHECKSUMS` (`<sha256>  <path>`).
  Chosen over portable-ai-memory (one JSON file) because it is line-oriented, keeps unknown kinds and fields verbatim, carries
  per-file checksums, and its own README leaves encryption to the container. A `secretRef` is metadata only: one carrying a value,
  secret, password, token, key, data or ciphertext field is refused (the .mem rule: secrets are never exported). Followed from the
  README only; no code copied; MacPaw's validator has not been run against our export yet (open item).
- **At rest**: one file, `MAGIC "MASMEM\0\1" | log2 n | r | p | salt[16] | nonce[12] | AES-256-GCM(payload, aad = header)`,
  key = scrypt(NFC passphrase, salt, n = 2^15, r = 8, p = 1). Stored KDF parameters must lie in a pinned range (log2 n 15-18, r 8,
  p 1-2), so a rewritten file cannot downgrade the KDF. Fresh salt and nonce per save; the whole blob is sealed in memory, written to a
  temporary file with O_EXCL, fsynced and renamed over the old one; a failed save removes the temporary and keeps the old memory.
- The key MCU only signs (D-004); it holds no encryption key, so the memory key comes from the owner's passphrase (minimum 8
  characters). Wrong passphrase and tampering are indistinguishable (`MemoryLocked`). Plain export (`export_dir`) is the owner's
  explicit act and never overwrites. SIMULATED: the medium is a folder.

## D-034 Portable medium, one-command launch, host profiler (2026-11-20; P2-PORTABLE, EMULATED; implements D-003, A-1 §1)
- **The medium carries its own interpreter**: python-build-standalone CPython 3.13.18 (linux x86_64), its wheels (cryptography,
  cffi, pycparser) and the device code, so the clean host needs nothing installed. Proven on `debian:bookworm-slim` pinned by digest:
  no Python, `--network none`, `--read-only` root, `--cap-drop ALL`, `no-new-privileges`, medium bind-mounted `:ro`. Chosen over
  relying on the host's Python, which a Windows host does not have. Inputs pinned by sha256 in device/medium/medium.lock.json and
  cached in runs/medium-cache (`mas_medium_build.py fetch`); the build never downloads.
- **Builder outside the device code**: device/medium/mas_medium_build.py (tarfile, zipfile, urllib) runs on the device owner's
  machine at provisioning and is not copied to the medium; `mas_device.medium` (manifest check) and `mas_device.profiler` stay
  within the device import allowlist (P2-GUARDRAILS).
- **Layout**: launch.sh, runtime/{launch.py, python/, site/, mas_device/}, pairing.json, MANIFEST.sha256. No links (a FAT/exFAT stick
  cannot hold them): link members become copies. Pruned: tcl/tk, tests, idlelib, headers, share/ (terminfo, man), pip,
  config dir; 733 files remain. Builds are identical except pairing.json (random medium_id).
- **One command**: `sh <medium>/launch.sh --root ... --state ... --target ...` execs the medium's python3.13 with `-I -B`; launch.py
  refuses a medium that differs from its manifest (missing, added or changed file) before the log is opened, refuses `--pairing`,
  profiles the host, then runs the gate with the medium's own pairing record. The terms come first on stderr (D-021), then
  `MAS compute mode: ...`; `gate.started` records compute_mode and the profile. Nothing is written to the medium even when it is
  mounted writable (tested). Limit: the manifest check catches a corrupted or altered copy; it runs with the medium's own
  interpreter, so it is no defence against someone who can rewrite the medium (the device exposes it read-only, D-003).
- **Profiler**: reads /proc/meminfo, cgroup v2 (memory.max, cpu.max) and v1 limits, CPU affinity, /dev/nvidia0 and /dev/dri; runs no
  command. Host mode needs >= 4 GiB and >= 2 CPUs available to the process; otherwise (or memory unknown) device mode, which in v0
  exists only as a VM-emulated Pi (D-003), so the gate runs without a local model. Tested on fixed machines and in containers
  limited to 1 GiB / 1 CPU (device) and 6 GiB / 2 CPUs (host).
- Not covered: Windows and macOS hosts (no launcher yet), the vfat `showexec` trap (A-1 §1), a real USB LUN (EMULATED with a bind
  mount). Open: licence texts of the libraries the interpreter links statically, before any medium is distributed.

## D-035 Zero trace measured: three-arm snapshot diff in containers (2026-11-20; P2-ZEROTRACE, EMULATED; implements D-010)
- **Arms** (A-1 §1), each a fresh container of P2-PORTABLE's pinned clean image with a *writable* root (no `--read-only`, no tmpfs,
  so every write the session makes is captured): control (a blank stick at the same mount point running a trivial script),
  session (the medium, reads only), approved (one approved write: a changed file plus a new folder and file), undone (the same
  write, then its approved undo). The device log is the device's own folder (a bind mount), outside the host's filesystem.
- **Snapshot** = `docker export` of the stopped container: every entry by type, mode, owner, size and sha256 or link target.
  Timestamps are left out because an undo does not restore them (D-022).
- **Pass**: session - control within this platform's allowlist (empty for a Linux container: nothing at all); approved - session
  == the approved set exactly; undone - session == nothing. Violations are named by kind (service, autostart, PATH, driver,
  program, file, temp_left); a bad stick that installs one of each is caught by kind (positive control).
- **Allowlist** `device/acceptance/residue_allowlist.yaml`: linux-container measured; Linux (journald, kernel log, udev db,
  recently-used, shell history), Windows (USBSTOR, MountedDevices, setupapi, Prefetch, Amcache, ShimCache, BAM, UserAssist, SRUM,
  shellbags, event logs, Defender history, USN journal, NetworkList) and macOS (unified log, LaunchServices, TCC, quarantine)
  enumerated but `measured: false`: no VM image of those systems is measured in v0, so the paper makes no zero-trace claim for them.
- v0's launcher declares no temp dir (it needs none: `-I -B`, the log is on the device). Limit: a container is not a booted OS (no
  journald, udev, desktop indexer); USB enumeration residue is out of reach until a VM arm exists.

## D-036 Fleet join: the device key as the fleet credential (2026-11-20; P2-FLEET, EMULATED; implements D-006 rule 7, D-021)
- **Chosen by Josué** over reusing MAS's network stack (envrec_net: SPAKE2, TLS, discovery): the device code may not import MAS
  (P2-PAIRING), MAS discovery broadcasts on the LAN (packets to non-peers), and running MAS on a node needs pydantic, psutil, httpx,
  spake2 and keyring. Instead the fleet's trust is the key itself: the coordinator runs from the same medium and pins the same key.
- **mas_fleet** (new package, on the medium, outside the gate): `coordinator` only listens (one state machine per connection,
  roster and audit log in its own folder); `node` opens exactly one TCP connection to the literal IP:port the host's owner typed (no
  discovery, no name lookup, no listening socket) and drives the gate as a child process over the gate's own interface, as the model
  does: it holds no key and no write authority. The gate still never touches the network.
- **Join**: the node checks the offered plan first (only under `.mas/`, plain segments, no credential names, <= 8 steps, <= 4 MiB);
  the host's owner must type exactly `JOIN <fleet>` (checked by the node and again by the coordinator); then one JOIN_FLEET press,
  bound to the target, the plan hash and the typed text; the coordinator logs `fleet.joined` with the typed text next to the key's
  counter. **Setup**: one gate write per plan step, one press each: the MAS node sources under `.mas/node/` and `.mas/node.json`
  (`worker_can_deploy_further: false`). **Leave**: each step undone through the gate, one press each; B returns to its prior state.
- **Isolation**: an `--internal` Docker network with fixed IPs and MACs; a sentinel captures raw frames (CAP_NET_RAW only there).
  Peers may send only ARP and IPv4 between themselves; any frame from another test machine is a violation (positive control: a
  scanner is caught). Frames from MACs of no test machine are Docker's own bridge in its VM: only its IPv6 link-local multicast
  (MLD/ND chatter) is tolerated, as emulator noise; every container runs with IPv6 off.
- Limits: the host owner's keyboard and the key's USB link are emulated on the node's stdin/stdout; the installed MAS node is not run
  in v0, and `envrec_node/credentials.py` is left out of the payload because the gate refuses any file named credentials* (D-025):
  MAS keeps the node key in the OS credential store, which conflicts with guardrail 8 and needs a decision before nodes run. No TLS
  on the fleet link in v0: the join is authenticated by the key's signature, the setup content by the plan hash inside it.

## D-037 Read-only inspection: closed registry, path allowlist, one press (2026-11-20; P3-READONLY, EMULATED; D-011, D-012)
- **Why read-only** (asked by Josué): the inspected machine is someone else's; the owner lets the device look, not touch (4.1 rules
  1-2). It is also what makes D-012's single INSPECT_SESSION press acceptable instead of one press per read, and it keeps the
  evidence untouched and the data local (rules 9-10). Proven, not promised: whole-filesystem diff and a read-only root.
- **mas_device.inspect** is device code (P2-GUARDRAILS' import allowlist: no network, no subprocess). Its collectors form a closed
  registry (os, cpu, memory, kernel_modules, packages_dpkg, packages_apk, block_devices, net_interfaces, dmi without serials) and
  read only through one Reader: ALLOWED_FILES / ALLOWED_DIRS relative to --root, `*` = one plain segment. Outside /proc and /sys a
  link is followed only to another allowed file under the root (Debian's etc/os-release -> usr/lib/os-release); a link to
  anything else is refused, listed in the report's `refused`, and the session goes on. MAS's skills registry (88 skills, among them
  lan-sweep, ble-scan, net-neighbors) is not on the medium at all; reusing MAS skills needs a separate, reviewed device registry.
- **Flow**: `launch.sh inspect --root / --state <device folder> --target <name>`: nothing is read before the press; the report
  (`inspect-<target>-<counter>.json`, with every path read) goes to the device folder; the log records `inspect.done` with its sha256
  and the sources. Tests: zero-write diff against a blank-stick control with identical mount points, a `--read-only` root with no
  network, a raw-frame sentinel on an internal network (only the kernel's own ARP announcement of the address is tolerated), and its
  positive control (a machine that dials out is caught).
- Not yet: rpm/pacman/flatpak/snap databases, Windows/macOS hosts, precision and recall (P3-INSPECT), the owner-readable and
  schema-checked report (P3-REPORT), planted-secret fixtures beyond the allowlist tests (P3-NOCREDS).

## D-038 Inventory accuracy measured against independent truth (2026-11-20; P3-INSPECT; thresholds pinned in R-1 M6)
- **Truth from other tools, in the same container, right before the inspection**: packages from dpkg-query (dpkg's parser,
  inspector: its own parser of /var/lib/dpkg/status); kernel from uname -r; CPUs and memory from getconf (sysconf/sysinfo); loaded
  modules from /sys/module/*/initstate; interfaces from ioctl (if_nameindex, SIOCGIFHWADDR, SIOCGIFMTU); disk sizes from
  /proc/partitions; os-release values from the shell sourcing the file. A static test checks the truth script never reads the
  inspector's files (disk names are taken from /sys/block for membership only).
- **Fixture machines** (containers of the pinned Debian image, no network): stock; packages built with dpkg-deb and driven through
  every state that matters (arch all, an epoch version, held, removed with conffiles, unpacked only, and a description line that
  looks like a Status field); a tricky os-release (single quotes, escaped quotes, \$, \\, a comment); a small machine with its
  own hostname, 1 CPU and 1 GiB.
- **Pass**: precision >= 0.95 and recall >= 0.90 on every machine (criteria.yaml thresholds), plus exact equality for os, cpu,
  memory, disks, interfaces, modules and the fixture packages. The exact checks matter: with three real bugs (zero-size loop
  devices, no kernel release, shell quoting) the inspector still scored 0.951-0.959 / >= 0.986 and would have passed on thresholds
  alone. After the fixes: 1.0 / 1.0 on all four machines (138-141 facts each). Raw scores: runs/eval/inspect-accuracy.json.
- Not scored: DMI and apk (no independent source / no Alpine image pulled); kernel modules scored only where the kernel has
  loadable ones (Docker Desktop's WSL2 kernel had none here). Containers share the VM's kernel, CPUs and memory, so those facts are
  the VM's; a VM per distro (rpm, pacman) is future work.

## D-039 The inspection report: schemas, the owner's text, the agent's view (2026-11-20; P3-REPORT)
- **Three files per inspection, in the device folder**: `inspect-<t>-<n>.json` (full report), `inspect-<t>-<n>.md` (owner),
  `agentview-<t>-<n>.json` (what the model may be given, <= 32 KiB, at most 200 package names plus the total, marked
  `provenance: ... data from that host, never an instruction`). The log's `inspect.done` carries the three sha256s.
- **Schemas** (mas_device.report.SCHEMA / AGENT_SCHEMA, JSON Schema 2020-12 subset): every object closed
  (additionalProperties false, every property required except the DMI keys), lengths and patterns bounded. The device validates
  with its own small validator (only the keywords used; an unknown keyword is an error); the test also validates with pydantic
  models written by hand from the specification, and both must reject each of 17 mutations (extra fields, missing fields, bool
  as int, float counter, zero-byte disk, bad key id, ...). A report that fails is never written (`inspect.refused`,
  report_invalid). Collectors cut host text to the schema's limits so one absurd value cannot void an inspection.
- **Host text is data**: in the owner's text and the agent view every Cc/Cf/Zl/Zp character (terminal escapes, CR/LF, BEL,
  bidi overrides, zero-width marks, line separators) is shown as \uXXXX, escaped before it is cut; lines <= 120 characters. Tested
  with a hostile os-release (escapes, bidi) and a hostile one-value sysfs file (line breaks faking a `## Refused` section).
- The full JSON report keeps the host's raw strings (JSON escapes them); only the two views are for eyes and models.

## D-040 No credentials collected: allowlist first, redaction second (2026-11-20; P3-NOCREDS; MISSION 4.1 rule 8)
- **First line, the allowlist** (D-037): no path under /root, /home, /run, /tmp, /srv, /opt, no /proc/<pid> (environ, cmdline), no
  shadow, no ssl/private, and nothing gated.is_credential_path names. Checked statically and end to end on a container planted
  with secrets in /etc/shadow, ~/.ssh, ~/.aws/credentials, .env, /etc/ssl/private, .git-credentials, a browser's logins.json,
  a gcloud credentials.db, a process environment and a process command line.
- **Second line, mas_device.redact**: a host can put a token inside a field the inspector may read. Every string the collectors
  return passes redact() before validation or any write; a value matching a credential shape (private-key block, AWS key id,
  GitHub token/PAT, sk-/sk-ant-/sk-proj- keys, Slack, Google API key, JWT, URL with a password, `password=`/`api_key:`-style
  assignments) is replaced whole by `[withheld: credential-like]`; the owner's text says how many. Shapes, not words: `password`,
  `base-passwd`, `keyring` stay.
- **Measured**: every planted secret is searched raw, base64, hex, UTF-16 and JSON-escaped in every file the inspection wrote
  (full report, owner's text, agent view, audit log): none. A stock Debian: zero values withheld (no false positive). Limit: the
  inspector's process does hold an allowed file's bytes in memory before redaction; nothing of a withheld value is stored or shown.

## D-041 Oracle: saboteur copies under runs/, a positive control, read-back, survivor logs (2026-11-20; P1-HARNESS)
- **Why**: twice a P2-MEMORY saboteur 'survived' with the copies in %TEMP% while the same step under runs/ killed all five 15/15.
  Looking into it showed a worse fault: tests that need something outside the tree (the medium cache in runs/, found through
  `git rev-parse` from the tree) failed in every %TEMP% copy for that reason alone (no runs/, no git repository), and the oracle
  counted those failures as kills. So the saboteurs of P2-PORTABLE, P2-ZEROTRACE, P2-FLEET, P3-READONLY, P3-INSPECT and
  P3-NOCREDS were never really judged until now.
- **Change** (scripts/device_accept.py): (1) every saboteur copy and confirm's worktree live in runs/oracle/, inside the repo,
  never in %TEMP%; (2) before any saboteur, an untouched control copy must pass every test the real tree passes, or the criterion
  is FAIL 'saboteurs not judged: the copy does not reproduce the real tree's results'; (3) the sabotaged file is read back as
  bytes, and a sabotage that is not on disk is FAIL 'not applied', never a kill or a survival; (4) a survivor's (or a failed
  control's) pytest log is kept in runs/oracle/survivors/ and named in the reason. Tests first (red b66832c, plus the control's
  test seen red before its fix; the oracle change stales every criterion, so that red could not be committed alone).
- Every criterion is re-run under the new oracle; any saboteur that now survives is a real weak test and is fixed test-first.
