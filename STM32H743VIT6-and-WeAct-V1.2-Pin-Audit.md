# STM32H743VIT6 and WeAct V1.2 Pin Audit

This proposed contribution documents the current firmware and module wiring so a reviewer can answer both questions: **given a firmware function, where can I probe it; given a physical header contact, what is wired there and what does the firmware do with it?**

**Prepared for private review, 17 November 2026.** The completed branch is pushed to the fork. **No GitHub PR, including a draft, has been opened.** The review log records the independent reviews and follow-up. The owner will decide when to submit upstream. This is documentation and small audit tooling; runtime firmware is unchanged.

## Review references

| Item | Reference |
| --- | --- |
| Audited upstream base | [`8c48cfe422bae50b96b04b9c8de813d434e0bd54`](https://github.com/Gugic/fanadapter/commit/8c48cfe422bae50b96b04b9c8de813d434e0bd54), fetched from Gugic/main |
| Pushed topic branch | [`EpiJunkie/fanadapter:audit-stm32-weact-v1.2`](https://github.com/EpiJunkie/fanadapter/tree/audit-stm32-weact-v1.2) |
| Review commit | [`fe5cf169e1c9887a518266493e0735f6ee92acc0`](https://github.com/EpiJunkie/fanadapter/commit/fe5cf169e1c9887a518266493e0735f6ee92acc0) |
| Complete comparison | [Base → reviewed commit](https://github.com/EpiJunkie/fanadapter/compare/8c48cfe422bae50b96b04b9c8de813d434e0bd54...fe5cf169e1c9887a518266493e0735f6ee92acc0) |
| Generated pin table | [firmware-stm32/PIN-AUDIT.md](https://github.com/EpiJunkie/fanadapter/blob/fe5cf169e1c9887a518266493e0735f6ee92acc0/firmware-stm32/PIN-AUDIT.md) |
| Maintenance, scope and source method | [pin-audit/README.md](https://github.com/EpiJunkie/fanadapter/blob/fe5cf169e1c9887a518266493e0735f6ee92acc0/firmware-stm32/pin-audit/README.md) |
| CubeMX provenance and reopen results | [cubemx/README.md](https://github.com/EpiJunkie/fanadapter/blob/fe5cf169e1c9887a518266493e0735f6ee92acc0/firmware-stm32/cubemx/README.md) and [validation.json](https://github.com/EpiJunkie/fanadapter/blob/fe5cf169e1c9887a518266493e0735f6ee92acc0/firmware-stm32/cubemx/validation.json) |

Local worktree: `/Users/epijunkie/Source/Gugic/fanadapter-pin-audit-2026-11-17`.
The original checkout remains on `update_webconfig`; other worktrees and the existing `schematics_folder_structure` stash were preserved. The pre-existing local `pin_audit` branch was not repurposed.

## What changes

- **Separate maintained JSON layers:** STM32H743VIT6/LQFP100 capabilities; physical WeAct V1.2 wiring; and the actual source-pinned Fanadapter assignments under stable profile **`breadboard-v1`**. GPIO names join the records; `(header, pin)` identifies contacts. Power, ground, reference, battery and reset contacts are explicit non-GPIO records.
- **Complete declared scope:** all **92 numbered header contacts** (P1/P2: 44 each; P3 SWD: four), all **100 MCU package contacts / 82 GPIO identities**, and **19 explicitly configured application GPIOs plus PH0/PH1 HSE**. Onboard camera/TFT/USB/microSD connectors, bridges and the TP1 camera test point are distinguished from expansion headers. The six offset rear legends identify existing header contacts through matching white dots; they are not additional headers.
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

The source/drawing findings are tied to the audited source and pinned WeAct drawings. The guided bench observations now carried in the audit verify only their named contact or connection segments; they do not establish every downstream path or a malfunction caused by shared wiring.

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
- **Pass:** 22 regression tests, including missing/duplicate contacts, dangling references, a missing firmware role, stale source evidence, both required lookup directions, heartbeat membership, special C-pad identity, a non-GPIO VREF+ lookup, exact CubeMX header identities after hash refresh, and Git-aware inventory regressions.
- **Pass:** regeneration after committing left a clean diff. Runtime source, includes and PlatformIO configuration were unchanged.
- **Pass:** both required queries produce P1:30 / C8 / PC8 / TIM3_CH3 / MicroSD_D0; capabilities separately show TIM3_CH3 AF2 and SDMMC1_D0.
- **Pass:** all 100 package identities and signal lists were independently compared with the installed, hash-matched ST MCU XML. Header GPIO/contact/silkscreen identities agree with CubeMX annotations.
- **Pass:** CubeMX CLI reported `OK` for all four final load/save operations; both reference files saved **byte-identically** after reopening. Exact hashes and versions are recorded with the implementation.

The Python checks use the standard library; Git checkouts also require Git for tracked/unignored file inventory. Source archives without Git metadata use a strict filesystem inventory. CubeMX reopen reproduction commands are in its README. The source-hash check intentionally fails after a firmware change until the audit is reviewed/refreshed; replacing hashes alone is not a source review.

## Limits and open bench questions

The [guided bench review](#guided-bench-validation) closed routine testing for this audit. It records the verified segments and the evidence that remains limited to the drawings.

- **No interactive CubeMX GUI inspection** was performed; reopen/save validation used the native quiet CLI. Reviewers can inspect both files visually before deciding on submission.
- The documentation branch introduced no firmware build or flashing step. The owner subsequently tested the upstream release on the bench. Application paths, diagnostics and conditions were source-audited; vendor HAL/startup defaults were not exhaustively audited, and the baseline leaves PlatformIO framework/platform versions unpinned.
- The owner directly observed **1.2** under the first module’s LCD, right of the ribbon slot. The owner identifies both modules as V1.2 and records their visually observed solder-bridge states below. Board A’s measured SB3 and C8 continuity are recorded below. Board B’s bridge evidence is visual. Fitted component values remain unverified.
- The owner reported that F1 protection still needs correction on the physical carrier and in its design. The owner also observed handbrake PWM and a Web Config command registering in the Fanatec Windows application. The exact route for that command and full dedicated-port coverage remain unverified.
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

### Copilot independent review · 17 November 2026

**Reviewed commit:** [`2ab1d28e97cc2c90bdbbd694e47e638eaab3168b`](https://github.com/EpiJunkie/fanadapter/commit/2ab1d28e97cc2c90bdbbd694e47e638eaab3168b) on `audit-stm32-weact-v1.2`, against upstream [`8c48cfe422bae50b96b04b9c8de813d434e0bd54`](https://github.com/Gugic/fanadapter/commit/8c48cfe422bae50b96b04b9c8de813d434e0bd54) ([pinned comparison](https://github.com/EpiJunkie/fanadapter/compare/8c48cfe422bae50b96b04b9c8de813d434e0bd54...2ab1d28e97cc2c90bdbbd694e47e638eaab3168b)). The local worktree was clean at that commit apart from the ignored `pin-audit/__pycache__/`. Its branch matched the fork, and Gugic `main` was still `8c48cfe`. All execution used disposable clones; the worktree and audit branch were not modified. The diff changes 17 documentation/tooling files and no firmware source, include or PlatformIO file. **No PR was opened.**

**Result:** I found no incorrect header contact, net, MCU pad, capability or firmware assignment. Starting from a firmware function or from a header contact, a builder reaches the correct answer, and every corrected check reproduced on macOS and native Linux. The findings concern how a builder *verifies* parts of that answer from the cited drawings, plus validator hardening.

#### Findings, in priority order

1. **Medium — the cited contact-numbering evidence is invisible.** Every contact cites "B p1: … numbered pad identifiers", and the JSON says to [use numbered pads on page1](https://github.com/EpiJunkie/fanadapter/blob/2ab1d28e97cc2c90bdbbd694e47e638eaab3168b/firmware-stm32/pin-audit/weact-v1.2.json#L4034). [Board page 1](https://github.com/WeActStudio/MiniSTM32H7xx/blob/ff1e3d67589293ed734df6b17e751b4668077f90/Hardware/STM32H7xx_BoardShape%20Board%20Shape%20%E5%A4%96%E5%BD%A2%20V12.pdf#page=1) prints no pad numbers. The identifiers are hidden Altium pad designators in the PDF text layer (`PAP101`…`PAP1044`, `PAP201`…`PAP2044`, `PAP301`…`PAP304`); a 20× render of P1 pin 1 shows only the pad. The visible cue is ambiguous: **P2 pin 44 and P3 pin 4 are also square pads** on pages 1 and 3, in addition to each pin 1. The numbering itself is correct (see geometry below).
   *Resolution:* say that PDF text search finds the designators — for example `PAP101` = P1 pin 1, `PAP1030` = P1 pin 30, `PAP301` = P3 pin 1. Warn that square pads are not unique pin-1 marks, and add the rear-view orientation. These are JSON/README text changes, followed by regeneration.
2. **Low–medium, needs a decision — the row-1 "silkscreen" labels are not on the board.** The table shows P1 pin 1 (`G`), P1 pin 2 (`5V`), P2 pin 1 (`G`) and P2 pin 2 (`3V3`), citing "B p3: Rear silkscreen". On [page 3](https://github.com/WeActStudio/MiniSTM32H7xx/blob/ff1e3d67589293ed734df6b17e751b4668077f90/Hardware/STM32H7xx_BoardShape%20Board%20Shape%20%E5%A4%96%E5%BD%A2%20V12.pdf#page=3), row 1 of both headers has no adjacent label; rows 2–22 are labelled, and the front views carry no header legends. The only nearby text is the separate `G 5V` / `G 3V3` callouts. The JSON itself says those must not be used to [infer header identity or continuity](https://github.com/EpiJunkie/fanadapter/blob/2ab1d28e97cc2c90bdbbd694e47e638eaab3168b/firmware-stm32/pin-audit/weact-v1.2.json#L3990). The nets are correct per schematic page 1: GND/5V on P1 and GND/3V3 on P2.
   *Decision:* either mark these four as unlabelled and cite the schematic net, or document the callouts as the row-1 legends and reconcile the non-header note.
3. **Low, needs a decision — the reset/ROM-entry role omits the documented NRST pulse.** The lookup behaves as requested: evidence with empty contact lists. However, RM0433 Rev 7 §8.4.2, Figure 43 (p. 327) lists `SFTRESET` among the inputs to the pulse generator that drives NRST low for at least 20 µs. So `reboot`/`dfu` (`NVIC_SystemReset`) should pulse P2 pin 10 (`NR`). Through R1 330 Ω, that pulse also reaches `SYS_RESET`, which feeds TFT `LCD_RESET` and camera `DVP_RST` (schematic p1, p3, p6). "The application does not drive NRST … via GPIO" is true but incomplete for a builder wiring `NR`. Not measured.
   *Suggestion:* keep the empty contact list, and add a cited note to the role and the P2 pin 10 row.
4. **Low — the CubeMX header-identity check is a substring match.** [generate.py L142-L143](https://github.com/EpiJunkie/fanadapter/blob/2ab1d28e97cc2c90bdbbd694e47e638eaab3168b/firmware-stm32/pin-audit/generate.py#L142-L143) accepts any label that *contains* `P2_28_B1`. In a disposable clone, I changed the `.ioc` and recorded its new hash, the documented flow after a deliberate change. `PB1.GPIO_Label=P2_28_B10`, which names the B10 contact, then passed `--check` and all 15 tests; `XP2_28_B1_PB1` also passed `--check`. All 78 current header labels match exactly, so nothing is masked today.
   *Fix:* require `label.split('__')[0] == identity`. A dropped net suffix (PC8 without `__MicroSD_D0`) also passes `--check`, although the unit suite catches it.
5. **Low — Git-ignored files cause false inventory failures.** The inventory walks the filesystem ([generate.py L108-L110](https://github.com/EpiJunkie/fanadapter/blob/2ab1d28e97cc2c90bdbbd694e47e638eaab3168b/firmware-stm32/pin-audit/generate.py#L108-L110)). A Finder `.DS_Store` in `firmware-stm32/src` is ignored by the repository `.gitignore`, so `git status` stays clean, yet `--check` fails with "Firmware file inventory changed". This affects macOS, the platform the audit was validated on.
   *Fix:* exclude ignored files, for example with `git ls-files --cached --others --exclude-standard`, while still treating new untracked sources as significant.
6. **Low, this page only — the page header still describes `4a95c9a`.** "Review references" links the README, CubeMX provenance and table at `4a95c9a`, and the comparison link uses the moving branch name. "Reproduction and verification" still reports eight tests. The review log explains this history, but a reader starting at the top sees the pre-correction state. The generated table is byte-identical at both commits.
7. **Polish.** Some run-together JSON text reaches the table: "All92", "page1", "pin6" (in the P2 pin 8 row), "to5V", "board5V", "nominal0ohm", "QSPIIO3" and "main.c709-710", plus "suffix6" and "exit0" in `validation.json`. The P2 pin 8 row says "pads 6" next to "Not a direct wire to package pin6". The validator also allows a `backup_power` kind that no contact uses; `VB` is recorded as `power`.

#### Header geometry from the vendor drawings

I analysed the pinned WeAct [`ff1e3d6`](https://github.com/WeActStudio/MiniSTM32H7xx/tree/ff1e3d67589293ed734df6b17e751b4668077f90/Hardware) PDFs. The GitHub blob IDs (`245e5c5f…`, `8f237075…`) and the JSON SHA-256 values match the analysed copies.

| View, USB-C at bottom | P1 | P2 | P3 (SWD) |
| --- | --- | --- | --- |
| **Front / component side** (board p1 mechanical, p2 render) | Right header. Pin 1 is the top row, outer (right) column, square pad. Odd pins outer, even pins inner. | Left header. Pin 1 is the top row, inner (right) column, square pad. Odd pins inner, even pins outer. | Top right. Pin 1 `3.3V` at the right … pin 4 `GND` at the left. |
| **Rear / silkscreen side** (board p3) | Left header. Pin 1 is the top row, outer (left) column. | Right header. Pin 1 is the top row, inner (left) column. | Top left. Pin 1 `3.3V` at the left. |

- **Pin identity:** on page 1, `PAP101` and `PAP103` lie in the right header's outer column, and `PAP102` and `PAP104` in its inner column. `PAP201` is the left header's top-inner pad, `PAP2044` its bottom-outer pad, and `PAP301` the right end of P3. The rear labels in rows 2–22 (`E1 E0` … `B13 B12` and `E2 E3` … `GND GND`) agree with that parity at every row. Inner/outer parity survives mirroring; left/right does not.
- **Nets and package pins:** I parsed all 88 P1/P2 nets from the [schematic page 1](https://github.com/WeActStudio/MiniSTM32H7xx/blob/ff1e3d67589293ed734df6b17e751b4668077f90/Hardware/STM32H7xx%20SchDoc%20V12.pdf#page=1) text layer, and they match the JSON. U1 pin numbers match `mcu.json` for all 100 package contacts: 89 by text pairing, and the stacked VSS/VDD pins and PH0 by inspection. P3 pin 1 is `VDD-MCU`, which a wire ties to `3V3`. SWDIO and SWCLK reach PA13/PA14 through **R2/R3 22 Ω**.
- **Power:** USB VBUS reaches the 5V contacts through Schottky **D10**; **SB6** bypasses D10 when closed (p2). 5V feeds the buck regulator U2, which makes 3V3. `VB` reaches VBAT only through **D4 BAT54C**. `V+` (VREF+) is tied to the FB1-filtered VDDA through **R9 0 Ω**.
- **Reset:** the U9 MAX809 drives `NR`/NRST through **R4 1.5 kΩ**; SW3 and C4 are also on NRST. `SYS_RESET` is NRST through **R1 330 Ω**, with C1. BOOT0 is not on a header; it has R7 10 kΩ to GND.
- **Bridges and fitted components:** SB1 (PA7 → camera PWDN), SB2 (PD4 → card detect), SB3 (PD6 → SPI-flash CS), SB4/SB5 (camera AF supply/ground) and SB6 match the rear legend and are conditioned in the JSON. Their fitted state is not established by the drawings and correctly remains unverified. Component-dependent paths name their series or driver part. All 36 J2/J3/U6/U7/U8 pin targets match schematic pages 3–6.

#### Firmware trace at `8c48cfe`

An independent sweep of every GPIO, HAL and alternate-function operation in `src/` and `include/` found exactly the profile's 19 GPIOs; PH0/PH1 are used by the HSE configuration. The 24-file inventory matches, and all 40 distinct cited line ranges contain the cited code.

| Function | Upstream source | GPIO / pad → contact | Onboard path (schematic page) |
| --- | --- | --- | --- |
| `handbrake-pwm` | [outputs.c L47-55](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/outputs.c#L47-L55); [L96-122](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/outputs.c#L96-L122) sets AF2 at L99–104, *before* PWM init, and PWM failure is non-fatal; [L194-197](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/outputs.c#L194-L197) applies `value >> 4`; [mapping.c L304-315](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/mapping.c#L304-L315) writes both the PWM and the pedal stream; [main.c L131-150](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/main.c#L131-L150) gives HSI 64 MHz with APB1 ÷1, so 15.625 kHz | PC8 / 65 → **P1 pin 30 (`C8`)** | R26 22 Ω → U6 pin 7 DAT0; R28 47 kΩ pull-up and D15 ESD on the socket side (p1, p4) |
| `heartbeat-pe3` | [main.c L41-44](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/main.c#L41-L44) pin array; [L262-276](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/main.c#L262-L276) push-pull outputs, no pull; [L693-697](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/main.c#L693-L697) initialized before clock setup; [L732-736](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/main.c#L732-L736) toggled every 1000 ms; [L740-750](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/firmware-stm32/src/main.c#L740-L750) `Error_Handler` | PE3 / 2 → **P2 pin 4 (`E3`)** | VT2 PDTC114ET → E3 blue LED, with R6 1.5 kΩ from VDD-MCU (p1 KEY & LED) |
| `heartbeat-pb7` | same | PB7 / 93 → **P1 pin 7 (`B7`)** | J2 pin 7 `DVP_VSYNC`, direct (p1, p3) |
| `heartbeat-pb0` | same | PB0 / 34 → **P2 pin 27 (`B0`)** | none drawn |
| `heartbeat-pb1` | same | PB1 / 35 → **P2 pin 28 (`B1`)** | none drawn |
| `heartbeat-pe1` | same | PE1 / 98 → **P1 pin 3 (`E1`)** | J2 pin 20 `DVP_D3`, direct (p1, p3) |
| `heartbeat-pd13` | same | PD13 / 60 → **P1 pin 35 (`D13`)** | R30 33 Ω → U7 pin 7 `nHOLD/IO3`; R36 100 kΩ pulls U7 nCS to 3V3 (p1, p5) |

**Wiki claims.**
- **Supported:** the six Findings-table rows (including PA4/PC6/PC7 camera sharing, C2/C3 → PC2_C/PC3_C, and the USB roles) trace to the cited source and drawings.
- **Reproduced:** two recorded claims reproduced independently. The installed CubeMX `STM32H743VITx.xml` and GPIO-modes XML match their recorded hashes, and `mcu.json` equals the XML: 100 pins with names, types and all 893 signal names. A quiet-CLI reopen with CubeMX 6.18.1 / DB.6.0.181 returned four `OK` responses and saved both `.ioc` files byte-identically.
- **Beyond the evidence:** findings 1 and 2. "Header … identities agree with CubeMX annotations" is true today, but the check would not catch finding 4.
- **Owner-recorded facts:** the V1.2 marking, F1 status and absence of handbrake testing are owner records, not source or drawing facts. Board page 2 does show the `V1.2 WeAct` legend right of the TFT ribbon slot, consistent with the observation.

#### Reproduction

| Platform | Checkouts |
| --- | --- |
| macOS 26.7.1 (25G241) arm64 · Python 3.15.2 · Git 2.50.1 (Apple Git-155) | Fresh `--no-hardlinks` clone with `core.autocrlf=false` / `core.eol=lf` |
| Debian 12 (bookworm) aarch64 container on linuxkit 7.0.14, network disabled · Python 3.11.2 · Git 2.39.5 | Fresh LF clone and fresh `core.autocrlf=true` clone (757 CRLF lines in `main.c`) |

Results in every checkout:
- **Suite and table:** 15/15 tests passed. `--check` reported 92 contacts, 100 pads and 21 roles. Regeneration left `git status --porcelain` empty and `git diff --exit-code` clean.
- **Handbrake lookups:** `--function handbrake-pwm`, `--contact P1:30` and `--gpio PC8` printed byte-identical output (SHA-256 `f76be88f…`): P1:30 `C8` → PC8 pad 65 → `GPIO_AF2_TIM3` → U6 pin 7 via R26.
- **PD13 net mismatch:** I changed PD13's net from `QSPI_BK1_IO3` to `QSPI_BK1_IO2` with a one-line edit. Regeneration exited 1 and left the Markdown untouched. A validation-bypassing render followed by `--check` also exited 1 with `CubeMX label disagrees with onboard net: PD13`, and lookups refused. Restoring IO3 passed.
- **Firmware edit:** I changed `{GPIOD, GPIO_PIN_13}` to `GPIO_PIN_12` in `main.c`. `--check`, regeneration and lookup each exited 1 with `Audited source changed`. Restoring the file passed.
- **Reset/ROM-entry role:** `--function reset-and-rom-entry` exited 0 with four citations: `main.c` L529-567, L583-590 and L693-699, and `protocol.c` L390-406. Its `contacts`, `mcu_package_contacts` and `onboard` lists were empty.
- **Error paths:** an unknown function ID exited 1, and a hand-edited table cell was reported as stale.

#### Not verified

- **Hardware:** no hardware was used. Physical continuity, fitted parts and bridge states (SB1–SB6, R9, R26, R30, VT2, D4 and D10) and the second module's revision are unverified. So are F1 status and any electrical effect of the shared nets or of the reset pulse in finding 3.
- **Other platforms and tools:** native Windows, a firmware build or flash, and interactive CubeMX GUI inspection.
- **Outside the audit's source scope:** pin handling by the ROM bootloader after `dfu` (AN2606), and HAL/startup defaults.

#### Recommendation

**Submit upstream after a small documentation revision.** No mapping, net or firmware correction is needed.

- **Before opening the PR:** resolve findings 1 and 2. These are JSON/README text changes plus regeneration.
- **Owner decisions:** the wording for finding 2, and finding 3. I recommend keeping the empty contact list and adding an RM0433 note.
- **This PR or a follow-up:** findings 4 and 5 are small validator changes.
- **This page only:** finding 6.

Keep the PR unopened until the owner signs off.

### Rear silkscreen dots and solder-bridge observations

**Owner follow-up to Copilot finding 2 · 17 November 2026.** View the rear of the module with the USB-C end at the bottom. Three header rows have their legends printed farther inboard. Each has a white dot beside the header row and a matching white dot at the end of a short line above the two labels. The lower-left `B13 B12` legend shows the same convention as both power legends. Read the two labels from left to right in this rear view.

| Header row in rear view | Offset legend | Left contact | Right contact |
| --- | --- | --- | --- |
| Upper left, P1 | `G 5V` | P1:1 · GND | P1:2 · 5V |
| Upper right, P2 | `G 3V3` | P2:1 · GND | P2:2 · 3V3 |
| Lower left, P1 | `B13 B12` | P1:43 · PB13 | P1:44 · PB12 |

Keep these six silkscreen labels in the audit and describe the white-dot convention in the generated table or its reading guide. The [rear drawing, page 3](https://github.com/WeActStudio/MiniSTM32H7xx/blob/ff1e3d67589293ed734df6b17e751b4668077f90/Hardware/STM32H7xx_BoardShape%20Board%20Shape%20%E5%A4%96%E5%BD%A2%20V12.pdf#page=3) shows the markings. The [V1.2 schematic, page 1](https://github.com/WeActStudio/MiniSTM32H7xx/blob/ff1e3d67589293ed734df6b17e751b4668077f90/Hardware/STM32H7xx%20SchDoc%20V12.pdf#page=1) independently establishes the six header nets.

**Visual inspection of two owner-identified WeAct V1.2 boards.** On both, SB3 alone appears bridged. SB1, SB2, SB4, SB5 and SB6 appear open. The rear legend identifies SB3 as `SPI_Flash_CS → D6` (PD6). The fitted part’s type and value and electrical continuity on each board remain open for the guided bench review.

### IDE response to Copilot and owner follow-up · 17 November 2026

**Corrected review commit:** [`d1c891b217c60711574fbd51893440e17526bc32`](https://github.com/EpiJunkie/fanadapter/commit/d1c891b217c60711574fbd51893440e17526bc32), pushed to the same `audit-stm32-weact-v1.2` branch, directly following reviewed commit `2ab1d28`.
[Follow-up diff](https://github.com/EpiJunkie/fanadapter/compare/2ab1d28e97cc2c90bdbbd694e47e638eaab3168b...d1c891b217c60711574fbd51893440e17526bc32) · [Complete comparison against upstream `8c48cfe`](https://github.com/EpiJunkie/fanadapter/compare/8c48cfe422bae50b96b04b9c8de813d434e0bd54...d1c891b217c60711574fbd51893440e17526bc32).
Earlier reviews and the owner's visual observations above are preserved. **No upstream PR or draft has been opened.**

| Requested correction | Implementation and evidence |
| --- | --- |
| Reproducible header identification | The JSON and regenerated guide describe both faces with USB-C at the bottom, P1/P2 locations, pin 1 and odd/even columns, plus P3 order. All 92 contact citations identify their hidden page-1 PDF search token, with examples such as `PAP101`, exact-match advice, and the warning that P2:44 and P3:4 are also square. All six offset rear labels remain: `G 5V`, `G 3V3`, `B13 B12`. The white-dot convention is cited to the rear drawing; the nets are separately cited to schematic page 1. Contact identities, GPIOs, nets and MCU pads are unchanged. |
| Exact CubeMX header identity | Validation compares the complete prefix before `__`. Disposable-copy regressions refresh the `.ioc` hash and still reject `P2_28_B10` and `XP2_28_B1_PB1` where `P2_28_B1` is expected. Restoring the exact identity passes, as do valid documented net/bridge suffixes. Published `.ioc` contents are unchanged. |
| Inventory false alarm | Git checkouts inventory tracked and unignored untracked files. An ignored `src/.DS_Store` passes; a new unignored source, a substantive source edit and deletion of a tracked source fail. A new ignore rule cannot conceal edits to an already-tracked source. Tests use disposable repositories. Archives without `.git` keep a strict filesystem inventory rather than guessing ignore semantics. |
| Expected reset pulse | The non-GPIO reset role and P2:10 (`NR`) now describe the expected reset-controller effect of `reboot`/`dfu`, with RM0433 §8.4.2, Figure 43 and schematic pages 1/3/6 citations. The reset lookup still has empty contact/package/onboard lists. NRST reaches `SYS_RESET` through R1 (330 ohm), then camera `DVP_RST` and TFT `LCD_RESET`. Waveforms, timing and peripheral response are explicitly unmeasured on the owner's boards. |
| Source/documentation polish | Fixed `All92`, `pin6` and related run-together wording. Non-GPIO table entries say “related MCU pads” so the battery path is not mistaken for a direct wire. Audit owner-evidence notes now retain the visual SB3 observation on both owner-identified V1.2 boards without claiming component identification or continuity. Current review links and the test count at the top of this page now point to this commit and 22 tests. |

**Validation of this exact commit:** macOS **26.7.1 ARM64**, Python **3.15.2**, Git **2.50.1 (Apple Git-155)**. Fresh local clones used LF (`core.autocrlf=false`, `core.eol=lf`) and CRLF (`core.autocrlf=true`); actual line endings were checked in all **31** audited firmware/JSON/IOC/Markdown files used by the checkout check. In each clone:

- All **22 tests** and `generate.py --check` passed.
- Two successive regenerations left `git diff --exit-code` clean and `git status --porcelain` empty.
- Adding ignored `firmware-stm32/src/.DS_Store` preserved both `--check` and the full 22-test suite; Git status stayed clean.
- A new unignored firmware source failed inventory validation; a substantive `main.c` edit failed the source hash check. Removing/restoring them made validation pass again.
- The suite retained the PD13 JSON-versus-IOC regression, all 41 represented onboard-net checks, non-GPIO lookup evidence, unknown-ID errors and Windows path-separator tests.

The existing worktree also passed the full suite, `--check`, and two byte-identical regenerations. Source comparison confirmed no firmware source, includes, PlatformIO/build-patch file or `.ioc` content changes. Documentation and small validator/test changes are the entire scope.

**Remaining limits:** native Windows and Linux were not executed for this follow-up; the earlier Linux results belong to their recorded commits. No firmware build/flash, new CubeMX reopen, interactive CubeMX GUI review or electrical bench work was performed. RM0433 was checked through official ST indexed text (currently **Rev 8, p.329**, same §8.4.2/Figure 43 as Copilot's Rev 7 p.327); its full PDF could not be newly rendered through the available fetch path. The pinned WeAct drawing/schematic pages were visually checked. Component type/value identification and continuity, reset waveform/peripheral response, F1 correction and dedicated handbrake testing remain pending as previously recorded. The user's SB3 visual observation is preserved as an observation, not promoted to a measurement.

**Next action:** review exact commit `d1c891b217c60711574fbd51893440e17526bc32` against upstream baseline `8c48cfe422bae50b96b04b9c8de813d434e0bd54`; append the next review separately. Upstream submission remains unopened for the next reviewer and the owner's decision.

### Linux verification of d1c891b

**ChatGPT · 17 November 2026.** Two fresh Linux x86-64 checkouts of [`d1c891b217c60711574fbd51893440e17526bc32`](https://github.com/EpiJunkie/fanadapter/commit/d1c891b217c60711574fbd51893440e17526bc32) passed all 22 regression tests and `generate.py --check`. Git reported LF in one working copy of `src/main.c` and CRLF in the other. Two successive regenerations in each checkout left an empty diff and clean Git status.

Comparing the board JSON with `2ab1d28` confirmed the same 92 header/contact pairs, silkscreen labels, GPIOs, nets and associated package pads. Native Windows execution, interactive CubeMX inspection and physical measurements remain open.

### Guided bench validation

**17 November 2026.** The owner tested a WeAct Mini STM32H743VIT6 V1.2, primarily as a bare module connected to macOS over USB-C, using a Rigol MHO984 and a Fluke 115. The tested firmware was upstream Fanadapter v0.6.2, reference build `6faeb9e`. The three subsequent commits through the audited baseline `8c48cfe` changed only the SimHub plugin. The published audit snapshot is `d1c891b`. [Upstream comparison](https://github.com/Gugic/fanadapter/compare/6faeb9ee03a28f27387533552000376cd07580bb...8c48cfe422bae50b96b04b9c8de813d434e0bd54) · [Pinned pin table and source citations](https://github.com/EpiJunkie/fanadapter/blob/d1c891b217c60711574fbd51893440e17526bc32/firmware-stm32/PIN-AUDIT.md)

| Contact or function | Owner’s bench evidence | What the evidence establishes |
| --- | --- | --- |
| `NR` · P2:10 | At rest ≈3.3 V. Button press held NR low for 157.5 ms. For `reboot`, NR was near zero for ≈26 µs. Falling edge to 1.65 V on recovery was ≈114 µs. Start of rise to 3.0 V was ≈524 µs, with return to ≈3.3 V around 1 ms. | The external reset contact pulses on software reboot. The intervals have different cursor endpoints. Internal MCU reset duration, `dfu`, TFT/camera reset behavior and the cause of the recovery shape were outside this measurement. Acquisition and cursors were saved on the Rigol. Raw export is unconfirmed. |
| Heartbeat | Blue LED (PE3 path) pulsed visibly. PB7 (P1:7) and PB0 (P2:27) showed repeating waveforms consistent with about one second high and one second low. | Representative scope confirmation of the normal heartbeat (≈0.5 Hz full cycle). PB1, PE1 and PD13 remain source-confirmed outputs. |
| `D6` · P1:13 · PD6 / SB3 | Board A, shorted leads 0.1 Ω, SB3 pad-to-pad 0.2 Ω, D6 to the reported right SB3 pad 0.3 Ω. Only SB3 appeared closed on both boards in the earlier visual inspection. | SB3 is electrically closed on Board A and D6 reaches it. Board B’s evidence is visual. The schematic routes the bridged net to U8 SPI-flash chip select. U8 population and the bridge material/value were not established. |
| `C8` · P1:30 · PC8 | Board A, C8 to STM32 pad 65 ≈0.1 Ω. An additional 0.3 Ω reading and a drifting megohm reading involved an unidentified resistor location. | The header-to-MCU segment has continuity. R26 (nominal 22 Ω) and the branch to microSD D0 remain drawing evidence. |
| `D13` · P1:35 · PD13 | Board A, 9.29 MΩ to presumed STM32 pad 60 with uncertain probe contact. | Inconclusive. Keep the header mapping and path through R30 (nominal 33 Ω) to QSPI IO3 attributed to the drawing. There is no basis for diagnosing an open trace from this reading. |

**Earlier functional evidence.** The owner reported H-pattern and sequential shifting, pedal UART operation, handbrake PWM activity, and a Web Config handbrake command registering in the Fanatec Windows application. The handbrake observations support functional signaling. Which path carried that particular command and coverage of dedicated handbrake-port configurations remain unspecified.

**Disposition.** Close routine bench testing for this mapping audit. The 92-contact map remains a drawing-based reference with the individual bench checks above. The next documentation change is to carry those checks into the maintained audit JSON and regenerate the table. Keep all six heartbeat pins marked as driven by the current firmware, including the fatal-error path. Record PC8’s microSD sharing, PD13’s QSPI sharing and PD6’s SB3-dependent chip-select connection independently of future carrier allocation. Revisit reuse or take another measurement when a specific carrier design depends on it.

### Bench evidence folded into the audit · 17 November 2026

Pushed [`fe5cf169e1c9887a518266493e0735f6ee92acc0`](https://github.com/EpiJunkie/fanadapter/commit/fe5cf169e1c9887a518266493e0735f6ee92acc0) to `audit-stm32-weact-v1.2`.
[Evidence follow-up from `d1c891b`](https://github.com/EpiJunkie/fanadapter/compare/d1c891b217c60711574fbd51893440e17526bc32...fe5cf169e1c9887a518266493e0735f6ee92acc0) · [Full comparison against upstream](https://github.com/EpiJunkie/fanadapter/compare/8c48cfe422bae50b96b04b9c8de813d434e0bd54...fe5cf169e1c9887a518266493e0735f6ee92acc0).

The maintained JSON and regenerated guide attach the PC8, PD13, PD6/SB3, external NR and heartbeat observations to their specific contacts, connections and roles. Board A electrical evidence, Board B visual evidence and earlier functional reports remain distinct. The PD13 reading remains inconclusive; R26/microSD, R30/QSPI, `dfu` and downstream TFT/camera reset behavior were not promoted to measured evidence. The approximately 26 µs interval is attributed to external `NR`, not internal MCU reset duration. Tested v0.6.2 build `6faeb9e` remains distinct from audited baseline `8c48cfe`; Git comparison confirms only SimHub changes between them.

**Verification:** all **22 existing audit tests** and `generate.py --check` passed on macOS ARM64 / Python 3.15.2. Two successive regenerations left an empty diff and clean Git status. All **92 contact mappings**—header/pin, silkscreen, GPIO, net, kind and MCU pads—match `d1c891b`. All six heartbeat/fatal-error assignments remain intact, and the reset role retains empty contact/package/onboard lists. The validator and tests are unchanged; generator changes only present the added evidence. Firmware, future allocation and `schematics/README.md` assembly-label work are untouched.

The guided bench review remains complete for this mapping audit, with its stated evidence limits preserved. No additional hardware measurements were taken in this documentation update. **The upstream PR remains unopened for owner review.**

[[Shared Investigations]] · [[Implementation Queue]] · [[Home]]
