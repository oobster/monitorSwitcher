# monitorSwitcher – independent code review


## Review C1

- Finished: 2026-11-03T10:48:18+01:00 (Europe/Ljubljana).
- Repository: `/Volumes/Ext/Git/monitorSwitcher`.
- Branch: `main`.
- **Last reviewed commit / full HEAD: `c3f2e60cbbb2ec5fc5d70619ef2ef52abf837a92`.**
- Scope: Current HEAD snapshot, focused on destructive processing, concurrency/cancellation, persistence/cloud and installer/update paths; not commit-by-commit review
- Base / merge base: not used; current-snapshot review on a clean branch, not an individual review of every historical commit.
- No uncommitted implementation changes at start or final verification. Only this review report was created; no source changes, commits, pushes, installs, or hardware operations.


Findings: 1 × P1, 1 × P2.


## Independent Codex findings


### C1-R1 · P1 · CLI public-key authorization permits unrestricted extra key lines


**Location:** `authorize-key.sh:23`.


**Related:** authorize-key.sh:6-10, MonitorSwitcher.swift:309-315


**Conditions:** Owner uses documented CLI authorize-key.sh with pasted public-key text containing an embedded newline. Attacker supplies two valid key lines; argument starts with ssh-ed25519.


**Impact:** Second key line is appended without forced command or restrict, granting full SSH account access to its holder instead of monitor-only control. UI path already flattens newlines, but CLI remains vulnerable.


**Reproduction:** Invoke authorize-key.sh with one quoted argument consisting of key A, newline, key B. Prefix check accepts it. The append creates restricted key A on first line and unrestricted key B on second. Isolated execution with synthetic key bodies returned 0 and printed success; authorized_keys contained the unrestricted second line. Substitute valid public keys for an authentication-level reproduction in a disposable account.


**Expected:** Reject multi-line input or safely normalize/validate exactly one public key before prefixing restrictions.


**Observed:** Entire raw argument interpolated after one set of restriction options.


**Evidence and execution limits:** Executed copy of actual shell script with only $HOME replaced by task-specific REVIEW_HOME to prevent touching real SSH settings. Synthetic key bodies used; no authentication attempted. Evidence: work/all-reviews/monitor-repro/result.json.


### C1-R2 · P2 · Delayed takeover retries outlive cable disconnect and can reclaim an absent laptop input


**Location:** `MonitorSwitcher.swift:83–87`.


**Related:** MonitorSwitcher.swift:187-188, MonitorSwitcher.swift:203-212


**Conditions:** Initial laptop takeover fails (Wi-Fi/server waking), retry is scheduled, then shared display is unplugged or laptop sleeps. Network returns before a later retry.


**Impact:** A stale takeover can switch monitor back to the now-disconnected laptop after the scheduled release already returned it to the server, leaving the shared display on the wrong/no-signal input.


**Reproduction:** Plug cable; induce failed attempts until retry chain is active. Unplug; allow scheduleRelease to run, then restore network before a subsequent scheduled takeOver attempt. Retry tests isClient/autoTakeover only; it issues macbook without checking display connection or cancellation generation. No later screen event necessarily schedules a release.


**Expected:** Cancel outstanding retry chain when disconnected/asleep, or revalidate connected/ownership state before each retry.


**Observed:** Retry closure calls takeOver recursively; disconnect handler cancels only release/pending evaluation work, not takeover retries.


**Evidence and execution limits:** Static temporal control-flow inspection; no hardware switching or UI execution.


## Checks and limitations


- CLI multiline input isolation; Confirmed unrestricted second output line; shell exit=0

- Syntax checks (no runtime execution): 6 shell.

- No real monitor/DDC, SSH connections, installs, updater execution, GUI windows, or authentication attempts.


Review focuses on the stated paths and cannot establish that other code is defect-free. Passing reproduction tests means the faulty behavior was reproduced, not that it was fixed. Static findings require independent integration validation.


## Claude validation – C1

For each finding record confirmed / refuted / needs further verification, supporting code/tests, checked commit, and whether newer changes make it stale. Preserve original Codex findings.


| ID | Status | Evidence / dokazi |
|---|---|---|

