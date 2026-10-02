# NextBSD — Test Infrastructure Assessment

> Deep dive across all 13 repositories in `github.com/nextbsd` · 2026-10-02 · all findings verified live via `gh` API (trees, workflows, scripts, issue/PR history, recent CI runs)

> **[!]** **One-line answer to the original question:** don't centralize the *tests*, centralize the *harness*.
> Create a single shared test-harness repo (**`nextbsd/nextbsd-ci`**) that owns the QEMU/expect/loader/marker machinery and a machine-readable manifest of which markers run where; each component repo keeps a thin local entry point that pulls the shared harness. Every boot test boots a **real NextBSD image assembled from the latest continuous artifacts**, on a native-arch runner, with verbose/debug set **at the loader** — never baked into images. Details and ticket drafts below.

## 1 · Executive summary

The three reliability symptoms share **one root cause**: the same boot-test harness exists as **five diverged copies**, and the pass/fail contract is **serial-log markers re-parsed by expect** instead of an exit code.

| Symptom | What was found (verified) | Root cause |
|---|---|---|
| “Fix tests in 1 repo, break another” | Five harness copies, incl. a 73 KB userland fork, and nextbsd-kernel **curling nextbsd's harness on every PR** (`TODO(#376)`). | No single owner; a marker change breaks the copies elsewhere. |
| “amd64/arm64 don't run the same tests” | kernel smoke was amd64-only by comment; userland runs full on both; kext + drm lanes x86-only. | Asymmetry is accidental — no declared marker×arch manifest. |
| “Hangs pass; green runs on failed tests” | `run.sh` **always `exit 0`s** (line 3088); 18+ `WARN`-instead-of-fail arms; `boot_soft` re-gates only `rc==2` (#117: hung 8 min, `gh pr checks` said pass); open bugs #428, #503, #405. | Pass/fail is log-scan, not exit code; expect over serial is racy. |
| “Should boot a real NextBSD image” | **nextbsd-pkg** installs into a stock FreeBSD VM; **drm-kmod** `kldload`s in a stock FreeBSD VM. Kernel & userland already do it right. | FreeBSD-VM lanes are the old default. |

> [✓] **Good news — the image side is already doing the right thing:** `nextbsd-overlays/nextbsd.conf` ships `boot_mutemsgs="YES"` (quiet console, macOS-like, per #363) and **no** verbose/debug kenvs; the live ISO fragment is mfsroot-only; nothing in any image bakes `-v`, `debug_enable`, or `launchd_trace`. The rule “verbose at the loader, never in images” is **already the image policy** — it is only the **harnesses** that are inconsistent about how they opt in.

## 2 · Current state — what actually runs where

**What each repo runs:**

| Repo | Build test | Boot test (real image, QEMU) | FreeBSD-VM lane |
|---|---|---|---|
| **nextbsd-kernel** | in-container gates (ABI, catalogue, boothdr, per-.ko) | amd64 + arm64 smoke; self-assembled image; harness **curl'd from nextbsd**; gates on login grep | — |
| **nextbsd-userland** | per-arch + host-tests | both arches, `boot_gate: full`; 73 KB harness fork; `run.sh` `exit 0` unconditionally | — |
| **nextbsd** | full ISO+img build | img + iso tests, both arches; img-test **gates release**; both skip on push-to-main | — |
| **nextbsd-kernel-extensions** | required-.ko gates (2345-line workflow) | **none** — kext-boot-test is dead code (#86/#87) | — |
| **nextbsd-contrib** | build-only | — (covered by the userland boot lane) | — |
| **nextbsd-freebsd-compat** | build + collision/strip asserts | — | — |
| **nextbsd-pkg** | packaging + flat repo | **none** | install-test in stock FreeBSD 15.1 VM — **tests FreeBSD, not NextBSD**; publishes to `nextbsd-redux/…` (org 404s, §6) |
| **drm-kmod** (fork) | yes | **none** | `kldload` in stock FreeBSD VM, x86-only, gated off by default |
| **toolchain / overlays / ports / freebsd-src** | … | none | overlays is config-only (its `nextbsd.conf` correctly keeps `boot_mutemsgs="YES"`); ports has no CI |

**Verbose/debug policy + churn per repo:**

| Repo | Verbose/debug policy | Test-fix churn |
|---|---|---|
| nextbsd-kernel | bare `boot` on one arm64 lane, **no verbose** (fixed #253 by copy) | 106 iss / 143 PR · 65 test-related |
| nextbsd-userland | `boot_mutemsgs=NO`, **no `boot -v`**; `BOOT_TRACE` opt-in | 151 / 159 · 94 (highest) |
| nextbsd | img/iso use `boot -v` ✓; big boot-test bare `boot` + `mutemsgs=NO` | 262 / 228 · 115 (most) |
| nextbsd-kernel-extensions | serial vars only — no verbose, no mutemsgs override | 15 / 71 · 26 |
| contrib / compat / pkg / others | n/a | low |

## 3 · The reliability failures, precisely

### 3.1 The pass/fail contract is log-scan, not exit code

`nextbsd-userland/overlay/usr/tests/freebsd-launchd-mach/run.sh` — 3088 lines, runs INSIDE the booted image:

```sh
… 259 markers emitted across the suite: 92 OK, 149 FAIL-arm, 18 SKIP …
"configtest" || true   # marker (CONFIGD-STORE-OK/FAIL) gates in boot-test.sh   ← 25 such || true lines
…
echo "LAUNCHD-MACH-RUN-DONE"
exit 0        # ← line 3088: the suite ALWAYS exits 0. The harness must re-derive pass/fail
              #    from the serial log, marker by marker.
```

Then, in `tests/boot-test.sh`, ~90 expect blocks each decide for one marker whether absence is a hard `exit 1` or a `WARN … informational`:

```
"SUDO marker not seen"   → puts "WARN: (image predates base sudo — informational)"   ← PASS
"NOTIFYD-PROC"           → exit 1                                                   ← FAIL
"ASLMANAGER-DEMAND"      → WARN (pre-#143 follow-up — informational)                 ← PASS
"DAEMON-STATE"           → WARN (older run.sh — informational)                        ← PASS
```

The gate is therefore a **hand-maintained map of 60+ marker names × severity × “image predates” escape hatches**, duplicated in every harness fork. That is the machine that must be replaced.

### 3.2 Hangs read as passes (the #117 class)

```yaml
# nextbsd-userland/build-arch.yml (current state, after the #117 patch):
- name: Boot test …
  continue-on-error: ${{ inputs.boot_soft }}
  run: set +e; ./tests/boot-test.sh disk.img; rc=$?; echo "rc=$rc" >> "$GITHUB_OUTPUT"; exit $rc
- name: Fail on a boot hang, even when boot_soft
  if: always() && steps.boot.outputs.rc == '2'     # only the "never reached login" hang is re-gated
  # comment: "#117 hung for 8 minutes on both arches and `gh pr checks` said pass;
  # the only clue was the job taking 10m2s instead of 1m37s."
```

What still slips through: a hang in the **middle** of the suite (expect `timeout` arms → WARN), a suite that runs to its 480 s marker-timeout budget and the job's 30–40 min `timeout-minutes` firing *after* the final `PASS` print — and #428 (PASS declared at the login prompt; the system resets seconds later, ships green).

### 3.3 Cross-repo coupling, verified

- **kernel ← nextbsd (copy-by-curl):** nextbsd-kernel's smoke-test fetches `raw.githubusercontent.com/nextbsd-redux/nextbsd/main/tests/boot-test.sh` on every PR. Every harness change in nextbsd lands unannounced in kernel CI. The URL uses the dead org name `nextbsd-redux` (redirects 200 today, but it is a landmine).
- **userland ← everything (artifact cascade):** userland's image = continuous base (freebsd-compat) + kernel + contrib + overlays + userland. A kernel change that alters boot output/markers can red userland's boot lane even though userland code is untouched — and vice versa. This is the “fix one repo, break another” being seen, and it is *correct coupling*; the problem is that the **harness** amplifies it (each repo re-parses the same serial stream with its own drifted rules).
- **freebsd-compat ← boot-test needs:** its srclist churn (8 test-related PRs: pgrep/netstat, getty/passwd leaves, libefivar) exists **because the boot test pokes binaries**; adding a marker to any harness forces a srclist change here. Again: correct coupling, amplified by harness drift.

### 3.4 Verbose/debug inconsistency matrix (the specific complaint)

| Harness copy (repo) | `boot -v`? | Console vars | `mutemsgs` |
|---|---|---|---|
| `boot-test.sh` 54 KB (nextbsd) | **no** — bare `boot` | 3 of 4 | NO |
| `img-boot-test.sh` (nextbsd) | yes | 4 of 4 + speed | via `-v` |
| `iso-boot-test.sh` (nextbsd) | yes | 4 of 4 + speed | via `-v` |
| `boot-test.sh` 73 KB fork (userland) | **no** | 4 of 4 + speed | NO |
| `kext-boot-test.sh` (kext-extensions) | **no** | 3 of 4 | **none** |
| smoke-test (kernel, curl'd) | **unknown until fetch** | inherited | inherited |

Five harnesses, five answers to the same four questions. This is the entire “verbose inconsistency between amd64 and arm64”: each arch lane inherits whatever the copy it was written from decided. (Console vars = the four loader-set variables `console` / `boot_serial` / `comconsole_speed` / `boot_multicons`; debug kenvs: only the two big boot-test.sh copies carry the optional `BOOT_TRACE` opt-in.)

## 4 · Deciding the shape: centralized vs per-repo

**Option A — one monorepo “nextbsd-ci” owning all tests** ❌ not recommended

- Tests live outside the repos; each repo's workflow just calls it.
- Fights the architecture: the value of the per-repo cascade is that **each repo can be green/red independently** and PRs in repo X only run X's gates. A central test repo re-couples everything through one repo's merge queue — the exact “fix one, break all” at scale.
- The org is 10 repos, several of which (contrib, compat) genuinely need *no* boot tests. Centralizing buys nothing for 5 of 10.

**Option B — shared test-harness repo + per-repo entry points** ✅ recommended (repo: **`nextbsd/nextbsd-ci`**)

- New `nextbsd/nextbsd-ci`: the one home for `qemu-arch.sh`, `loader.exp.inc`, the expect skeleton, the marker-aggregation contract, the sentinel protocol, and the **manifest** (marker → owner repo, arch expectation, gate policy).
- Each repo keeps a tiny local entry point (`tests/boot-test.sh` ~20 lines: pick image, source the pinned harness, run). The kernel's curl-of-boot-test.sh becomes a pinned-tag fetch of the harness — **one source of truth, but per-repo lanes stay per-repo**.
- Directly answers the three questions: same tests on both arches *by manifest*; fix-in-one-repo-breaks-another → the fix lands in the harness once; no new framework needed (expect over serial is fine once the **contract** is exit-code + sentinel).
- Naming: `nextbsd-ci` rather than `tests` precisely because the `nextbsd` repo already has a `tests/` directory — a repo named `tests` would collide with it.

> [i] **On “a new framework”:** the serial-console expect harness is the right *transport* for a VM boot test — what's broken is the **aggregation**, and that is protocol, not framework. The one framework-shaped change worth making: on-image suites emit **one aggregate sentinel line with an exit code** (`NEXTBSD-TEST-SUMMARY ok=92 fail=3 skip=18` + `exit N`), so the harness gates on **one** expect arm instead of 90. That single change removes the 149-FAIL-arm re-parse and every “marker not seen → WARN” ambiguity. No new test framework, no pytest/atest port.

> [✓] **On “take all the latest artifacts to assemble each time”:** yes — and kernel & userland **already do exactly this** (self-assembled image from the component `continuous` artifacts + the lane's own fresh build). The recommendation is to make that **the one reusable “assemble full NextBSD image from latest continuous artifacts” step** and have every other repo's boot test consume *that canonical image*, so pkg/kext/ports all test the same real system the user would install.

## 5 · Proposed steady-state test matrix (after the refactor)

| Repo | Build test | Boot test (real image, QEMU) | Notes |
|---|---|---|---|
| **nextbsd-kernel** | keep in-container gates | **full suite, both arches, PR** (self-assembled image) | kernel-essential markers must-pass on both arches; non-gating on main/publish |
| **nextbsd-userland** | keep lanes + host-tests | **full suite, both arches, PR** (own image; boot_soft retired when sentinel lands) | 73 KB fork deleted; entry point pins `nextbsd/nextbsd-ci`; `run.sh` (shipped in image) gains sentinel + exit code |
| **nextbsd** | keep ISO+img build | **live-ISO test only, both arches, PR** — disk `img-test` retired from main, demoted to PR check | 3rd full-disk boot of the same rootfs/kernel is the flake factory (#428, #360); ISO stays non-gating |
| **nextbsd-kernel-extensions** | keep | **restore kext-boot-test, both arches**, per per-arch kext manifest | bundles are **never** boot-verified today; amd64 bochs/vbox/intel, arm64 virtio-gpu |
| **nextbsd-contrib** | keep | — (covered by userland lane) | no change |
| **nextbsd-freebsd-compat** | keep asserts | — (proven by lanes that extract it) | srclist churn stops being “test” churn |
| **nextbsd-pkg** | keep | **NextBSD boot test replaces the FreeBSD-VM install-test** (boot image → `pkg update`/install everything → smoke-exec) | the one repo where “not inside freebsd” changes behavior; keeps the #370 pre-publish guarantee; also fixes the §6 dead org target |
| **drm-kmod** (fork) | keep | fold `kldload` into the kext-boot lane | fork CI stays for upstream purposes only |
| **nextbsd-ports** | none | proven by the rpi5/desktop lane when it lands | no change for now |

## 6 · Independent defect: stale `nextbsd-redux` org references

> [!] The org **`nextbsd-redux` 404s** (`GET /orgs/nextbsd-redux` → Not Found; the repos were renamed/moved to `nextbsd` — API repo lookups on `nextbsd-redux/…` silently 301-redirect). Seven workflows still name it: kernel (4 refs), userland build-arch (3), pkg (publish target!), kernel-extensions (3), kernel-toolchain (2), freebsd-src sync (1), and the kernel smoke-test's raw.githubusercontent fetch. `gh release download` currently follows the redirect (a 227 MB download was verified working), but `gh release upload/delete` against a nonexistent org **will fail** — i.e. **nextbsd-pkg's publish step is broken by the rename**, and anything that stops redirecting breaks the whole cascade. Ticket T7 fixes all of it in one sweep.

## 7 · Ticket drafts (the test epic)

> Suggested epic: **“E10 follow-up: one harness, real images, honest exit codes”** — nextbsd#443 is the open “CI, test & release engineering” epic; these tickets close it. Order is the dependency order; T1+T2+T3 land together (harness), then T4 re-points repos, then T5/T6 change what runs. All eight tickets are filed as issues in this repo: **#1–#8**.

### T1 · nextbsd-ci — create the shared harness repo → issue #1

New repo `nextbsd/nextbsd-ci` · effort M · unblocks T2–T4

- Migrate: `qemu-arch.sh`, `loader.exp.inc`, the expect skeleton (spawn/accel/OVMF/machine/net per arch), the loader-variables block, the teardown/poweroff block, and the marker-gate table — from the `nextbsd` repo's existing `tests/` directory (the canonical copy).
- Add **one loader contract**: `console=comconsole`, `boot_serial=YES`, `comconsole_speed=115200`, `boot_multicons=YES`, `boot_mutemsgs=NO`, `boot -v` — always, for every arch, in exactly one place. (CI boots verbose at the loader; images stay quiet via overlays#363; `mach.debug_enable`/`launchd_trace` remain `BOOT_TRACE=1`-only opt-ins.)
- Add the **sentinel protocol**: the harness's final arm expects `NEXTBSD-TEST-SUMMARY ok=<n> fail=<n> skip=<n>` inside a hard timeout; no sentinel ⇒ `exit 2` (hang) — same exit-2 semantics the userland workflow already re-gates on, but now covering mid-suite death too. Also require a **final end-state** (shell prompt alive or expected teardown) before printing PASS — kills the #428 class (PASS at login, reset two seconds later).
- Add `manifest/`: machine-readable per-marker table — `marker, owner-repo, arches [amd64|arm64|both], policy [must-pass|warn|arch-expected-skip+reason], timeout`. The harness generates its expect arms *from the manifest*; per-repo entry points ship a repo-local overlay of their arch expectations. Arch asymmetry becomes declared data, not accidental divergence.
- Version by tag (semver). Consumers pin a tag.

### T2 · on-image suites: sentinel + exit code in `run.sh` → issue #2

`nextbsd-userland` · effort S/M · depends T1 · closes the “259 markers, exit 0” hole

- `freebsd-launchd-mach/run.sh` (and the iokit/launchctl-snapshot helpers): tally every marker emitted, print `NEXTBSD-TEST-SUMMARY ok=N fail=N skip=N` as the last line, and `exit <fail-count>` (capped) **instead of the unconditional `exit 0`** at line 3088.
- The 25 `|| true` lines stay (marker emission must never abort the suite) — but the aggregate now carries the truth, so the harness arms collapse from ~90 to 3 (summary ok / summary fail / no-sentinel).

### T3 · harness exit-code audit: no WARN-arms for must-pass markers → issue #3

`nextbsd/nextbsd-ci` (manifest data) · effort S · depends T1

- Classify every marker currently armed as `WARN … informational` (SUDO, HOMEDIR, NSS-DS, MDNS-STATIC, NTP, NFS, LIBDS, ACCT-\*, DA-IOKIT, ASLMANAGER-DEMAND, DAEMON-STATE, HOSTNAMED-MDNS, …): **must-pass** (the capability ships in the image) vs **arch-expected-skip with reason** (e.g. KEXTD-LOAD on arm64 — no arm64 IntelWiFi.kext, userland#163) vs **genuinely-warn** (cosmetic). The manifest is the record of the decision; a must-pass marker that didn't emit fails the lane. This ends “fix one repo, break another” silently reading green in the third.

### T4 · re-point all consumers at the harness (lockstep) → issue #4

All repos · effort M, mechanical · depends T1–T3 · one week of “harness freeze” on the repos, then land together

- **nextbsd:** `tests/` becomes three thin entry points (boot / img / iso) that fetch pinned `nextbsd/nextbsd-ci`; the 54 KB monolith is deleted from the repo.
- **nextbsd-userland:** the 73 KB fork is deleted; `tests/boot-test.sh` becomes the entry point (keep the repo-local image-detection + gate plumbing); workflow's `set +e`/rc-capture step keeps its exit-2 re-gate, now fed by the sentinel.
- **nextbsd-kernel:** the smoke-test's `curl … nextbsd-redux/nextbsd/…/boot-test.sh` becomes `…/nextbsd/nextbsd-ci@<tag>` (fixes the dead-org fetch *and* the drift); the gate-on-login-grep step is replaced by the harness summary arm (kernel-essential subset).
- **nextbsd-kernel-extensions:** kext-boot-test.sh re-pointed at the harness; verbose added (it has none).
- One PR per repo, same week, pinned to the same harness tag — the drift window is one week, not years.

### T5 · nextbsd-pkg — install-test in a real NextBSD image, not a FreeBSD VM → issue #5

`nextbsd-pkg` · effort M · depends T1 (harness) · the explicit “not inside freebsd” requirement

- Replace `vmactions/freebsd-vm 15.1` + `install-test.sh` with: assemble the canonical continuous image (latest base+kernel+userland+contrib+overlays artifacts, amd64/arm64), boot in QEMU/KVM (native runners, harness, verbose-at-loader), then inside the booted system: configure the built flat repo, `pkg update`, `pkg install NextBSD-everything`, smoke-exec the installed programs.
- Keep the pre-publish gate semantics from #370 (“a repo that can't install itself fails CI instead of shipping”) — now against the real ABI, which the FreeBSD-VM lane can never verify (pkg(8) in a NextBSD image is also the only way to exercise the #357 ABI-rebrand path end to end).

### T6 · per-repo test-matrix changes (amd64==arm64 by manifest) → issue #6

Cross-repo · effort M · depends T1–T4

- **nextbsd-kernel:** smoke-test (now the full shared suite) runs on **both** arches with identical gating; drop the “amd64 only” carve-out (the arm64 lane already exists at line 732 — it just runs a diverged 730-line inline script; T4 makes both lanes the same entry point).
- **nextbsd-kernel-extensions:** kext-boot-test restored as a PR job on **both** arches, per the per-arch kext manifest (amd64: bochs/vbox/intel/nvidia-loadable; arm64: virtio-gpu trio; each with declared expected outcomes) — today **no** kext bundle is ever boot-verified (#86/#87 deleted the lane).
- **nextbsd:** img-test demoted from **release-gating** to PR-check (non-gating): the same rootfs+kernel is already fully booted in the kernel & userland lanes; a third full-disk boot on main is flake surface, not signal. iso-test stays (the live-ISO pivot is only tested here) — non-gating as today.
- **drm-kmod:** drop the stock-FreeBSD-VM `kldload` step from the fork's CI; loading moves into the kernel-extensions kext-boot lane (above).

### T7 · sweep stale `nextbsd-redux` references → issue #7

7 repos · effort S (mechanical) · **independent — do this first, it's a live defect**

- Replace every `nextbsd-redux/…` with `nextbsd/…`: nextbsd-kernel (build: 4 refs incl. the `nextbsd.git` fetch), nextbsd-userland build-arch (3), nextbsd-pkg (**publish target `nextbsd-redux/nextbsd-pkg` — `gh release upload/delete` will 404 once the redirect stops; publish is currently broken by construction**), nextbsd-kernel-extensions (3), kernel-toolchain (2), freebsd-src sync (1), nextbsd (1), plus the kernel smoke-test raw.githubusercontent fetch.

### T8 · flake fixes the refactor makes cheap (queue, don't block on) → issue #8

Cross-repo · depends T1–T4 · each is a known open bug with a ticket already

- **nextbsd#503** — `shutdown -p` returns without doing anything, poweroff after the 150 s watchdog: with the sentinel protocol, “no clean-teardown sentinel within N” becomes a hard fail (currently a `WARN … informational` — the harness can't tell). Fix: verify qemu process exit + ACPI power-off marker in the harness teardown arm.
- **nextbsd#405** — interleaved kernel printfs split on-image markers → cascading expect timeouts (~24 min): solved structurally by T1 (markers carry a line-anchored sentinel; the kernel's `boot_mutemsgs` already exempts verbose, and the harness runs verbose — so keep printfs line-delimited in the marker protocol, e.g. `printf 'MARKER %s OK\n'` only, never `echo` with trailing data).
- **userland#158** — scrltest + test_libdispatch_mach SIGSEGV in teardown *after passing* (the reason amd64 was red and boot_soft was born, #159): with the sentinel + exit code, a crash-in-teardown is a real failure the suite reports, and boot_soft can be retired for good.
- **nextbsd#377** — nextbsd-pkg dispatch not firing / decide auto-cascade vs manual gate: resolve as part of T5 (manual publish + PR test-in-image is the proposed answer; auto-cascade stays off, per the maintainer decision already recorded in the workflow).

## 8 · Sequencing & risk

| Wave | Tickets | ~effort | Gate / risk |
|---|---|---|---|
| 0 (now) | T7 (redux sweep) | 1 PR/day, 7 repos | zero risk — pure rename; publish is broken until it lands |
| 1 | T1 + T2 + T3 (harness repo + sentinel + manifest) | 1–2 weeks | harness is additive; nothing re-pointed yet. Risk: none to existing CI |
| 2 | T4 (re-point all consumers, lockstep, 1 week freeze) | 1 week of PRs | the one scary merge. Mitigation: pin a harness tag proven green on the amd64 userland lane first, then arm arm64 |
| 3 | T5 (pkg in-image) + T6 (matrix changes) | 1–2 weeks, parallel | pkg behavior change is visible; do pkg first since it's the most-wrong lane |
| 4 | T8 queue (flakes) | rolling | each now has a crisp fail mode instead of a mystery green |

After wave 3, the org's CI is: **one harness, one manifest, one loader contract, every boot test on a real assembled NextBSD image on native-arch runners, verbose only at the loader, pass/fail is an exit code.** “Fix tests in 1 repo” = fix the harness, tag it, bump the pin. “amd64 vs arm64” = rows in a manifest. “green run with failed tests” = structurally impossible for any marker the manifest declares must-pass.

---

*Evidence base: live `gh` API pulls on 2026-10-02 — full git trees of 12 repos, all 11 workflow files, 9 harness/test scripts (nextbsd ×4, userland ×5, kernel-extensions ×2, pkg, kernel assemble), 460 issues/PRs across 10 repos, and 45 recent main-branch CI runs, plus a live 227 MB `gh release download` through the redirecting `nextbsd-redux` name. Working files (trees, workflows, scripts, history JSON) are in `~/.hermes/cache/scratch/nextbsd_audit/` on the maintainer's machine if you want to audit any quote above.*
