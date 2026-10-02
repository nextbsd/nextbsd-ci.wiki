# NextBSD — Test Infrastructure Assessment

> Deep dive across all 13 repositories in `github.com/nextbsd` · 2026-10-02 · all findings verified live via `gh` API (trees, workflows, scripts, issue/PR history, recent CI runs)

> **[!]** **One-line answer to the original question:** don't centralize the *tests*, centralize the *harness*.
> Create a single shared test-harness repo (**`nextbsd/nextbsd-ci`**) that owns the QEMU/expect/loader/marker machinery and a machine-readable manifest of which markers run where; each component repo keeps a thin local entry point that pulls the shared harness. Every boot test boots a **real NextBSD image assembled from the latest continuous artifacts**, on a native-arch runner, with verbose/debug set **at the loader** — never baked into images. Details and ticket drafts below.

## 1 · Executive summary

The three reliability symptoms share **one root cause**: the same boot-test harness exists as **five diverged copies**, and the pass/fail contract is **serial-log markers re-parsed by expect** instead of an exit code.

| Symptom | What was found (verified) | Root cause |
|---|---|---|
| “Fix tests in 1 repo, break another” | Five harness copies: `nextbsd/tests/` (boot + img + iso), `nextbsd-userland/tests/boot-test.sh` (a 73 KB private fork), `nextbsd-kernel-extensions/tests/kext-boot-test.sh`, and nextbsd-kernel **curls a copy of nextbsd's harness from raw.githubusercontent on every PR** (with an explicit `TODO(#376): pull this from the shared tests repo once it exists`). | No single owner of the harness. A marker rename in one repo breaks the copy in another, or the curl'd snapshot breaks in the one that doesn't own it. |
| “amd64 and arm64 don't run the same tests” | nextbsd-kernel's boot smoke-test was amd64-only by comment (“amd64 only (no arm64 boot job)” — a second arm64 lane was added later); nextbsd-userland runs `boot_gate: full` on both arches; the kernel-extensions kext-boot-test is x86-only; drm-kmod is x86-only. | Arch asymmetry is accidental (who wrote which lane when), not declared. There is no manifest of “this marker is expected on both arches / amd64-only / arm64-skipped-with-reason”. |
| “Tests hang 30 min and still pass; green runs on failed tests” | Three concrete mechanisms, all verified: (1) the on-image suite `run.sh` **unconditionally `exit 0`s** at its last line (line 3088) after 259 marker prints — failure is only knowable by re-parsing the serial log; (2) the harness's “marker not seen” arms are a mix of hard `exit 1` and **`WARN … informational`** (18+ WARN arms) — a genuinely failing marker can read as a pass (“image predates X”); (3) under `boot_soft`, only `rc==2` (never-reached-login) is re-gated; any other marker failure stays green — and `#117 hung 8 minutes and gh pr checks said pass`, by the workflow's own comment. Open bugs: nextbsd#428 (img/iso-test “declare PASS at the login prompt, so a system that resets seconds later ships green”), #503 (poweroff returns without doing anything, after the 150 s watchdog), #405 (interleaved printfs split a marker → 24 min of cascading expect timeouts). | Expect over a serial console is inherently racy (kernel printfs interleave with test markers), and there is no sentinel/aggregate the harness can gate on with an exit code. |
| “Tests should boot a real NextBSD image, not run in FreeBSD” | Two repos violate this: **nextbsd-pkg** installs “NextBSD-everything” inside a `vmactions/freebsd-vm` **stock FreeBSD 15.1 VM** (and the verify job uses 14.2 against FreeBSD:15 ABI packages); **drm-kmod** runs `kldload amdgpu i915kms radeonkms` inside a **stock FreeBSD VM**. The kernel & userland repos already do it right (self-assembled real image + QEMU/KVM). | FreeBSD-VM lanes are the old default; they test the FreeBSD base, not NextBSD. |

