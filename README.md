# Amiga 4000D IDE Expansion

**Revision 0.1** adds two 40-pin IDE headers and a 34-pin floppy pass-through to the **Amiga 4000 Desktop**. Each IDE header is designed for a master and slave pair with compatible software.

> [!WARNING]
> **Hobbyist project. Build and use at your own risk.**
>
> Developed with AI assistance under human guidance. Designs may contain errors or untested revisions. Always independently verify before manufacturing, assembling or connecting to valuable hardware.
>
> Please read the full [Disclaimer and Safety Notice](DISCLAIMER.md) before proceeding.

**Tested on an A4000D** · The Rev 0.1 board fitted perfectly and worked. Paul needed **IDEfix** for the Amiga to recognise both IDE channels. See the [hardware test log](docs/HARDWARE-TEST-LOG.md) for the result and outstanding checks.

The two motherboard sockets and both interrupt diodes fit underneath. These KiCad renders show the bare board with black solder mask, white silkscreen and gold (ENIG) pads.

<p align="center">
  <img src="previews/kicad-front.png" width="48%" alt="Front of the A4000D IDE expansion board with two IDE headers and a floppy pass-through">
  <img src="previews/kicad-rear.png" width="48%" alt="Rear of the A4000D IDE expansion board with the two motherboard sockets and diode positions">
</p>

[Front layout drawing](previews/appearance-front.png) · [Rear layout drawing](previews/appearance-rear.png)

## Downloads

