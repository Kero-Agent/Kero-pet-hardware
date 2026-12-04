# Design overview

[Guide index](README.md) · **Design** · [Printed parts](printing.md) · [Bill of materials](bom.md) · [Assembly](assembly.md) · [Verification](verification.md) · [Known limitations](limitations.md)

---

The body is stacked from bottom to top: base shell (motors and caster) → motor clamp and battery → mid deck and power board → a dedicated wiring layer → servo table with four servos → shoulder cap. The head is stacked from front to back: face shell → display → head frame → main controller board → Dupont wiring → back head shell.

## Arms (direct drive, two axes)

The arm-swing servo lies inside the body and carries a **shoulder mount** on its output shaft. The arm-opening servo is recessed in a Ø37.6 mm hole in the side of the body shell, mounted on the back of a **shoulder disc** that rotates together with the swing axis. When the arm swings, the disc turns in place inside the hole, so the servo is never visible from outside. The arm is a chunky fin (30 × 14 × 49 mm) that hangs from the opening axis like an upper arm.

<p>
<img src="../images/assembly/a05_shoulder_in_body.png" width="32%">
<img src="../images/assembly/a05_arm_outside.png" width="32%">
<img src="../images/assembly/a05_arm_inside.png" width="32%">
</p>

## Neck (two servos, linkage)

Two neck servos lie head to head at the back of the servo table. Each drives a printed crank (12 mm lever arm) that pushes a printed **neck link** (5.5 × 3.6 × 40 mm) up to the head frame. M1 self-tapping screws serve as hinge pins at both ends. The head pivots on a **hollow gimbal ring** (21 mm bore); the 12-pin cable from the body to the head runs through the middle of the ring.

<p>
<img src="../images/assembly/a07_neck.png" width="45%">
<img src="../images/assembly/a03_servo_table.png" width="45%">
</p>

## Head

The display sits in the centre of the face, and its single 14-pin header points backwards. The Dupont connectors run straight back, and all display wiring stays inside the head. The main board slides sideways into a slot on the back of the head frame. The camera sits just above the display and plugs into the main board with a 21 mm ribbon. Two Ø1.6 mm sound holes on the left of the face line up with the microphones.

<p>
<img src="../images/assembly/a06_head_inside.png" width="45%">
<img src="../images/assembly/a06_head_below.png" width="45%">
</p>

## Chassis

Two GB06 gear motors with O-ring tyres sit in U-shaped cradles in the base shell and are held by a V-groove clamp plate. A Ø5 mm steel ball acts as the rear caster. The battery bay has 11 mm of clear height, sized for a 30 × 35 × 10 mm cell.

## Range of motion

| Joint | Range | Limited by |
|---|---|---|
| Head nod | −8° (down) / +15° (up) | the 4.5 mm neck: nodding further down presses the face onto the shoulder cap |
| Head tilt | ±10° | — |
| Arm swing | ±150° | the head, when the arm is closed; also the 2 g servo's own travel |
| Arm opening | 0 to 55° | the shoulder disc and its screws, from about 70° |

The collision checks behind these numbers are in [Design verification](verification.md#operating-limits).

---

Next: [Printed parts →](printing.md)
