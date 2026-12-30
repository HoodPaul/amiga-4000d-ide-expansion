# Changelog

## 30 December 2026 · Rev 0.1 hardware test

- Paul confirmed a perfect fit and working IDE expansion on an A4000D. He needed IDEfix to detect both IDE channels.
- Updated the [test log](docs/HARDWARE-TEST-LOG.md) and first-use guidance. The PCB and fabrication files are unchanged.

## 29 December 2026 · KiCad board previews

- Added front and rear KiCad renders of the bare Rev 0.1 IDE expansion board to the README. The original layout drawings remain available.

## 29 December 2026 · Project links, reproduction and safety

- Put the connector layout and prototype status first. Added links to the SD35VC0 mounting bracket, power distribution board and 1M×16 SIMM (Rev A7). Updated the SIMM link after the repository rename.
- Added the [safety notice](DISCLAIMER.md) and a warning in the README.
- Clarified [permission for personal and non-commercial builds](NOTICE.md#permission-to-reproduce) and how to request commercial use. The PCB and fabrication files are unchanged.

## Revision 0.1 - 26 October 2026

- Compact 58.42 × 55.88 mm four-layer PCB for the Amiga 4000 Desktop.
- Two 40-pin IDE outputs and a 34-pin floppy pass-through.
- Motherboard IDE/floppy sockets and two interrupt-isolation diodes underneath.
- Black-PCB appearance with white printing and underside UK Computing/JMC artwork.
- Top title: Amiga 4000D IDE Expansion. Port labels: IDE B / Secondary, IDE A / Primary and Floppy.
- Rear bottom-left revision label and connector references below the pin-1 labels.
- Printed labels at least 1 mm high, complete upper IDE B outline and pin-1 triangles concealed by the nominal connector bodies.
- Native KiCad check: zero DRC violations, zero unconnected pads and zero footprint errors.
- Copper, drills, outline and electrical mapping preserved during the final artwork changes.
- Paul reports the PCB package submitted for fabrication. Physical inspection, assembly, fit and functional testing remain pending.
- Initial GitHub project includes CAD, manufacturing files, BOM, previews, build documentation and AI handover instructions.
