# STM32H743VIT6 and WeAct V1.2 Pin Audit

This proposed contribution documents the current firmware and module wiring so a reviewer can answer both questions: **given a firmware function, where can I probe it; given a physical header contact, what is wired there and what does the firmware do with it?**

**Prepared for private review, 17 November 2026.** The completed branch is pushed to the fork. **No GitHub PR, including a draft, has been opened.** The owner will review this branch/page with two other sessions before deciding what to submit upstream. This is documentation and small audit tooling; runtime firmware is unchanged.

## Review references

| Item | Reference |
| --- | --- |
| Audited upstream base | [`8c48cfe422bae50b96b04b9c8de813d434e0bd54`](https://github.com/Gugic/fanadapter/commit/8c48cfe422bae50b96b04b9c8de813d434e0bd54), fetched from Gugic/main |
| Pushed topic branch | [`EpiJunkie/fanadapter:audit-stm32-weact-v1.2`](https://github.com/EpiJunkie/fanadapter/tree/audit-stm32-weact-v1.2) |
| Review commit | [`4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee`](https://github.com/EpiJunkie/fanadapter/commit/4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee) |
| Complete comparison | [Base → audit branch](https://github.com/EpiJunkie/fanadapter/compare/8c48cfe422bae50b96b04b9c8de813d434e0bd54...audit-stm32-weact-v1.2) |
| Generated pin table | [firmware-stm32/PIN-AUDIT.md](https://github.com/EpiJunkie/fanadapter/blob/4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee/firmware-stm32/PIN-AUDIT.md) |
| Maintenance, scope and source method | [pin-audit/README.md](https://github.com/EpiJunkie/fanadapter/blob/4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee/firmware-stm32/pin-audit/README.md) |
| CubeMX provenance and reopen results | [cubemx/README.md](https://github.com/EpiJunkie/fanadapter/blob/4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee/firmware-stm32/cubemx/README.md) and [validation.json](https://github.com/EpiJunkie/fanadapter/blob/4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee/firmware-stm32/cubemx/validation.json) |

Local worktree: `/Users/epijunkie/Source/Gugic/fanadapter-pin-audit-2026-11-17`.
The original checkout remains on `update_webconfig`; other worktrees and the existing `schematics_folder_structure` stash were preserved. The pre-existing local `pin_audit` branch was not repurposed.

## What changes

- **Separate maintained JSON layers:** STM32H743VIT6/LQFP100 capabilities; physical WeAct V1.2 wiring; and the actual source-pinned Fanadapter assignments under stable profile **`breadboard-v1`**. GPIO names join the records; `(header, pin)` identifies contacts. Power, ground, reference, battery and reset contacts are explicit non-GPIO records.
- **Complete declared scope:** all **92 numbered header contacts** (P1/P2: 44 each; P3 SWD: four), all **100 MCU package contacts / 82 GPIO identities**, and **19 explicitly configured application GPIOs plus PH0/PH1 HSE**. Onboard camera/TFT/USB/microSD connectors, bridges and the TP1 camera test point are distinguished from expansion headers. Unnumbered rear markings do not become invented header contacts.
- **Generated Markdown and bidirectional CLI lookups:** the header table begins with physical contact/silkscreen, then MCU pin, onboard connections, firmware use, planned V0 routing and evidence. All V0 routing remains pending; PC8 explicitly awaits a V0 pin choice. The firmware README links this table and replaces its overly broad “nothing collides” claim with the evidenced shared-wiring qualification.
- **Two genuine CubeMX references:** bare defaults saved as `STM32H743VIT6.stock.ioc`, with an annotated copy `STM32H743VIT6.weact-v1.2.ioc`. Both were reopened/saved through native STM32CubeMX **6.18.1**, MCU database **DB.6.0.181**. Selected firmware-package metadata is **STM32Cube FW_H7 V1.13.0**; no package installation or code generation was needed.

**CubeMX annotation limitation:** unassigned-pin labels were discarded during a trial load/save. The WeAct reference therefore uses `GPIO_Analog` placeholders solely to retain its 82 physical-net labels. They are not reset defaults, selected board interfaces or Fanadapter operating modes. Full shared nets, bridge conditions, non-GPIO contacts and actual firmware assignments remain in the JSON. Do not generate firmware from these references.

## Findings

| Verified source/drawing finding | Meaning for review |
| --- | --- |
| **P1 pin 30 (`C8`) → PC8, MCU pad 65 → TIM3_CH3 handbrake PWM**; the board also connects it through R26 to **microSD D0 / U6 pin 7** | Required forward/reverse example passes. Dedicated handbrake use and SD use cannot be treated as independent wiring; no replacement pin is selected here. |
| **PE3 plus PB7, PB0, PB1, PE1 and PD13** are initialized and toggled by the heartbeat/fatal-error paths | PE3 is the intended active-high transistor-driven LED. The other five are real output reservations, not available pins just because they were bring-up candidates. |
| **PD13 / P1 pin 35** reaches QSPI flash IO3; **PB7 / PE1** reach camera VSYNC / D3 | Additional heartbeat activity shares these onboard nets. This establishes wiring, not an observed flash/camera failure. |
| **PA4** DAC X reaches camera HSYNC; **PC6/PC7** sequential outputs reach camera D0/D1 | Include these overlaps when choosing future routing. The application does not initialize the camera. |
| Labels **C2/C3** reach physical **PC2_C/PC3_C** pads | Preserve the package-pad names and internal analog-switch constraints despite normalized logical GPIO join keys. |
| Actual USB configuration is **PA11/PA12 FS device**, **PB14/PB15 HS controller with embedded FS PHY as host**; **PA9/PA10 remain USART1** while USB is mounted | Source macros/init override several stale reversed comments. WeAct’s `USB1_DN/DP` net names do not identify STM32 controller numbers. |

All findings are tied to the audited source or pinned WeAct drawings in the repository artifact. They do not establish electrical continuity on either assembled module or a malfunction caused by a shared connection.

## Reproduction and verification

From the audit worktree root:

```sh
python3 firmware-stm32/pin-audit/generate.py
python3 firmware-stm32/pin-audit/generate.py --check
python3 -m unittest discover -s firmware-stm32/pin-audit -p 'test_*.py'
git diff --exit-code -- firmware-stm32/PIN-AUDIT.md

python3 firmware-stm32/pin-audit/generate.py --function handbrake-pwm
python3 firmware-stm32/pin-audit/generate.py --contact P1:30
```

Recorded results:

- **Pass:** 92 unique `(header, pin)` contacts with complete declared header coverage; 100 MCU positions; resolved GPIO/package, board-source and firmware-source references; audited firmware file inventory/hashes; current generated Markdown.
- **Pass:** eight regression tests, including missing/duplicate contacts, dangling references, a missing firmware role, stale source evidence, both required lookup directions, heartbeat membership, special C-pad identity and a non-GPIO VREF+ lookup.
- **Pass:** regeneration after committing left a clean diff. Runtime source, includes and PlatformIO configuration were unchanged.
- **Pass:** both required queries produce P1:30 / C8 / PC8 / TIM3_CH3 / MicroSD_D0; capabilities separately show TIM3_CH3 AF2 and SDMMC1_D0.
- **Pass:** all 100 package identities and signal lists were independently compared with the installed, hash-matched ST MCU XML. Header GPIO/contact/silkscreen identities agree with CubeMX annotations.
- **Pass:** CubeMX CLI reported `OK` for all four final load/save operations; both reference files saved **byte-identically** after reopening. Exact hashes and versions are recorded with the implementation.

The Python checks require only the standard library. CubeMX reopen reproduction commands are in its README. The source-hash check intentionally fails after a firmware change until the audit is reviewed/refreshed; replacing hashes alone is not a source review.

## Limits and open bench questions

- **No interactive CubeMX GUI inspection** was performed; reopen/save validation used the native quiet CLI. Reviewers can inspect both files visually before deciding on submission.
- **No new firmware build, flashing or electrical/continuity test** was performed for this documentation branch. Application paths, diagnostics and conditions were source-audited; vendor HAL/startup defaults were not exhaustively audited, and the baseline leaves PlatformIO framework/platform versions unpinned.
- The owner directly observed **1.2** under the first module’s LCD, right of the ribbon slot. That confirms its revision. **Individual pin continuity, fitted solder bridges/components and the second module’s revision remain unconfirmed.**
- The owner confirmed **F1 protection is still uncorrected on the physical carrier and in the design**, and **dedicated handbrake testing has not occurred**. Those are retained facts, not assumptions that USB pedal operation validated protection or the handbrake port.
- Effects of PC8/SD and heartbeat/flash/camera sharing remain untested. A shared connection is not proof of an observed malfunction.

## Scope held for later work

PWM replacement-pin selection, compatibility with existing breadboard wiring, corrected V0 routing, `schematics/` documentation reorganization and a webconfig pin explorer remain follow-ups. The profile/data model leaves room for those decisions without introducing another profile/build now. DFU debugging stays separately deferred until the outstanding PRs are resolved.

## Review log

### ChatGPT review · 17 November 2026

Reviewed audit commit [`4a95c9a`](https://github.com/EpiJunkie/fanadapter/commit/4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee) against upstream firmware [`8c48cfe`](https://github.com/Gugic/fanadapter/commit/8c48cfe422bae50b96b04b9c8de813d434e0bd54). All eight tests passed in a clean Linux checkout, the generated table matched, and both handbrake lookups returned the same record. The firmware and WeAct V1.2 schematic support PC8 sharing microSD D0 and heartbeat PD13 sharing QSPI flash IO3. Physical continuity and behavior remain open bench questions.

| Open finding | Reproduction | Acceptance check |
| --- | --- | --- |
| Windows-style checkout | A clean Linux clone with `core.autocrlf=true` failed the source hash check. The inventory also compares native path strings with slash-separated JSON paths. Native Windows execution remains unverified. | A clean CRLF checkout passes, a substantive firmware edit still fails, and Windows path separators resolve correctly. Record the platform tested. |
| CubeMX onboard-net labels | Changing PD13 from `QSPI_BK1_IO3` to `QSPI_BK1_IO2` in a disposable copy of the JSON and regenerating Markdown still passed validation and all eight tests. The IOC still said IO3. The reviewed commit correctly says IO3. | Compare each represented onboard net in the annotated IOC label with the JSON. The deliberate PD13 mismatch must fail after regeneration. Restoring IO3 must pass. |
| Non-GPIO function lookup | `--function reset-and-rom-entry` reported an unknown function even though the profile declares that ID. | Return the role and its cited evidence, with an empty contact list when no GPIO is assigned. |

**Review order.** The IDE session should push the corrections to the existing audit branch and append the new commit and regression results here. Copilot should then review that exact commit against the original upstream baseline and append its findings under a separate dated heading on this page. Keep the original review tied to the commit it examined.

### IDE corrections and validation · 17 November 2026

The three findings above are addressed in follow-up commit
[`2ab1d28e97cc2c90bdbbd694e47e638eaab3168b`](https://github.com/EpiJunkie/fanadapter/commit/2ab1d28e97cc2c90bdbbd694e47e638eaab3168b)
on the same fork branch, `audit-stm32-weact-v1.2`.
[Corrections since the reviewed commit](https://github.com/EpiJunkie/fanadapter/compare/4a95c9a8c61919d9d5ffdd370eb6b8ae3d7020ee...2ab1d28e97cc2c90bdbbd694e47e638eaab3168b) ·
[Complete contribution against the original upstream base](https://github.com/EpiJunkie/fanadapter/compare/8c48cfe422bae50b96b04b9c8de813d434e0bd54...2ab1d28e97cc2c90bdbbd694e47e638eaab3168b).
The original review remains tied to `4a95c9a`; its findings describe that commit.
**No GitHub PR or draft has been opened.**

| Finding | Correction and verified result |
| --- | --- |
| Checkout portability | Firmware and `.ioc` hashes normalize only CRLF → LF; other bytes remain significant. Inventory paths use repository-relative forward slashes, text reads use explicit UTF-8, and unchanged Markdown retains its checkout bytes. Clean LF and CRLF clones of this exact commit both pass `--check`, all 15 tests and clean regeneration. A substantive `src/main.c` edit fails in each clone; restoring the source passes. |
| CubeMX onboard nets | All 41 net-bearing annotations are checked against the board JSON, with explicit `_VIA_SB<n>` suffix handling. The regression changes only PD13's JSON net from `QSPI_BK1_IO3` to `QSPI_BK1_IO2` in a disposable copy and directly regenerates Markdown; validation rejects the net disagreement despite a current table. Restoring IO3 passes. The published mapping and `.ioc` files remain unchanged. |
| Non-GPIO roles | `--function reset-and-rom-entry` now returns the declared role and source evidence with empty physical-contact, package-contact and onboard lists. Tests cover all three declared non-GPIO roles and require genuinely unknown IDs to remain errors. |

**Validation environment:** macOS **26.7.1 ARM64**, Python **3.15.2**, Git **2.50.1 (Apple Git-155)**. Two fresh local Git clones used `core.autocrlf=false` / `core.eol=lf` and `core.autocrlf=true`, respectively. Physical LF/CRLF bytes were verified in **31 files per clone**: all audited firmware files, four maintained JSON files, both `.ioc` references and the generated Markdown. The complete **15-test suite**, `generate.py --check`, regeneration, empty `git diff --exit-code` and clean `git status --porcelain` passed in both clones. The existing worktree also passed the suite and regenerated without a diff. No firmware source or electrical mapping changed.

Windows drive/backslash paths were exercised through `PureWindowsPath`, including matching the JSON inventory and resolving slash-separated JSON paths. **Native Windows and Linux were not run for this follow-up.** The earlier Linux result belongs to the original review above. No new CubeMX reopen, GUI inspection or hardware test was performed; historical CubeMX byte-identical reopen evidence is preserved, and role-only LED/button/oscillator annotations are not represented net-name checks. The existing continuity, board-population, F1 and handbrake limitations remain open.

**Next action:** give Copilot exact commit `2ab1d28e97cc2c90bdbbd694e47e638eaab3168b` and upstream baseline `8c48cfe422bae50b96b04b9c8de813d434e0bd54`, then append its review separately. Submission remains the owner's decision after private review.

### ChatGPT verification of corrections · 17 November 2026

Independently verified [`2ab1d28`](https://github.com/EpiJunkie/fanadapter/commit/2ab1d28e97cc2c90bdbbd694e47e638eaab3168b) in two fresh Linux checkouts, one LF and one CRLF. All 15 tests and `generate.py --check` passed in each. Regenerating the Markdown left both checkouts clean.

Both checkouts rejected a change to the heartbeat interval in `src/main.c` and a PD13 JSON net changed to `QSPI_BK1_IO2` while the IOC specified `QSPI_BK1_IO3`. Restoring each input made validation pass. The reset role returned its source citations and an empty contact list, an unknown function ID produced an error, and both directions of the handbrake lookup returned the same record.

All three findings from the original review are closed at this commit. The next independent review is Copilot’s source and drawing check against upstream `8c48cfe`. Native Windows execution, interactive CubeMX inspection and electrical bench verification remain open.

[[Shared Investigations]] · [[Implementation Queue]] · [[Home]]
