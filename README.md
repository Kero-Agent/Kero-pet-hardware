# Kero: Desktop Companion Robot (Hardware, KG Revision)

**[Project site](https://kero-agent.github.io/kero-pet/)** · [Design](guide/design.md) · [Printed parts](guide/printing.md) · [Bill of materials](guide/bom.md) · [Assembly](guide/assembly.md) · [Firmware](https://github.com/Kero-Agent/kero-pet-firmware)

<p>
<img src="images/hero/whole_front.png" width="32%">
<img src="images/hero/whole_back.png" width="32%">
<img src="images/hero/inside.png" width="32%">
</p>

Kero is a small, fully 3D-printed desktop companion robot. It drives on two wheels, nods and tilts its head through a two-servo neck linkage, and has two arms with two degrees of freedom each. A round display serves as the face, and a camera and microphones sit in the head.

This repository contains the **printable mechanical hardware** for the KG revision: print-ready STL files, renders, motion previews, a bill of materials and assembly instructions. The firmware for the main board is in [kero-pet-firmware](https://github.com/Kero-Agent/kero-pet-firmware).

| | |
|---|---|
| Overall size | about 122 W × 82 D × 163 H mm |
| Printed parts | 18 designs, 23 pieces, about 209 g of PLA if printed solid |
| Actuators | 6 × 2 g micro servos (arm swing ×2, arm open ×2, neck ×2), 2 × GB06 gear motors |
| Head | round display, camera above the display, main controller board inside the head |
| Status | **Design verified in CAD; this revision has not been printed yet** (see [known limitations](guide/limitations.md)) |

## Motion

| Arms | Head |
|---|---|
| <img src="media/arm_motion.gif" width="100%"> | <img src="media/head_motion.gif" width="100%"> |
| Arm swing ±150°, opening 0 to 55° ([MP4](media/arm_motion.mp4)) | Nod −8° / +15°, side tilt ±10° ([MP4](media/head_motion.mp4)) |

## How it is built

The body is a stack of printed layers: base shell with the drive motors and caster, battery, mid deck with the power board, and a servo table carrying the four body servos. Each arm is driven directly by two servos, one inside the body and one hidden in a rotating shoulder disc. The head rides on a hollow gimbal ring, pushed by two neck servos through printed links, and holds the display, the camera and the main board.

Details, with renders of every sub-assembly, are in the [design overview](guide/design.md).

## Documentation

| Guide | What's in it |
|---|---|
| [Design overview](guide/design.md) | how the body, arms, neck, head and chassis are laid out, and their range of motion |
| [Printed parts](guide/printing.md) | print settings and all 18 part designs: size, weight, orientation, supports |
| [Bill of materials](guide/bom.md) | purchased parts, screws, and how to trim the servo horns |
| [Assembly](guide/assembly.md) | 24 steps in four stages, with renders |
| [Design verification](guide/verification.md) | CAD collision checks and operating limits |
| [Status and known limitations](guide/limitations.md) | what has not been tried on real hardware yet |

## Building one

1. **Print** the 23 pieces in [`stl/`](stl), rotated as listed in [Printed parts](guide/printing.md).
2. **Buy** the servos, motors, electronics and screws on the [Bill of materials](guide/bom.md), and trim the servo horns.
3. **Assemble** the chassis, servo table, body and arms, and head following [Assembly](guide/assembly.md).
4. **Flash** the [firmware](https://github.com/Kero-Agent/kero-pet-firmware) (it can be flashed straight from the browser) and bring up one module at a time.

## Repository contents

| Path | Contents |
|---|---|
| [`guide/`](guide) | the documentation listed above |
| [`stl/`](stl) | 23 print-ready STL files (in assembled position), named `KGxx_part_name[_L/_R].stl` |
| [`images/hero/`](images/hero) | whole-robot renders |
| [`images/parts/`](images/parts) | one render per part design |
| [`images/assembly/`](images/assembly) | sub-assembly renders used in the guides |
| [`media/`](media) | arm and head motion previews (MP4 and GIF) |

## Related repositories

| Repository | Contents |
|---|---|
| [kero-pet-firmware](https://github.com/Kero-Agent/kero-pet-firmware) | ESP32-S3 firmware for the main board, and a browser-based debug console |
| [kero-pet](https://github.com/Kero-Agent/kero-pet) | the [project site](https://kero-agent.github.io/kero-pet/), which brings hardware and firmware together |

## Acknowledgements

The overall proportions take inspiration from the open-source ElectronBot desktop robot; Kero is scaled up about 1.6× to leave room for wiring, a larger battery and direct-drive arms. All parts in this repository were designed from scratch with parametric Python scripts in Autodesk Fusion and CadQuery.