> [✓] **Good news — the image side is already doing the right thing:** `nextbsd-overlays/nextbsd.conf` ships `boot_mutemsgs="YES"` (quiet console, macOS-like, per #363) and **no** verbose/debug kenvs; the live ISO fragment is mfsroot-only; nothing in any image bakes `-v`, `debug_enable`, or `launchd_trace`. The rule “verbose at the loader, never in images” is **already the image policy** — it is only the **harnesses** that are inconsistent about how they opt in.

## 2 · Current state — what actually runs where

| Repo | Build test | Boot test (real NextBSD image in QEMU) | FreeBSD-VM / other tests | Verbose/debug policy | Test-fix churn |
|---|---|---|---|---|---|
| **nextbsd-kernel** | heavy in-container gates (catalogue, ABI verify, rpi5 boothdr magic, per-.ko presence) | smoke-test amd64 (PR only) + arm64 lane; boots self-assembled image; harness **curl'd from nextbsd main**; gates on login-prompt grep, continue-on-error on the test itself | — | bare `boot` + `set boot_serial/boot_multicons`; **no verbose** on one arm64 lane (fixed in #253 via nextbsd's shared include — i.e. sync-by-copy again) | 106 iss / 143 PR · 65 test-related |
| **nextbsd-userland** | per-arch lanes + host-tests (autologin, ds_test) | both arches, `boot_gate: full`, gating; but 73 KB **private fork** of the harness; on-image 146 KB `run.sh` (259 markers) `exit 0` unconditionally; `set +e` in the workflow | — | loader: console/comconsole/boot_serial/multicom + `boot_mutemsgs=NO`; **no explicit `boot -v`** (relies on RB_VERBOSE semantics — inconsistent with nextbsd's img/iso tests which send `boot -v`) | 151 iss / 159 PR · 94 test-related (highest churn in the org) |
| **nextbsd** | full ISO+img build per arch (freebsd-src + components) | img-test + iso-test, both arches, `boot -v`; img-test **gates release** (so a flake blocks publish); iso-test non-gating; both skipped on push-to-main | — | img/iso: `boot -v` (good); big boot-test.sh: `set boot_mutemsgs=NO` + optional `BOOT_TRACE`, bare `boot` | 262 iss / 228 PR · 115 test-related (most in the org) |
| **nextbsd-kernel-extensions** | (2345-line workflow; required-.ko gates; deliberate `continue-on-error` for incomplete ports) | **none wired in**: `tests/kext-boot-test.sh` exists in-repo but PR #86/#87 created then **removed** the test workflow — the kext-boot-test is currently dead code | — | kext-boot-test: serial vars but **no verbose, no mutemsgs override**; amd64-only | 15 iss / 71 PR · 26 test-related |
| **nextbsd-contrib** | build-only against compat base | “no boot lane; on-image checks for these programs run from …” — i.e. nextbsd/userland boot lanes ✓ matches intent | — | n/a | 1 iss / 5 PR · 0 test-related |
| **nextbsd-freebsd-compat** | build + collision asserts + /etc//var strip asserts (build-time gates, all correct) | — | — | n/a | 2 iss / 54 PR · 8 (mostly srclist churn) |
| **nextbsd-pkg** | packaging + flat repo | **no NextBSD boot test** — install-test runs in a stock FreeBSD VM | `install-test.sh` in `freebsd-vm 15.1` (pkg install of NextBSD-everything into scratch root); verify in `freebsd-vm 14.2` against FreeBSD:15 ABI pkgs — **tests FreeBSD, not NextBSD**. Also publishes to `nextbsd-redux/nextbsd-pkg` (org 404s — see §6) | n/a | 3 iss / 13 PR |
| **drm-kmod** (fork) | yes | **none** | `kldload amdgpu i915kms radeonkms` in a **stock FreeBSD VM**, x86-only, gated off by default (`matrix.test_kldload` unset → step skipped) | n/a | upstream fork; own CI only |
| **kernel-toolchain / overlays / ports / freebsd-src / github.io** | / — / — / sync / — | No boot tests; overlays is config-only (its loader fragment `nextbsd.conf` correctly keeps `boot_mutemsgs="YES"` — quiet images ✓); ports is vendored Mesa/libdrm patches with no CI of its own | low churn | |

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

| Harness copy | Repo | `boot -v`? | loader-set console vars | `boot_mutemsgs` override | debug/trace kenvs |
|---|---|---|---|---|---|
| `tests/boot-test.sh` (54 KB) | nextbsd | **no** (bare `boot`) | console, boot_serial, multicons | ✅ NO | optional `BOOT_TRACE` (mach.debug_enable) |
| `tests/img-boot-test.sh` | nextbsd | yes | all four + comconsole_speed | (relies on -v) | n/a |
| `tests/iso-boot-test.sh` | nextbsd | yes | all four + comconsole_speed | (relies on -v) | n/a |
| `tests/boot-test.sh` (73 KB fork) | nextbsd-userland | **no** | all four + comconsole_speed | ✅ NO | optional `BOOT_TRACE` (mach.debug_enable + launchd_trace) |
| `tests/kext-boot-test.sh` | nextbsd-kernel-extensions | **no** | console, boot_serial, multicons | **none** | none |
| smoke-test (curl'd) | nextbsd-kernel | inherited from whatever nextbsd main has | inherited — i.e. **unknown until fetch** | | |

Five answers to the same five questions. This is the entire “verbose inconsistency between amd64 and arm64”: the arch lanes inherit whatever the copy they were written from decided.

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

| Repo | Build test | Boot test (real NextBSD image, QEMU/KVM) | Notes |
|---|---|---|---|
| **nextbsd-kernel** | keep all in-container gates | **full suite, both arches, PR** — self-assembled image (this kernel + continuous userland) | Same gates on both arches per manifest; kernel-essential markers (boot, MACH, IOKit, KEXTD) must-pass everywhere; userland markers must-pass per arch-expectation. Non-gating on main/publish (kernel PRs gate; publish cascade unchanged). |
| **nextbsd-userland** | keep per-arch lanes + host-tests | **full suite, both arches, PR** — its own image (as today, boot_soft retired once the sentinel lands) | The 73 KB harness fork is deleted; entry point pins `nextbsd/nextbsd-ci`. On-image `run.sh` keeps living here (it's shipped *in the image* — correct) but gains the sentinel + exit-code contract. |
| **nextbsd** | keep full ISO+img build per arch | **live-ISO boot test only, both arches, PR** (mfsroot pivot + union + login). Disk `img-test` is **retired from main** and demoted to a PR check | The userland's img is a superset lane of the same rootfs, and the kernel lane boots the same kernel in a real image — re-running the identical disk boot in a third repo is the flake factory (#428: PASS-at-login-then-reset; #360's original arm64 disabling was this exact lane). Keep it **non-gating**; the live ISO is the only thing only this repo produces. |
| **nextbsd-kernel-extensions** | keep (2345-line workflow) | **restore kext-boot-test as a real PR job** — real NextBSD image, **both arches**, kext load/stat/unload per the per-arch kext manifest | Today the test exists in-repo and its workflow was deleted (#85→#87): kext bundles are currently **never** boot-verified. amd64: bochs/vbox/intel gfx; arm64: virtio-gpu trio; each with arch-expected outcomes. |
| **nextbsd-contrib** | keep (already target state) | — (sudo/zsh/pico are exercised by userland's boot lane on the layered image — #263) | No change. |
| **nextbsd-freebsd-compat** | keep build + collision/strip asserts | — (its presence is proven by the kernel/userland boot lanes that extract it) | srclist churn stops being “test” churn once markers come from the shared manifest. |
| **nextbsd-pkg** | keep packaging gates | **replace the FreeBSD-VM install-test with a NextBSD boot test**: boot the continuous image (qemu), `pkg create -r`/repo configure against the built flat repo, `pkg update && pkg install NextBSD-everything`, then a smoke exec of the installed programs from a login shell | The one repo where the “boot a real nextbsd vm image, not inside freebsd” demand changes behavior. Keeps the pre-publish “can't ship a repo that can't install itself” guarantee (nextbsd#370) while testing the real ABI. Also fixes the dead `nextbsd-redux` publish target (§6). |
| **drm-kmod** (fork) | keep build test | fold `kldload` verification into the kernel-extensions kext-boot lane (the kexts ship there; loading them in stock-VM FreeBSD is a different kernel than the one they bundle into) | Fork's own CI stays for upstream purposes only. |
| **nextbsd-ports** | none (vendored patches) | Mesa/libdrm are proven by the rpi5/desktop boot lane in nextbsd when that lands | No change for now. |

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
