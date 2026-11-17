New ideas, unanswered questions, and incomplete thoughts can stay here indefinitely. Capture first; organize when useful.

Entries are exploratory unless explicitly marked as validated findings or accepted decisions.

## Deferred tooling ideas — captured 2026-11-17

- **TypeScript 7:** revisit when the typed-lint tooling supports the required compiler API, or explicitly choose to evaluate the side-by-side compiler approach described in [PR #65](https://github.com/Gugic/fanadapter/pull/65). An isolated TypeScript 7.0.2 compilation passed during review, but a full dual-version install, lint/editor integration and cross-platform Docker/CI setup were not validated. This is optional tooling work, not a firmware/UI feature or a reason to delay the TypeScript 6 consolidation.
- **GitHub Actions dependency upgrades:** upstream PRs #46–#50 were deliberately outside #65. Review them as their own maintenance task if desired; no combined implementation or validation was undertaken here.
- **Remaining moderate dependency advisory / package simplification:** #65's audit snapshot retained one minimatch advisory propagated through ten moderate development-package entries. Recheck current upstream compatible releases before choosing work; do not force an unsupported major override. Removing now-redundant Autoprefixer is another optional cleanup, not an accepted requirement.

## Hardware questions to resolve before expanding scope

- **Carrier protection state:** the user confirmed installing the BOM's 5 A MF-RG500-0 PTC; replacement/current-limiting changes have not been reported. Later USB pedal operation establishes functionality, not that fault protection was corrected. Confirm what is physically installed and retain component qualification/wiring documentation with the hardware implementation. See [[Shared Investigations]].
- **Physical board identity and coverage:** confirm the actual WeAct PCB revision when the formal pin/peripheral audit resumes. Reference-design header parity is not a measurement of this assembled module. Separate dedicated handbrake mapping/interface coverage from the already reported pedal/direct-output tests.
- **Future PCB architecture:** Home's V0 audit → corrected PCB direction and exploratory V1 protections remain separate from the jumper-based bench work. V2 remains deferred. This session did not choose protection circuits, new connectors, additional firmware peripherals or production requirements for these tracks.

## Optional coverage to prioritize later

Source-edit/HMR recovery beyond a browser refresh, the minimum supported Chromium version, dedicated handbrake mapping, and longer-duration/instrumented performance checks were not established in this session. They are coverage choices for discussion, not blockers retroactively added to the completed bench milestones. The committed simulated-test and opt-in hardware-runner scopes are in [[Implementation Queue]].

[[Home]]