- [Rev 0.1 prototype release and notes](https://github.com/HoodPaul/amiga-4000d-ide-expansion/releases/tag/v0.1)
- [Full KiCad project ZIP](https://github.com/HoodPaul/amiga-4000d-ide-expansion/releases/download/v0.1/A4000D_IDE_Expansion_Rev0_1_KiCad_Project.zip)
- [Submitted Gerber and drill ZIP](https://github.com/HoodPaul/amiga-4000d-ide-expansion/releases/download/v0.1/A4000D_IDE_Expansion_Rev0_1_Gerbers.zip)

## PCB and files

Open [Amiga4000_IDE_Expansion.kicad_pro](Amiga4000_IDE_Expansion.kicad_pro) in **KiCad 7.0 or newer**. Embedded symbols and project-local footprints are included.

| Property | Revision 0.1 |
|---|---|
| Outline | **58.42 × 55.88 mm** |
| Nominal PCB thickness | **1.6 mm** |
| Copper layers | **Four** |
| F.Cu | Front signals and pads |
| In1.Cu | Ground plane |
| In2.Cu | Ground plane |
| B.Cu | Rear signals and pads |
| Track / minimum copper clearance | **0.254 / 0.200 mm** |
| Through vias | **0.60 mm diameter / 0.30 mm drill** |
| Connector / diode drills | **1.00 / 0.80 mm** |
| Connector pitch | **2.54 mm**, between columns and rows |
| Motherboard IDE-to-floppy centre spacing | **9.144 mm**, with lengthwise centres aligned |

The board is nominally just narrower than the selected standard 40-pin header body outline. Check the mating heights and clearances with your own connectors and drive cage.

## Connectors and parts

| Reference | Qty | Function | Fitted side |
|---|---:|---|---|
| J1 | 1 | Motherboard IDE, female 2×20 PCB socket | Bottom |
| J2 | 1 | IDE A / Primary, male 2×20 IDC box header | Top |
| J3 | 1 | IDE B / Secondary, male 2×20 IDC box header | Top |
| J4 | 1 | Motherboard floppy, female 2×17 PCB socket | Bottom |
| J5 | 1 | Floppy pass-through, male 2×17 IDC box header | Top |
| D1, D2 | 2 | 1N4148 axial DO-35 diodes, 7.62 mm lead spacing | Bottom |

Use the [BOM](BOM.csv) and [assembly guide](docs/ASSEMBLY.md). J1 and J4 must have the **same mating height** and seat together without bending the motherboard or expansion PCB. Manufacturer part numbers have not yet been approved.

## IDE operation

| Output | Intended device arrangement |
|---|---|
| IDE A / Primary | Master and slave on one IDE cable |
| IDE B / Secondary | Master and slave on a second IDE cable |

Data and most control signals share the motherboard bus. The host select signals distinguish the two device pairs. D1 and D2 combine the channels' interrupt outputs while isolating them from one another. The secondary channel needs compatible four-device IDE software. If you can see devices on IDE A (J2) only, check that IDEfix is active before troubleshooting IDE B (J3).

This is an unbuffered interface. Keep cables short and configure drives explicitly as master or slave. Drives and CF adapters need their normal separate power supply. See the [electrical notes](docs/ELECTRICAL.md) for the deliberate pin exceptions, including output pin 38. No DMA or performance claim is made.

The floppy connector passes all 34 positions through and provides a second mechanical support point. It does not decode IDE channel selection.

## Manufacturing

The [revision 0.1 manufacturing ZIP](fabrication/REV0.1/A4000D_IDE_Expansion_Rev0_1_Gerbers.zip) is the exact ZIP supplied for the submitted PCB, with a descriptive filename. Its bytes are retained unchanged. Raw Gerbers and Excellon drills are also included.

Use the [fabrication settings](docs/FABRICATION.md) and [layer file map](docs/layer-file-map.txt). Black mask and white silkscreen are selected on the manufacturer's order form. The project recommends 1 oz outer copper and standard 0.5 oz inner copper. The final paid order options and quantity have not been supplied to this repository.

Revision 0.1 printing uses at least 1 mm label height and 0.15 mm strokes. The top IDE B outline is complete. The pin-1 triangles sit within the nominal header plastic rails so they are concealed after assembly. UK Computing and JMC artwork is on the underside, with REV 0.1 at the rear bottom left.

## Validation and remaining work

The final KiCad 7.0.11 report contains **zero DRC violations, zero unconnected pads and zero footprint errors**. The PCB has **192 component pads, 56 nets and 77 vias**. Pin maps and unchanged copper, drill and outline exports were checked after the printing changes. See [validation](docs/VALIDATION.md).

The first hardware test confirmed fit and detection of both IDE channels with IDEfix. The [test log](docs/HARDWARE-TEST-LOG.md) tracks separate checks for floppy operation, master/slave pairs, all four devices together, boot behaviour and sustained transfers.

Run the portable audit from the repository root:

```sh
python3 -m pip install -r source/requirements.txt
python3 source/verify_design.py
```

## Project contents

For design work, start with the [documentation index](docs/README.md), [current handover](docs/AI-HANDOVER.md) and [project instructions](AGENTS.md).

| Path | Purpose |
|---|---|
| Root KiCad files and A4000_Local.pretty | Authoritative editable CAD |
| [BOM.csv](BOM.csv) | Quantities and purchasing requirements per board |
| [docs/](docs/) | Assembly, fabrication, electrical notes and AI handover |
| [previews/](previews/) | Front/rear appearance and schematic PDF |
| [fabrication/REV0.1/](fabrication/REV0.1/) | Submitted manufacturing ZIP and raw files |
| [verification/](verification/) | Pin maps, DRC, preservation records and frozen hashes |
| [source/](source/) | Portable audit and native KiCad checking/export tools |
| [NOTICE.md](NOTICE.md) | Collaboration, supplied artwork and library notices |

## Reproduction

You may make this board or have it made for **personal and non-commercial use only**. We charge no licence fee. Please [contact us](https://ukcomputing.co.uk/contact-us/) for permission before selling boards or kits or making any other commercial use of the design. See the [reproduction terms](NOTICE.md#permission-to-reproduce).

## Attribution

Project collaboration: **Paul, UK Computing Limited; Jon, JMC Electronics; and AI assistance through Codex**. The collaborators ask that the UK Computing and JMC artwork remains in its existing positions on shared versions and manufactured boards derived from this design, with the project and template credits retained. See [attribution and supplied artwork](NOTICE.md).

## Related projects

- [Amiga power distribution board](https://github.com/HoodPaul/amiga-power-distribution) · Supply drives and accessories from a protected floppy power lead.
- [A4000 SD-to-IDE bracket](https://github.com/HoodPaul/amiga-3d-prints/tree/main/sd35vc0-expansion-bay-bracket) · Mount an SD35VC0 adaptor in the expansion bay.
- [Amiga 72-pin FPM SIMM (1M×16)](https://github.com/HoodPaul/amiga-72pin-fpm-simm-1mx16) · Build 4 MB or 8 MB SIMMs for the A4000 motherboard.

[Browse all our public Amiga projects on GitHub](https://github.com/search?q=user%3AHoodPaul+topic%3Aamiga+fork%3Atrue+is%3Apublic&type=repositories)
