A simple, inexpensive, open-hardware alternative to breadboard wiring. This track focuses on correcting the earlier PCB design so people can build their own adapters.

The current direction is to use verified STM32 / WeAct pin assignments before developing the corrected PCB.

## Copper trace routing

**V0 layout decision, 17 November 2026.** Starting with v0.2, route copper traces without sharp 90° bends. Where a run needs to change direction by 90°, two 45° bends are one way to do it.

The archived v0.1 KiCad board has square bends on both USB data traces (`USB_DP` and `USB_DM`). Its saved DRC report lists zero violations, so that report alone does not demonstrate compliance with this rule. Inspect the routed copper on both layers before generating v0.2 manufacturing files. If reusing `tools/gen_carrier.py`, update its routing there so regenerating the board preserves the correction.

The v0.1 archive contains the KiCad schematic, PCB, custom WeAct footprint, layout generator, and Gerbers. These document how the carrier was drawn. The archive contains no CubeMX `.ioc` file. See [[Shared Investigations]] for the STM32/WeAct pin audit.

[[Home]]