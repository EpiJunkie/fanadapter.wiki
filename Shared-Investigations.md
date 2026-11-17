Research, measurements, protocol investigations, and technical considerations spanning multiple hardware versions.

Record evidence, test conditions, uncertainty, and alternatives as investigations develop. Distinguish observations from hypotheses and accepted decisions.

## Webconfig and STM32 bench context — November 7–17, 2026

This is a compact evidence index for future sessions. Implementation details and the full receive-fix record remain in [PR #66's PORT-STATUS](https://github.com/EpiJunkie/fanadapter/blob/3982bfec0dd6698855cf558e9230597436eb58ee/firmware-stm32/PORT-STATUS.md); the dependency review remains in [PR #65](https://github.com/Gugic/fanadapter/pull/65). That review is historical: its outstanding patched-firmware bench note is superseded by #66's later successful results below. Work status and next actions are in [[Implementation Queue]].

### Setup and observed outcomes

- The user reported **Microsoft Edge 156.0.4314.58 (arm64) on macOS** during the initial validation. That exact browser version was not reconfirmed for every later round. Hardware was a WeAct STM32H743, a legacy carrier with jumper wiring, a Fanatec wheelbase and later ClubSport V3 pedals connected directly by USB, not simultaneously by RJ12.
- Initial signal-jumper tests showed Live outputs, Direct output control, Sequential and Test axes reaching the Fanatec Windows app through the wheelbase. The exact firmware for that output-only round and separate dedicated-handbrake coverage were not recorded.
- User checks passed change → Save → reconnect → full power cycle → persistence; picker cancellation, Disconnect/reconnect and unplug/replug; production preview; and development-page refresh/reconnect without duplicate updates or an occupied port. These are reported bench observations, not an automated hardware suite.
- USB pedal calibration initially exposed throttle movement in Devices/Mappings but no Live output and no retained binding after reconnect. Brake/clutch worked. The same symptom appeared on upstream Pages, excluding a dependency-update-only explanation. Releasing direct-output overrides did not resolve it.
- Valid requests received `bad_json`; the old UI treated rejection as success. Serial boundary probes and an actual-driver host model isolated stale-byte delivery from TinyUSB's zero-length OUT accounting. The fix is a narrow backport of already-merged [TinyUSB PR #3293](https://github.com/hathach/tinyusb/pull/3293), not a new pending contribution to TinyUSB. USB packets were not captured directly.
- Local 0.6.4 passed all 33 read-only version/config boundary probes, one reply per query and unchanged configuration. The user selected this **local binary** in the upstream site's local-file flasher; the upstream Latest download did not supply 0.6.4. Downgrading to 0.6.2 could retain previously stored mappings while new edits still failed intermittently; that does not invalidate the receive diagnosis.
- On local 0.6.4 plus the patched local UI, Remove → Save → Reboot → check and Add → Save → Reboot → check passed. The mapped pedals subsequently registered in the Fanatec Windows app and worked in GT7 with only power to the WeAct and no PC. No perceived lag was reported, but no measured latency or session duration was supplied. A separate full-power-removal delete/re-add sequence was not recorded; this does not claim completion of the unrelated Simnet/SimHub soak work in upstream notes.
- A suspected brake binding changing to axis 0 could not be reproduced; the user withdrew it as a confirmed defect. Later readback retained throttle/brake/clutch axes 0/1/2. Do not reopen an invented axis-ordering task without new evidence.

### Carrier findings and limits

Local implementation references are `/Users/epijunkie/Source/WheelbaseOpenGateway/hardware/legacy/README.md` and `MANUFACTURING.md`, beside the frozen PCB/schematic/manufacturing artifacts. The `WheelbaseOpenGateway` parent is not a Git repository in the checked workspace; no remote commit provenance is claimed here. Keep the actual jumper map and part-selection details with those files instead of copying a second pin table into the wiki.

- An assumed supply short was **not** reproduced by the user's unpowered continuity checks between V+/5 V/3.3 V and GND. That result alone did not establish correct header alignment.
- The recorded source audit compared the legacy carrier with official WeAct V1.2 references: the left P2 column parity was reversed, while right P1 matched. The user's actual module revision remained unconfirmed. The jumper workaround's functional tests are not validation of inserting the module directly or of a corrected PCB design.
- On 17 November 2026, the owner reported seeing no explicit revision number on the module. The back legend starts with `SB1`. The last visible entry is `R9` and appears to refer to the voltage reference and 3.3 V. The exact lettering is unverified.
- WeAct’s V1.0, V1.1 and V1.2 schematics all show a 0 Ω R9 at `VREF+`. The R9 marking alone leaves the revision open. A possible visual check is the separate reset chip labeled `U9` on the V1.2 schematic. [Earlier schematics](https://github.com/WeActStudio/MiniSTM32H7xx/tree/master/Hardware/legacy%20version) · [V1.2 schematic](https://github.com/WeActStudio/MiniSTM32H7xx/blob/master/Hardware/STM32H7xx%20SchDoc%20V12.pdf) · [WeAct revision notes](https://github.com/WeActStudio/MiniSTM32H7xx/blob/master/Hardware/README.md)
- The local BOM erratum identifies MF-RG500-0 as 5 A hold rather than its historical 500 mA description, and the user confirmed installing that part. Later USB operation does not establish protection adequacy. Replacement/correction remains an unanswered bench detail, not a qualified replacement-component recommendation.
- Earlier local manufacturing notes say USB-host operation was untested; the later ClubSport V3 bench report above supersedes that historical coverage statement. The notebook update did not edit those implementation files. Reconcile their dated validation record when the hardware audit is resumed.

### DFU is a separate unresolved investigation

[Issue #63](https://github.com/Gugic/fanadapter/issues/63) records missing application/ROM USB enumeration after software DFU entry, reproduced without a browser or flash erase/programming on official 0.6.2 and local diagnostic 0.6.3. A full power cycle recovered it. Local-file flashing after manual entry succeeded, but reliable software entry remains unproven. Reset diagnostics in [#64](https://github.com/Gugic/fanadapter/pull/64) and the receive fix in [#66](https://github.com/Gugic/fanadapter/pull/66) are separate changes.

The STLINK-V3SET is now available. The November 17 decision is to defer further DFU bench work until the current open PRs are merged/closed, then capture the failed state without resetting/downloading. No debugger evidence or resolved root cause is claimed.

[[Home]]