| C1-R1 | Pending | |

| C1-R2 | Pending | |


- **Verified commit:** `c3f2e60cbbb2ec5fc5d70619ef2ef52abf837a92` (Claude, 2026-11-03, personal account). Current HEAD = `c3f2e60` (identical to the reviewed commit); working tree clean except the untracked `reviews/` (this report). **Staleness:** none – no commits and no implementation changes after the review, both findings apply to the current HEAD.

| ID | Priority | Status | Evidence / executed scenario / result / verified commit |
|---|---|---|---|
| C1-R1 | P1 | **Confirmed** (executed test), with a limitation on exploitability | Archived `authorize-key.sh` run with a fake `$HOME` and two freshly generated throwaway ed25519 keys passed as ONE quoted argument `"$A\n$B"`: exit 0, prints "Key added: it can only switch the monitor.", file line 1 = `command="…/monitor-switch-ssh",restrict ssh-ed25519 … laptop-A`, line 2 = bare `ssh-ed25519 … attacker-B` (no options). `ssh-keygen -l -f` parses both lines as valid keys. Code: `authorize-key.sh:7` only checks the prefix, `:16` awk/`:17` grep work per line, `:23` interpolates the whole raw argument after one option set. Limitation: needs the server owner to paste multi-line text (attacker-supplied, or accidentally e.g. two own `.pub` files); if key A is already authorized, the multi-pattern `grep -qF` matches and B is NOT appended (scenario S3). UI path (`KeyStore.add`, `MonitorSwitcher.swift:309-315`) flattens newlines into the comment – not affected (static). Commit `c3f2e60`. |
| C1-R2 | P2 | **Confirmed** (executed simulation on the real extracted logic; no hardware) | Real `takeOver`/`release` (lines 81-97) and the whole `AutoTakeover` class (150-214) extracted verbatim into a SwiftPM harness with a virtual clock; only `run()` (ssh) is a stub with the same `working` guard and async completion. S3: network down at plug, unplug at 20 s, network back at 26 s → `release` at 27 s returns the monitor to `mini`, then the stale retry (attempt 4) at 29 s switches it to `macbook` while the laptop is disconnected; no later screen event corrects it. Additionally (S4, not in Codex's report): unplug at 3 s → `release` at 22 s is **silently dropped** by `run()`'s `guard !working` because a retry is in flight, and the retry at 29 s then claims the monitor. Controls S1/S2 (network up; network never returns) end on `mini`. Commit `c3f2e60`. |

### Claude – C1 verification details

- **Method:** read the code independently (`authorize-key.sh`, `monitor-switch-ssh`, `client/monitor-switch`, `MonitorSwitcher.swift` `SwitchModel`, `AutoTakeover`, `PowerWatcher`, `KeyStore.add`), then reproduced in an isolated copy from `git archive c3f2e60` at `/Volumes/Ext/Xcode/tmp/monitorSwitcher-c1-validation/src`. Scenarios written from scratch.
- **Harness:** `/Volumes/Ext/Xcode/tmp/monitorSwitcher-c1-validation/harness/r1-authorize-key.sh` (log `r1-run.log`) and SwiftPM package `/Volumes/Ext/Xcode/tmp/monitorSwitcher-c1-validation/harness/r2-takeover` (`gen.sh` extracts the real code into `Sources/R2/Extracted.swift`, removing only `private `; `Shims.swift` shadows `DispatchQueue`/`DispatchWorkItem`/`Date`/`NSScreen` with a virtual clock; log `r2-run.log`). Built with `swift build -j 4`.
- **Run excerpt:**
  ```text
  R1  PASS S1 control: 1 line, restricted
      2: ssh-ed25519 AAAAC3Nz…Ewp0Xo attacker-B        <- no command=/restrict
      PASS S2 BUG: script accepts multi-line input (exit 0)
      PASS S3 limitation: A already present -> B not appended
  R2  S3  t=27.0 run(release) OK -> mini ; t=29.0 run(macbook) OK -> macbook
          BUG REPRODUCED: final input macbook, expected mini, laptop connected=false
      S4  t=22.0 run(release) DROPPED (working) ; t=29.5 run(macbook) OK -> macbook
      SUMMARY bugs_reproduced=2 controls_failed=0
  ```
- **Not executed:** no real SSH authentication with the unrestricted key (no connections), no real `~/.ssh`, no DDC/monitor/USB, no `launchctl`, no GUI/app launch, no real sleep/wake (`PowerWatcher` path only read statically: during sleep `release` can also be dropped by `working`, the 8 s fallback then allows sleep without giving the monitor back). R2 timings use the client's `ConnectTimeout=5` as the failed-attempt duration; real Wi-Fi timing will vary, the window is ~45 s after a failed take-over.

### Summary of confirmed bugs and proposed fixes (Claude)

Order: C1-R1 first (security, public repo, one small shell change), then C1-R2.

1. **C1-R1 – `authorize-key.sh`:** reject any argument containing `\n` or `\r` (`[[ "$KEY" == *$'\n'* || "$KEY" == *$'\r'* ]] && exit 1`); validate exactly one key (`ssh-keygen -l -f /dev/stdin <<< "$KEY"` must yield exactly one line); rebuild the line from fields (`type body [comment]`) like `KeyStore.add`, and – for parity with the UI – refuse when the body already exists without restrictions. **Target test:** harness S2 must exit ≠ 0 and leave no line without `command=…,restrict` (currently fails: exit 0, 1 unrestricted line); S1 must still pass. Could be added to `scripts/test.sh` with a fake `$HOME`.
2. **C1-R2 – `MonitorSwitcher.swift` `SwitchModel.takeOver` / `AutoTakeover.evaluate`:** add a take-over generation (or cancellable `DispatchWorkItem`) that `evaluate()` invalidates when the shared display disappears (and `PowerWatcher` on sleep); in the retry closure check the generation **and** `AutoTakeover.sharedConnected()` before calling `takeOver`. Make `release` not silently droppable: if `working`, mark a pending release that runs from the current run's completion (and cancels further take-over retries). **Target tests:** harness S3 and S4 must end with `mini` (currently `macbook`); S1/S2 controls must stay `mini`.

#### Harness code (key parts)

```zsh
# r1-authorize-key.sh (excerpt)
SCRIPT="$BASE/src/authorize-key.sh"          # archived c3f2e60
ssh-keygen -q -t ed25519 -N '' -C laptop-A   -f "$WORK/keys/a"
ssh-keygen -q -t ed25519 -N '' -C attacker-B -f "$WORK/keys/b"
A="$(cat "$WORK/keys/a.pub")"; B="$(cat "$WORK/keys/b.pub")"
H2="$WORK/home2"; mkdir -p "$H2"
HOME="$H2" /bin/zsh "$SCRIPT" "$A"$'\n'"$B"; rc2=$?
unrestricted=$(/usr/bin/grep -c '^ssh-ed25519 ' "$H2/.ssh/authorized_keys")
ssh-keygen -l -f "$H2/.ssh/authorized_keys"   # both lines parse as keys
check "S2 BUG: script accepts multi-line input (exit 0)" '[[ $rc2 == 0 ]]'
check "S2 BUG: second key line has no forced command / restrict" '[[ $unrestricted -ge 1 ]]'
H3="$WORK/home3"; mkdir -p "$H3"; HOME="$H3" /bin/zsh "$SCRIPT" "$A"
HOME="$H3" /bin/zsh "$SCRIPT" "$A"$'\n'"$B"   # A present -> B not appended
```

```swift
// r2-takeover/Sources/R2/Shims.swift (excerpt) – shadows Dispatch/Date for the extracted real code
struct VTime { let t: Double
    static func now() -> VTime { VTime(t: Sim.now) }
    static func + (l: VTime, r: Double) -> VTime { VTime(t: l.t + r) } }
final class DispatchWorkItem { let block: () -> Void; var isCancelled = false
    init(block: @escaping () -> Void) { self.block = block }; func cancel() { isCancelled = true } }
final class DispatchQueue { static let main = DispatchQueue()
    func asyncAfter(deadline: VTime, execute item: DispatchWorkItem) { Sim.at(deadline.t) { if !item.isCancelled { item.block() } } }
    func asyncAfter(deadline: VTime, execute work: @escaping () -> Void) { Sim.at(deadline.t, work) } }
struct Date { let t: Double; init() { t = Sim.now }; init(t: Double) { self.t = t }
    static let distantPast = Date(t: -1e9); func timeIntervalSince(_ o: Date) -> Double { t - o.t } }
final class SwitchModel {          // stub keeps the real run() contract: `working` guard + async completion
    static let shared = SwitchModel()
    var isClient = true, autoTakeover = true, autoRelease = true, status = "Ready", working = false
    var networkUp = true, monitorInput: Target = .mini
    func run(_ arg: String, quiet: Bool = false, completion: ((Bool) -> Void)? = nil) {
        guard !working else { Sim.log("run(\(arg)) DROPPED (working)"); completion?(false); return }
        working = true; let ok = networkUp
        DispatchQueue.main.asyncAfter(deadline: .now() + (ok ? 0.5 : 5)) {   // ssh ConnectTimeout=5
            self.working = false
            if ok { if arg == "macbook" { self.monitorInput = .macbook }; if arg == "release" { self.monitorInput = .mini } }
            completion?(ok) } } }

// main.swift (excerpt)
func plug(at t: Double)   { Sim.at(t) { NSScreen.screens = [builtin, dell]; AutoTakeover.shared.schedule() } }
func unplug(at t: Double) { Sim.at(t) { NSScreen.screens = [builtin];       AutoTakeover.shared.schedule() } }
func network(_ up: Bool, at t: Double) { Sim.at(t) { SwitchModel.shared.networkUp = up } }
scenario("S3 release succeeds, then stale retry reclaims", control: false, expect: .mini) {
    resetWorld(networkUp: false); plug(at: 0); unplug(at: 20); network(true, at: 26) }
scenario("S4 release swallowed by in-flight retry", control: false, expect: .mini) {
    resetWorld(networkUp: false); plug(at: 0); unplug(at: 3); network(true, at: 26) }
```


## Fix verification – C1

Pending. No implementation fixes were requested or made. After separate authorization, record finding ID, fix commit, targeted check and independent Codex verification.

Fixes requested by the owner on 2026-11-03 23:05 ("fix everything except premakni.se and obal.si", "do not run any tests"). Made by Claude (personal account) on top of `c3f2e60`. **Per the owner's instruction no tests were run** – only compilation: `zsh -n authorize-key.sh scripts/test.sh` OK; `xcrun swiftc -parse-as-library -typecheck MonitorSwitcher.swift` OK; the extracted `TakeoverSequencer` block + `scripts/takeover-sim.swift` type-check together (`swiftc -typecheck`) OK. **Independent verification (Codex): pending.**

| ID | P | Fix commit | Fix | Target test (not run) |
|---|---|---|---|---|
| C1-R1 | P1 | `3b367e4` | `authorize-key.sh`: refuses `\n`/`\r`; rebuilds the line from fields (type, body, comment); body must match base64 ≥ 60 chars; `ssh-keygen -l -f` on a `mktemp` file must yield exactly one fingerprint; body already present with our forced command → "already added" (exit 0), present without restrictions → refused, unchanged (exit 1, parity with `KeyStore.add`). | `scripts/test.sh` section "authorize-key.sh (fake HOME)": throwaway ed25519 keys, temporary HOME; cases: one key restricted, same key again, A`\n`B and A`\r`B refused with nothing written, trailing newline refused, malformed body refused, glued second key never unrestricted, pre-existing unrestricted key unchanged. |
| C1-R2 | P2 | `3b367e4` | New `TakeoverSequencer` (Foundation-only, between `// >>> TakeoverSequencer` markers): retries carry a generation; `AutoTakeover.evaluate` (display gone), `release()` (unplug and sleep) and auto-release off all invalidate it; every attempt re-checks `autoTakeover` + `sharedConnected()`; a release while `working` is queued and run from `run()`'s completion (`runFinished()`), its completions called once; a new plug-in before the queued release drops it (newest intent) and calls the waiters. | `scripts/test.sh` section "take-over / release order": extracts the real block, builds it with `scripts/takeover-sim.swift` (virtual clock, `run` with the app's busy/5 s-timeout contract). Scenarios: S3 (unplug at 20 s, no claim afterwards, ends `mini`), S4 (release during an attempt queued, runs once, ends `mini`), sleep release stops retries, re-plug before queued release, controls (net up; Wi-Fi back → retry claims; gives up after 6). |

