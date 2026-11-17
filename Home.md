# Fanadapter — Engineering Notebook

Personal engineering notes for [EpiJunkie/fanadapter](https://github.com/EpiJunkie/fanadapter).

**Independent working notes:** This wiki is a personal engineering scratchpad, not official Fanadapter documentation. Ideas may be incomplete, speculative, untested, or superseded. [Gugic/fanadapter](https://github.com/Gugic/fanadapter) remains the authoritative upstream project.

## Purpose

A place to capture ideas, investigations, experiments, design alternatives, and engineering decisions as they develop.

These notes support exploratory discussions, independent development in my fork, and eventual contributions upstream. They don’t need to be polished or implementation-ready.

## Notebook

* [[Idea Inbox]] — New ideas, unanswered questions, and thoughts that haven’t found a permanent home.
* [V0 - Minimal Adapter](https://github.com/EpiJunkie/fanadapter/wiki/V0-%E2%80%90-Minimal-Adapter) — Simple, inexpensive open-hardware alternative to breadboard wiring.
* [V1 - Protected Fanatec Adapter](https://github.com/EpiJunkie/fanadapter/wiki/V1-%E2%80%90-Protected-Fanatec-Adapter) — Fanatec-specific hardware with additional electrical protections and production-oriented design.
* [V2 - Wheelbase Open Gateway](https://github.com/EpiJunkie/fanadapter/wiki/V2-%E2%80%90-Wheelbase-Open-Gateway) — Deferred, longer-term modular hardware architecture.
* [[Shared Investigations]] — Research, measurements, protocol investigations, and technical considerations spanning multiple hardware versions.
* [[Implementation Queue]] — Work sufficiently developed for Astra or another implementation session.

## How this notebook works

**Capture first, organize later.** Incomplete thoughts can remain in the Idea Inbox until there’s a useful reason to develop or organize them.

**Preserve reasoning.** Record alternatives, experiments, uncertainty, and why particular approaches were accepted or rejected.

**Distinguish proposals from decisions.** A discussion or proposal does not automatically establish a requirement. Decisions should identify their scope and supporting evidence.

**Promote work when ready.** An idea can move into the Implementation Queue once its objective, constraints, and validation expectations are sufficiently clear.

**Keep upstream contributions independent.** Pull requests to Gugic’s repository should explain their own context, implementation, and testing. Reviewers should never need to read this wiki to understand a PR.

**Keep implementation documentation with the implementation.** Actual firmware contracts, verified pin assignments, schematics, and source documentation belong in the appropriate repository directories. The wiki preserves the exploration and reasoning behind them.

## Current development direction

1. Establish a verified STM32 / WeAct pin and peripheral audit within `firmware-stm32/`.
2. Develop the corrected V0 PCB using the verified assignments.
3. Continue investigating and refining the protected V1 hardware.
4. Preserve V2 concepts without making them immediate development requirements.

These priorities can change as testing, implementation, and upstream collaboration progress.
