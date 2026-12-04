# Printed parts

[Guide index](README.md) · [Design](design.md) · **Printed parts** · [Bill of materials](bom.md) · [Assembly](assembly.md) · [Verification](verification.md) · [Known limitations](limitations.md)

---

STL files are in [`stl/`](../stl). They are exported in the assembled position, so rotate each part to the orientation in the table before slicing. Weights assume solid parts and PLA (1.24 g/cm³); with normal infill they come out lighter.

## Print settings

Suggested settings: 0.4 mm nozzle, 0.2 mm layers, PLA. The design was laid out for a Bambu Lab H2D-class printer; any well-tuned printer with a 0.4 mm nozzle should work.

In total there are 18 designs and 23 pieces, about 209 g of PLA if printed solid.

## Parts

| ID | Part | Qty | Preview | Size (mm) | Weight | Print orientation | Supports |
|---|---|---|---|---|---|---|---|
| KG01 | Base shell | 1 | <img src="../images/parts/01_base.png" width="120"> | 89.6 × 81.6 × 32.8 | 40.7 g | bottom face down | no |
| KG02 | Motor clamp | 1 | <img src="../images/parts/02_motor_cap.png" width="120"> | 59.8 × 51.3 × 7.5 | 5.4 g | top face down (flipped) | no |
| KG03 | Mid deck | 1 | <img src="../images/parts/03_deck.png" width="120"> | 82.1 × 74.0 × 23.0 | 16.3 g | bottom face down | no |
| KG04 | Servo table | 1 | <img src="../images/parts/04_servo_table.png" width="120"> | 68.0 × 60.2 × 32.1 | 10.5 g | table top face down | no |
| KG06 | Shoulder mount L / R | 2 | <img src="../images/parts/06_shoulder_pod.png" width="120"> | 9.9 × 25.4 × 28.3 | 1.6 g each | flat, hub up | no |
| KG07 | Upper body shell | 1 | <img src="../images/parts/07_bell.png" width="120"> | 89.5 × 84.2 × 48.0 | 26.1 g | bottom rim down | possibly at the top edge of the shoulder holes |
| KG08 | Shoulder cap | 1 | <img src="../images/parts/08_cap.png" width="120"> | 62.4 × 55.6 × 12.5 | 7.4 g | flat bottom down | no |
| KG09 | Gimbal ring | 1 | <img src="../images/parts/09_gimbal_ring.png" width="120"> | 29.6 × 29.6 × 5.0 | 2.0 g | flat | no |
| KG10 | Head frame | 1 | <img src="../images/parts/10_head_frame.png" width="120"> | 66.1 × 32.6 × 62.1 | 9.6 g | front face of the back plate down | no |
| KG11 | Face shell | 1 | <img src="../images/parts/11_face.png" width="120"> | 77.2 × 25.0 × 75.4 | 21.4 g | face down | no |
| KG12 | Back head shell | 1 | <img src="../images/parts/12_rear.png" width="120"> | 77.2 × 54.3 × 72.9 | 20.7 g | parting face down | yes, inside the top |
| KG13 | Arm L / R | 2 | <img src="../images/parts/13_forearm.png" width="120"> | 31.4 × 30.1 × 54.5 | 17.9 g each (about 7 g at 15 % infill) | inner flat face down | yes, under the two lugs |
| KG14 | Wheel L / R | 2 | <img src="../images/parts/14_wheels.png" width="120"> | Ø14.6 × 4.5 | 0.9 g each | flat | no |
| KG15 | Caster cup | 1 | <img src="../images/parts/15_caster_cup.png" width="120"> | Ø10.8 × 5.2 | 0.3 g | flange down | no |
| KG16 | Neck link L / R | 2 | <img src="../images/parts/16_neck_link.png" width="120"> | 5.6 × 3.6 × 39.7 | 0.8 g each | flat | no |
| KG17 | Neck crank L / R | 2 | <img src="../images/parts/17_neck_crank.png" width="120"> | 19.3 × 5.7 × 9.4 | 0.4 g each | slotted (back) face down | no |
| KG18 | Shoulder disc L / R | 2 | <img src="../images/parts/18_shoulder_disc.png" width="120"> | Ø36.0 × 16.3 | 3.0 g each | outer face down | no |

The print orientations follow from the geometry; not every part has been sliced and checked individually.

## File names

Every STL is named `KGxx_part_name[_L/_R].stl`, where `KGxx` is the ID in the table above and `_L` / `_R` marks the left and right versions of mirrored parts.

---

Next: [Bill of materials →](bom.md)