Claude's choices: one commit for both findings (the test script holds both tests); errors of `authorize-key.sh` now go to stderr; a trailing newline in the argument is refused too (strict "single line"); the old line-number harness `/Volumes/Ext/Xcode/tmp/monitorSwitcher-c1-validation/harness/r2-takeover/gen.sh` no longer matches the source (lines moved) – the in-repo simulation replaces it; cancelling retries also happens on short display blips (only matters if an attempt fails during a blip, then no retry). No version bump, no tag, no build, no install.

### Test results (2026-11-04)

- **Claude, 2026-11-04** (on `1e6d35b`, fixes in `3b367e4`): `scripts/test.sh` → **38 passed, 0 failed** (includes the sections "authorize-key.sh (fake HOME)" and "take-over / release order"). No UI, no monitor, no live services.
- **Owner decisions:** none recorded for monitorSwitcher in this round; Claude's choices above (strict single-line argument, retries cancelled on short display blips) remain open in HANDOVER (item 4).
- **Not done:** version bump, tagged build, install – after the owner's confirmation. Independent Codex verification: pending.

### Owner decisions (2026-11-04) and follow-up

- **Trailing line break:** the owner decided that `authorize-key.sh` drops a single line break at the very end (`\n` or `\r\n`) silently; every other `\n`/`\r` (inside the key, a second trailing one, several keys) is still refused, and exactly one key (`ssh-keygen -l`) is still required. Implemented on top of `12bb290`; decision record `decisions/2026-11-04-authorize-key-trailing-newline.md`.
- **Retries cancelled on short display blips:** confirmed by the owner, unchanged; decision record `decisions/2026-11-04-takeover-cancel-on-blip.md`.
- **Tests (Claude, 2026-11-04):** `scripts/test.sh` → **43 passed, 0 failed**. The "trailing newline: refused" case was replaced by: one trailing `\n` accepted and added exactly with the forced command + `restrict`; one trailing `\r\n` accepted the same way; two trailing `\n`, a bare trailing `\r`, a `\n` inside one key and two keys plus a trailing `\n` refused with nothing written. Fake HOME and fake `m1ddc`; no windows, no monitor, the real `~/.ssh` untouched.
- HANDOVER item 4 (C1 choices) removed. Still no version bump, tagged build or install; independent Codex verification still pending.


