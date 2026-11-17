Work belongs here once its objective, context, constraints, and validation expectations are sufficiently clear for Astra or another implementation session.

Ideas can remain in the [[Idea Inbox]] until they are ready. Upstream pull requests must remain self-contained, with implementation documentation in the appropriate repository directories.

## Session handoff — 2026-11-17

Status meanings: **Ready** = sufficiently defined; **In progress** = implementation or validation underway; **Upstream review** = submitted and awaiting integration; **Done** = the stated completion criteria are satisfied. A working local build or an open PR does not complete an upstream-integration objective.

GitHub state and local worktrees were checked on November 17. Upstream and fork `main` are both at [8c48cfe](https://github.com/Gugic/fanadapter/commit/8c48cfe422bae50b96b04b9c8de813d434e0bd54); all four PRs below remain open. Their corresponding local branch heads match the PR heads, and the four worktrees are clean. The local branch named `main` is older; use verified upstream state when resuming. Results for those four PRs are recorded session evidence, not newly rerun tests on November 17. The pin-audit section records its own November 17 validation and adds a fifth worktree. The latest published firmware remains [0.6.2](https://github.com/Gugic/fanadapter/releases/tag/firmware-v0.6.2).

### STM32H743VIT6 / WeAct V1.2 pin audit — Ready

**Ready for private review; submission gate:** the owner requested review with two other sessions before deciding what to submit. The documentation/tooling branch is complete and pushed, but **no PR, including a draft, is open**. Do not open one as an automatic next step.

- **Objective/reason:** review a bidirectional firmware-function ↔ physical-contact audit before corrected V0 routing decisions. Separate MCU capabilities, WeAct wiring and actual firmware use; avoid treating a source/drawing overlap as an observed malfunction.
- **Changed:** source-pinned `breadboard-v1` JSON profile, all 92 numbered header contacts and 100 MCU package contacts, generated Markdown, lookup/validation tooling and two native CubeMX references. README/AGENTS documentation is synchronized; runtime firmware is unchanged. Branch [`audit-stm32-weact-v1.2`](https://github.com/EpiJunkie/fanadapter/tree/audit-stm32-weact-v1.2), head [4a95c9a](https://github.com/EpiJunkie/fanadapter/commit/4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee), based on upstream `8c48cfe`.
- **Verified/limits:** eight regression tests and source/reference/coverage checks pass; regeneration is clean; both required queries resolve P1:30 / C8 / PC8 / TIM3_CH3 / microSD D0. Both `.ioc` files reopen/save byte-identically with CubeMX 6.18.1 CLI. No GUI inspection, new firmware build or electrical bench check; analog placeholders in the annotated `.ioc` retain labels only. First module V1.2 is owner-confirmed; the second revision and individual contact mappings remain unverified. F1 is confirmed uncorrected in hardware/design; dedicated handbrake testing has not occurred.
- **Next:** review the [proposed-PR wiki page](https://github.com/EpiJunkie/fanadapter/wiki/STM32H743VIT6-and-WeAct-V1.2-Pin-Audit) and branch with the two other sessions, resolve feedback, then let the owner decide whether to submit. PWM relocation, compatibility strategy, V0 routing and other hardware features remain outside this branch.

### STM32 startup reset diagnostics — Upstream review

**Blocker:** [upstream #64](https://github.com/Gugic/fanadapter/pull/64) awaits integration. Coordinate its firmware version change with #66 when merging the sibling branches.

- **Objective/reason:** preserve reset-cause evidence for later console inspection, including the DFU investigation, without changing the USB/bootloader handoff.
- **Changed:** capture/clear reset flags early, retain the snapshot in RAM, report flags/raw value/uptime in the banner and after `version`, and document interpretation. Branch [`add_reset_flags_report`](https://github.com/EpiJunkie/fanadapter/tree/add_reset_flags_report), commit [50389a6](https://github.com/EpiJunkie/fanadapter/commit/50389a6c3239341d7f27b47ea60cfcb8b8c5a20c), identifies as 0.6.3.
- **Verified:** firmware CI build passed; local build and formatter checks passed. Bench checks covered power/software/external resets, report replay, reconnect and configuration preservation. Final report-prefix wording was rebuilt/formatter-tested but not reflashed for another bench round. Watchdog, controlled brownout and low-power reset injection were not tested.
- **Next/completion:** resolve review and integrate with a consistent release version; confirm the resulting build. This is diagnostics, not a DFU fix.

### Webconfig dependency consolidation and local tooling — Upstream review

**Blocker:** [upstream #65](https://github.com/Gugic/fanadapter/pull/65) awaits integration; its recorded CI checks are green.

- **Objective/reason:** consolidate the compatible webconfig Dependabot updates and make local validation comparable to GitHub Actions.
- **Changed:** Tailwind 4/Vite 8/Vitest 5/TypeScript 6 migrations, Node 26.12.0 pin, Docker/Make development and preview commands, and four simulated production-browser scenarios. Branch [`consolidate-webconfig-dependencies`](https://github.com/EpiJunkie/fanadapter/tree/consolidate-webconfig-dependencies); implementation [fd8ac88](https://github.com/EpiJunkie/fanadapter/commit/fd8ac88c63d97eff83f4108b58eeda36bc30a33f), head [32c0e46](https://github.com/EpiJunkie/fanadapter/commit/32c0e46c5f584a0a060ea89f404e49df2b2b4183). The full dependency review now lives in the PR description's expandable section; `DEPENDENCY_REVIEW.md` was deliberately removed. Development instructions remain in `webconfig/README.md`.
- **Verified:** locked installs and checks on macOS arm64, Docker Linux arm64 and CI Linux x64; 26 unit tests and four browser scenarios passed. User bench results are summarized under [[Shared Investigations]]. The audit snapshot had zero high/critical findings, with ten moderate development-package entries from one minimatch advisory; it was not a completely clean audit.
- **Constraints:** TypeScript 7 and Actions-version PRs #46–#50 remain outside this consolidation. No forced major dependency override or weakened audit gate. The tested throttle failure also occurred on published main and is addressed by #66.
- **Next/completion:** integrate #65, then update #66/#67 from upstream and rerun their checks. Reconcile the superseded webconfig Dependabot PRs while retaining the deferred TypeScript work. Confirm the deployed bundle with a short connection/edit/output smoke test.

### TinyUSB receive fix and webconfig error reporting — Upstream review

**Blockers:** [upstream #66](https://github.com/Gugic/fanadapter/pull/66) awaits integration; its webconfig audit fails on inherited Vite/Zod advisories addressed by #65. Firmware CI passed. Merge #65 and update this branch to clear the dependency blocker.

- **Objective/reason:** stop CDC command corruption at 64-byte boundaries and prevent rejected firmware commands from appearing successful in the UI.
- **Changed:** narrow backport of the existing TinyUSB upstream receive-accounting fix, verified build-time patching and six sanitizer regression tests; typed rejected-command errors; an immediate accessible dialog with bounded diagnostics, copy support and an editable GitHub issue draft. Expected connection failures instead show troubleshooting guidance. Branch [`fix-usb-receive-errors`](https://github.com/EpiJunkie/fanadapter/tree/fix-usb-receive-errors); firmware [0ea861f](https://github.com/EpiJunkie/fanadapter/commit/0ea861fe32b64be3b86ff4a945985acf94243efd), webconfig/head [3982bfe](https://github.com/EpiJunkie/fanadapter/commit/3982bfec0dd6698855cf558e9230597436eb58ee).
- **Verified:** local 0.6.4 build, six ASan/UBSan tests, 53 webconfig unit tests and production-browser checks on main's and #65's dependency sets. All 33 read-only hardware boundary probes produced one valid reply with unchanged configuration. User delete/add → Save → Reboot tests, wheelbase/Fanatec Windows app checks and standalone GT7 use passed.
- **Constraints:** 0.6.4 was a **local binary selected in upstream Pages**, not an upstream release offered by Latest. USB packet delivery was inferred from boundary/driver evidence, not captured on the bus. No quantitative latency or timed soak claim; no separate full-power-removal delete/re-add sequence recorded. The suspected brake-axis-0 defect was not reproduced and was withdrawn. Do not duplicate it as an open bug. This branch does not include #64 merely because its version number is higher.
- **Next/completion:** resolve review/version integration, retain the user's PR screenshots, integrate, and verify the published firmware/Pages artifacts and a short smoke test. Detailed evidence remains in the branch's `firmware-stm32/PORT-STATUS.md`; do not replace it with wiki-only implementation documentation.

### Floating Live outputs panel — Upstream review

**Blockers:** [upstream #67](https://github.com/Gugic/fanadapter/pull/67) awaits integration and the same inherited audit fix from #65.

- **Objective/reason:** keep transmitted output readouts visible while scrolling to Sequential/Test axes in a short window.
- **Changed:** compact existing telemetry card with CSS sticky positioning; one resize observer measures header/card heights and cleans up on tab exit; keyboard scroll margins account for both sticky layers. Branch [`sticky-live-outputs`](https://github.com/EpiJunkie/fanadapter/tree/sticky-live-outputs), commit [2b0abcb](https://github.com/EpiJunkie/fanadapter/commit/2b0abcb2c0cc902c37ed270589bf5cac187c2df4). No new telemetry subscription or scroll-triggered commands.
- **Verified:** 26 tests, lint/types/build; simulated Chromium checks at five sizes (including 640×360 and 375×667) for scrolling, resize, live updates, keyboard visibility, dialog stacking and tab remount. Combined #65+#66 compatibility passed. On November 17 the user accepted the behavior and reported adding screenshots to the PR description.
- **Next/completion:** update after #65, rerun checks, resolve review and integrate. Preserve the user-edited PR description. No additional local bench round is currently requested.

### Expanded simulated browser tests — Ready

**Scheduling dependency:** use #65's browser infrastructure and #66's new error behavior; wait for the current PRs to settle as agreed. #67 and DFU debugging are not functional prerequisites. Tracked in [fork issue #2](https://github.com/EpiJunkie/fanadapter/issues/2).

- **Objective/reason:** convert the three deferred automation improvements into repeatable regression coverage: stateful persistence/readback, Listen capture/connection recovery, and firmware-dialog workflows.
- **Current state:** issue created; no implementation branch. Existing browser fixture acknowledges edits without retaining them, and its firmware test forces an unavailable manifest. Existing firmware-helper and #66 transport/error unit tests already cover lower-level behavior and should be reused.
- **Constraints/validation:** simulate all serial/USB/download interactions; assert visible outcomes, accepted/rejected changes, retry/reconnect and command counts against the production bundle. Do not open a real board, flash hardware or submit an external issue. Run the resulting suite on host/Docker/CI. Full cases and acceptance criteria are in issue #2.
- **Next/completion:** after the baseline settles, create a separate worktree/PR, enhance the fixture and implement the three groups; complete when integrated tests pass in the supported local/CI paths.

### Opt-in physical hardware smoke runner — Ready

**Scheduling dependency:** follow #65's tooling baseline and the current PR integration work. This is separate from simulated test issue #2. Tracked in [fork issue #1](https://github.com/EpiJunkie/fanadapter/issues/1).

- **Objective/reason:** make real WebSerial identity, telemetry and connection-cleanup checks repeatable without silently involving hardware in ordinary tests.
- **Current state:** scope recorded in the issue; `npm run test:hardware` was proposed, not implemented.
- **Constraints:** explicit opt-in; visible host Chromium/Edge, one worker/no automatic retries, dedicated ignored profile and stable origin; operator selects the intended board. Initial scope is queries and temporary telemetry only. No configuration writes, Save, output control, reboot or flashing. Existing simulated tests must not simply be switched onto a real port. An explicitly requested run with no board must not report success.
- **Validation/next:** implement separately after baseline integration; record browser/OS/app/firmware/device identity and results, including cancellation and reconnect. Finish when documented supervised runs pass and ordinary tests/hosted CI remain hardware-free.

### Intermittent DFU-entry USB disappearance — Ready

**Blocked by an explicit scheduling decision:** on November 17 the user deferred investigation until the open PRs are merged/closed. Resume only after that gate and the user's readiness to run the bench. [Upstream issue #63](https://github.com/Gugic/fanadapter/issues/63) remains open; no fix branch exists.

- **Objective/reason:** explain and correct software DFU entry that sometimes leaves neither application USB nor ROM DFU enumerated.
- **Evidence:** reproduced without a browser or flash programming on official 0.6.2 and diagnostic 0.6.3; a full power cycle recovered operation. Successful flashing after manual BOOT0 entry does not establish reliable software entry. #64 provides reset evidence, not a fix. The user now has an STLINK-V3SET; no SWD session was performed here.
- **Constraints:** root cause remains unresolved; do not assume the receive fix or new webconfig caused/fixed it. Preserve the failed state before reset/download. Power, peripheral connections, host behavior and bootloader execution remain possible factors.
- **Next/validation:** once resumed, establish the merged firmware and wiring baseline, reproduce, attach SWD without resetting/downloading, and compare execution/fault/clock/power state with a successful entry; consider the isolated-peripheral and waveform checks already described in #63. A fix needs controlled repeated entry/return tests and a separate reviewed implementation.

### Existing calibration-slider and firmware-dialog focus defects — Ready

**Scheduling:** separate follow-up after the current webconfig PRs settle; not a dependency-migration regression. Evidence is preserved in [#65's dependency review](https://github.com/Gugic/fanadapter/pull/65); no fix branch exists.

- **Objective/reason:** commit both changed deadzone endpoints coherently when thumbs cross, and return keyboard focus to the Flash control when its dialog closes.
- **Observed:** crossing `[16384, 32768]` to expected `[32768, 47488]` produced stale full-binding writes ending at `[16384, 47488]`; the externally controlled firmware dialog leaves focus on the body after Escape because it has no Radix trigger. Both reproduced on the baseline and updated dependencies. #66's error-dialog focus work is a different dialog.
- **Next/validation:** reproduce on the integrated baseline, add focused regressions for the actual binding/readback and keyboard focus, and implement narrowly scoped fixes in separate PR work. Do not encode the known defects as passing expectations.

## Recent work

These **Done** milestones describe completed session outcomes; upstream integration remains pending in the entries above.

- **Done — pin-audit review artifacts prepared.** The [fork branch](https://github.com/EpiJunkie/fanadapter/tree/audit-stm32-weact-v1.2) and [[STM32H743VIT6 and WeAct V1.2 Pin Audit]] handoff are published. This completes preparation only; private review and the submission decision remain queued above. No PR was opened.
- **Done — compatibility and receive-fix bench validation for the recorded setup.** Connection recovery, saved-setting power-cycle persistence, development refresh and production preview checks passed; later local 0.6.4 pedal mapping/persistence and wheelbase/GT7 checks passed. [#65](https://github.com/Gugic/fanadapter/pull/65), [#66](https://github.com/Gugic/fanadapter/pull/66). Different test rounds had different coverage; see [[Shared Investigations]] rather than assuming every procedure was repeated on every firmware.
- **Done — floating-panel user acceptance and local-preview cleanup.** User reported successful testing and added screenshots to [#67](https://github.com/Gugic/fanadapter/pull/67). Preview processes on ports **14174 and 14176** were stopped; no listeners remained when rechecked November 17. Worktrees and builds were retained.
- **Done — review record and follow-up tracking.** Dependency rationale moved into [#65](https://github.com/Gugic/fanadapter/pull/65)'s expandable description rather than a permanent repository artifact. Fork issues [#1](https://github.com/EpiJunkie/fanadapter/issues/1) and [#2](https://github.com/EpiJunkie/fanadapter/issues/2) preserve the two distinct test follow-ups. These tracking/documentation steps do not mean the runners are implemented.

### Local resumption references

Working root: `/Users/epijunkie/Source/Gugic/`.

| Directory | Checked-out branch / purpose |
| --- | --- |
| `fanadapter` | `update_webconfig` at upstream baseline `8c48cfe`; `add_reset_flags_report` also exists locally but is not checked out |
| `fanadapter-webconfig-maintenance-2026-11-07` | `consolidate-webconfig-dependencies` / #65 |
| `fanadapter-usb-receive-fix-2026-11-12` | `fix-usb-receive-errors` / #66 |
| `fanadapter-sticky-live-outputs-2026-11-13` | `sticky-live-outputs` / #67 |
| `fanadapter-pin-audit-2026-11-17` | `audit-stm32-weact-v1.2` / private review; no PR |

The preview URLs are historical, not running services. Recheck remote heads/status before resuming. Keep upstream PRs self-contained and preserve user-added screenshots. Current implementation docs are in each branch's README/PROTOCOL/PORT-STATUS files; this notebook is a handoff, not a replacement.

[[Home]]
