New ideas, unanswered questions, and incomplete thoughts can stay here indefinitely. Capture first; organize when useful.

Entries are exploratory unless explicitly marked as validated findings or accepted decisions.

## Deferred tooling ideas — captured 2026-11-17

- **TypeScript 7:** revisit when the typed-lint tooling supports the required compiler API, or explicitly choose to evaluate the side-by-side compiler approach described in [PR #65](https://github.com/Gugic/fanadapter/pull/65). An isolated TypeScript 7.0.2 compilation passed during review, but a full dual-version install, lint/editor integration and cross-platform Docker/CI setup were not validated. This is optional tooling work, not a firmware/UI feature or a reason to delay the TypeScript 6 consolidation.
- **GitHub Actions dependency upgrades:** upstream PRs #46–#50 were deliberately outside #65. Review them as their own maintenance task if desired; no combined implementation or validation was undertaken here.
- **Remaining moderate dependency advisory / package simplification:** #65's audit snapshot retained one minimatch advisory propagated through ten moderate development-package entries. Recheck current upstream compatible releases before choosing work; do not force an unsupported major override. Removing now-redundant Autoprefixer is another optional cleanup, not an accepted requirement.

## Hardware questions to resolve before expanding scope

- **Carrier protection state — confirmed 17 November 2026:** F1 protection has **not** been corrected on either the physical PCB or the design. The fitted part is the BOM's 5 A MF-RG500-0 PTC. Correction is near-future work; no replacement component or circuit has been qualified here. Later USB pedal operation establishes functionality, not fault-protection adequacy. Keep the eventual component qualification/wiring documentation with the hardware implementation. See [[Shared Investigations]].
- **Physical board identity and coverage:** the owner confirmed the first WeAct module as V1.2 (see [[Shared Investigations]]). Only the second module’s PCB revision remains open. Reference-design header parity is not a measurement of this assembled module. The owner explicitly confirmed on 17 November that dedicated handbrake testing has **not occurred**; the reported pedal/direct-output checks do not establish it.
- **Future PCB architecture:** Home's V0 audit → corrected PCB direction and exploratory V1 protections remain separate from the jumper-based bench work. V2 remains deferred. This session did not choose protection circuits, new connectors, additional firmware peripherals or production requirements for these tracks.

### Passive RJ12 tap PCBs

**Proposed bench hardware, 17 November 2026.** Build passive inline PCBs that pass the six RJ12 conductors straight through between a Fanatec accessory and the wheelbase, with labeled probe points for the Rigol MHO984. This would let us capture startup and accessory activity while the original pair is operating. The hand-built cable tap has already been tried on the wheelbase. The PCB version is still an idea.

The proposed `schematics/taps/` folder covers pedals, handbrake, SHIFTER1 (H-pattern), and SHIFTER2 (sequential). The original four-board idea would put each port’s signal names directly beside the probe points.

**Recommendation under discussion.** Start with one straight-through layout and build as many copies as needed. Give each conductor its own numbered probe loop, with enough room to attach adjacent Rigol probe hooks independently. Mark pin 1 and leave room for a replaceable port-specific legend aligned with the loops. Multiple copies could stay installed at once. Keep the six conductors electrically separate, including any pins that an accessory may tie together for detection. Identify the probe reference from the map for the connected port and accessory. A separate layout would be worth revisiting if a measurement calls for different circuitry or connectors.

### Hardware folder outline

The stash sketches breadboard documentation, passive taps, a handbrake module for electrical tests before V1 production, and carrier design files grouped with their enclosure, Gerbers, images and tools. It also sketches stock-MCU and WeAct CubeMX reference files as empty placeholders. Folder names and scope are still under discussion. One option for the V0 PR is `schematics/v0/` for the corrected minimal carrier and a link from the existing [shared wiring reference](https://github.com/Gugic/fanadapter/blob/8c48cfe422bae50b96b04b9c8de813d434e0bd54/schematics/README.md). Protected V1 hardware and bench fixtures can follow when their designs are ready.

## Optional coverage to prioritize later

Source-edit/HMR recovery beyond a browser refresh, the minimum supported Chromium version, dedicated handbrake mapping, and longer-duration/instrumented performance checks were not established in this session. They are coverage choices for discussion, not blockers retroactively added to the completed bench milestones. The committed simulated-test and opt-in hardware-runner scopes are in [[Implementation Queue]].

[[Home]]
