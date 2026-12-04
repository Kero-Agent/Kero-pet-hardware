# Design verification

[Guide index](README.md) · [Design](design.md) · [Printed parts](printing.md) · [Bill of materials](bom.md) · [Assembly](assembly.md) · **Verification** · [Known limitations](limitations.md)

---

All checks were run in Autodesk Fusion as Boolean intersections between the actual part bodies; any overlap larger than 0.1 to 0.3 mm³ counts as a collision. The space taken by connectors and wires (above the power-board sockets, Dupont connectors and their bend zones for the display and the main board) was modelled as reference bodies and included in the checks. Every motion check was paired with a control run pushed past the limit, to confirm the check really detects collisions.

## Checks

| Check | Range | Result |
|---|---|---|
| Static | 23 printed parts + all reference bodies, 1537 pairs | **0 collisions** |
| Head and neck links | nod −8° / +15° × tilt ±10°, 9 poses; the ring follows the tilt, both cranks turn to their solved angles and the links follow | **0 collisions** |
| Head, 1.5° over travel | nod −9.5° / +16.5° × tilt ±11.5° | only the lower edge of the face shell grazes the shoulder cap (0.8 mm³) at the "nod down + tilt" corner |
| Head, control | 12° beyond each limit | collisions found (check works) |
| Arms | swing −150° … +150° (30° steps) × open 0 / 27.5 / 55°, both sides; mount, disc and servo move with the arm | **0 collisions** |
| Arms, control | closed 12° further inward | collision with the shell found (check works) |
| Mid deck insertion | 53 steps lowering it into the base; repeated with the part grown 0.2 mm; control grown 0.6 mm | 0 / 0 / 34 steps flagged (check works) |
| Other assembly paths | 9 insertion paths (body shell, shoulder cap, back head shell, display with Dupont connectors, head frame, main board into its slot, shoulder mount through the shoulder hole, disc onto the mount, servo into the disc) | **0 collisions** |
| STL meshes | 23 files | all closed, single-shell, no degenerate or flipped faces |

## Operating limits

- **Head:** nod down 8°, nod up 15°, tilt ±10°. The neck is only 4.5 mm long, so nodding further down presses the front of the head onto the shoulder cap.
- **Arm opening:** up to 55°. 60° is still clear; at 70° the top of the arm touches the shoulder disc and its screws.
- **Arm swing:** ±150° with the arm closed. With the arm closed, raising it past about 165° hits the head; with the arm open 60°, a full 180° is clear. In practice the range is also limited by the 2 g servo's own travel.

---

Next: [Known limitations →](limitations.md)