## Navodilo za Claude / Claude handoff

```text
V repozitoriju /Volumes/Ext/Git/monitorSwitcher preberi reviews/code-review.md, krog C1. Pregledani commit je c3f2e60cbbb2ec5fc5d70619ef2ef52abf837a92; takrat je bilo implementacijsko drevo čisto.

Primerjaj trenutni HEAD in nepotrjene spremembe s pregledanim stanjem. Neodvisno preveri vsako ugotovitev C1-R1 do C1-R2 ter v razdelek Claude validation dodaj potrjena, ovržena ali potrebuje dodatno preverjanje. Navedi dokaze iz kode, konkretne reprodukcijske rezultate in preverjeni commit; posebej označi zastarele ugotovitve. Ne zamenjuj statične sledi z izvedenim integracijskim testom.

Ohrani prvotne ugotovitve in zgodovino. Povzemi potrjene napake in predlagaj popravke. Kode, testov in konfiguracije še ne spreminjaj; dopolni samo poročilo. Ne commitaj, pushaj, nameščaj ali kliči živih zunanjih storitev. Pri Apple projektih uporabi razpoložljivo Xcode podporo, če je dejansko na voljo, in spoštuj pravila za simulatorje/naprave. Pri integracijskih scenarijih uporabi sintetične podatke, stub ali staging po ustreznem dovoljenju.
```

