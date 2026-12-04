# Kero hardware guide

Documentation for the KG revision of the Kero mechanical hardware. For a short introduction, see the [repository README](../README.md); for the whole project (hardware, firmware and web console), see the [project site](https://kero-agent.github.io/kero-pet/).

## Building one

Read these in order:

| # | Guide | What's in it |
|---|---|---|
| 1 | [Printed parts](printing.md) | print settings and all 18 part designs: size, weight, orientation, supports |
| 2 | [Bill of materials](bom.md) | purchased parts, screws, and how to trim the servo horns |
| 3 | [Assembly](assembly.md) | 24 steps in four stages, with renders |

Then flash the firmware: see [kero-pet-firmware](https://github.com/Kero-Agent/kero-pet-firmware).

## Reference

| Guide | What's in it |
|---|---|
| [Design overview](design.md) | how the body, arms, neck, head and chassis are laid out, and their range of motion |
| [Design verification](verification.md) | the CAD collision checks and the resulting operating limits |
| [Status and known limitations](limitations.md) | what has not been tried on real hardware yet |

## Editing these docs

- One topic per file; the repository README only introduces the project and links here.
- Images live in [`../images/`](../images) and are referenced with relative paths (`../images/...`).
- Each page starts with the same navigation line. When adding a page, add it to that line on every page and to the tables above.
