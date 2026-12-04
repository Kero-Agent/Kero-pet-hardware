# Kero: Desktop Companion Robot (Hardware, KG Revision)

<p>
<img src="images/hero/whole_front.png" width="32%">
<img src="images/hero/whole_back.png" width="32%">
<img src="images/hero/inside.png" width="32%">
</p>

Kero is a small, fully 3D-printed desktop companion robot. It drives on two wheels, nods and tilts its head through a two-servo neck linkage, and has two arms with two degrees of freedom each. A round display serves as the face, and a camera and microphones sit in the head.

This repository contains the **printable mechanical hardware** for the KG revision: print-ready STL files, renders, motion previews, a bill of materials and assembly instructions.

| | |
|---|---|
| Overall size | about 122 W × 82 D × 163 H mm |
| Printed parts | 18 designs, 23 pieces, about 209 g of PLA if printed solid |
| Actuators | 6 × 2 g micro servos (arm swing ×2, arm open ×2, neck ×2), 2 × GB06 gear motors |
| Head | round display, camera above the display, main controller board inside the head |
| Status | **Design verified in CAD; this revision has not been printed yet** (see [Status and known limitations](#status-and-known-limitations)) |

## Motion

| Arms | Head |
|---|---|
| <img src="media/arm_motion.gif" width="100%"> | <img src="media/head_motion.gif" width="100%"> |
| Arm swing ±150°, opening 0 to 55° ([MP4](media/arm_motion.mp4)) | Nod −8° / +15°, side tilt ±10° ([MP4](media/head_motion.mp4)) |

## Design overview

The body is stacked from bottom to top: base shell (motors and caster) → motor clamp and battery → mid deck and power board → a dedicated wiring layer → servo table with four servos → shoulder cap. The head is stacked from front to back: face shell → display → head frame → main controller board → Dupont wiring → back head shell.

**Arms (direct drive, two axes).** The arm-swing servo lies inside the body and carries a **shoulder mount** on its output shaft. The arm-opening servo is recessed in a Ø37.6 mm hole in the side of the body shell, mounted on the back of a **shoulder disc** that rotates together with the swing axis. When the arm swings, the disc turns in place inside the hole, so the servo is never visible from outside. The arm is a chunky fin (30 × 14 × 49 mm) that hangs from the opening axis like an upper arm.

<p>
<img src="images/assembly/a05_shoulder_in_body.png" width="32%">
<img src="images/assembly/a05_arm_outside.png" width="32%">
<img src="images/assembly/a05_arm_inside.png" width="32%">
</p>

**Neck (two servos, linkage).** Two neck servos lie head to head at the back of the servo table. Each drives a printed crank (12 mm lever arm) that pushes a printed **neck link** (5.5 × 3.6 × 40 mm) up to the head frame. M1 self-tapping screws serve as hinge pins at both ends. The head pivots on a **hollow gimbal ring** (21 mm bore); the 12-pin cable from the body to the head runs through the middle of the ring.

<p>
<img src="images/assembly/a07_neck.png" width="45%">
<img src="images/assembly/a03_servo_table.png" width="45%">
</p>

**Head.** The display sits in the centre of the face, and its single 14-pin header points backwards. The Dupont connectors run straight back, and all display wiring stays inside the head. The main board slides sideways into a slot on the back of the head frame. The camera sits just above the display and plugs into the main board with a 21 mm ribbon. Two Ø1.6 mm sound holes on the left of the face line up with the microphones.

<p>
<img src="images/assembly/a06_head_inside.png" width="45%">
<img src="images/assembly/a06_head_below.png" width="45%">
</p>

**Chassis.** Two GB06 gear motors with O-ring tyres sit in U-shaped cradles in the base shell and are held by a V-groove clamp plate. A Ø5 mm steel ball acts as the rear caster. The battery bay has 11 mm of clear height, sized for a 30 × 35 × 10 mm cell.

## Printed parts

STL files are in [`stl/`](stl). They are exported in the assembled position, so rotate each part to the orientation in the table before slicing. Weights assume solid parts and PLA (1.24 g/cm³); with normal infill they come out lighter.

Suggested settings: 0.4 mm nozzle, 0.2 mm layers, PLA. The design was laid out for a Bambu Lab H2D-class printer; any well-tuned printer with a 0.4 mm nozzle should work.

| ID | Part | Qty | Preview | Size (mm) | Weight | Print orientation | Supports |
|---|---|---|---|---|---|---|---|
| KG01 | Base shell | 1 | <img src="images/parts/01_base.png" width="120"> | 89.6 × 81.6 × 32.8 | 40.7 g | bottom face down | no |
| KG02 | Motor clamp | 1 | <img src="images/parts/02_motor_cap.png" width="120"> | 59.8 × 51.3 × 7.5 | 5.4 g | top face down (flipped) | no |
| KG03 | Mid deck | 1 | <img src="images/parts/03_deck.png" width="120"> | 82.1 × 74.0 × 23.0 | 16.3 g | bottom face down | no |
| KG04 | Servo table | 1 | <img src="images/parts/04_servo_table.png" width="120"> | 68.0 × 60.2 × 32.1 | 10.5 g | table top face down | no |
| KG06 | Shoulder mount L / R | 2 | <img src="images/parts/06_shoulder_pod.png" width="120"> | 9.9 × 25.4 × 28.3 | 1.6 g each | flat, hub up | no |
| KG07 | Upper body shell | 1 | <img src="images/parts/07_bell.png" width="120"> | 89.5 × 84.2 × 48.0 | 26.1 g | bottom rim down | possibly at the top edge of the shoulder holes |
| KG08 | Shoulder cap | 1 | <img src="images/parts/08_cap.png" width="120"> | 62.4 × 55.6 × 12.5 | 7.4 g | flat bottom down | no |
| KG09 | Gimbal ring | 1 | <img src="images/parts/09_gimbal_ring.png" width="120"> | 29.6 × 29.6 × 5.0 | 2.0 g | flat | no |
| KG10 | Head frame | 1 | <img src="images/parts/10_head_frame.png" width="120"> | 66.1 × 32.6 × 62.1 | 9.6 g | front face of the back plate down | no |
| KG11 | Face shell | 1 | <img src="images/parts/11_face.png" width="120"> | 77.2 × 25.0 × 75.4 | 21.4 g | face down | no |
| KG12 | Back head shell | 1 | <img src="images/parts/12_rear.png" width="120"> | 77.2 × 54.3 × 72.9 | 20.7 g | parting face down | yes, inside the top |
| KG13 | Arm L / R | 2 | <img src="images/parts/13_forearm.png" width="120"> | 31.4 × 30.1 × 54.5 | 17.9 g each (about 7 g at 15 % infill) | inner flat face down | yes, under the two lugs |
| KG14 | Wheel L / R | 2 | <img src="images/parts/14_wheels.png" width="120"> | Ø14.6 × 4.5 | 0.9 g each | flat | no |
| KG15 | Caster cup | 1 | <img src="images/parts/15_caster_cup.png" width="120"> | Ø10.8 × 5.2 | 0.3 g | flange down | no |
| KG16 | Neck link L / R | 2 | <img src="images/parts/16_neck_link.png" width="120"> | 5.6 × 3.6 × 39.7 | 0.8 g each | flat | no |
| KG17 | Neck crank L / R | 2 | <img src="images/parts/17_neck_crank.png" width="120"> | 19.3 × 5.7 × 9.4 | 0.4 g each | slotted (back) face down | no |
| KG18 | Shoulder disc L / R | 2 | <img src="images/parts/18_shoulder_disc.png" width="120"> | Ø36.0 × 16.3 | 3.0 g each | outer face down | no |

The print orientations follow from the geometry; not every part has been sliced and checked individually.

## Bill of materials

### Purchased parts

| Item | Qty | Used for |
|---|---|---|
| 2 g micro servo, with stock horns, mounting screws and horn screw | 6 | arm swing ×2, arm open ×2, neck ×2 |
| GB06 micro gear motor | 2 | drive wheels |
| O-ring 13 × 1.5 mm | 2 | tyres |
| Steel ball Ø5 mm | 1 | rear caster |
| Self-adhesive bumper Ø8 × 2.5 mm | 1 | under the front of the base, stops forward tipping |
| LiPo battery 30 × 35 mm, ≤ 10 mm thick | 1 | foam-taped to the motor clamp |
| Camera module (8.5 mm square base, 6 mm total depth) | 1 | above the display; a 21 mm ribbon is long enough |
| Round display module with a 14-pin header | 1 | face |
| Main controller board (22 × 37.6 mm) | 1 | inside the head |
| Power board | 1 | on the mid deck |
| Double-sided foam tape, about 2 mm | a little | battery; between the display and the head frame |
| Tape or hot glue | a little | holds the camera in its seat |

### Fasteners

| Screw | Qty | Where |
|---|---|---|
| M2 × 12 | 10 | base shell → mid deck ×4; shoulder disc → shoulder mount ×6 |
| M2 × 10 | 4 | servo table → mid deck posts |
| M2 × 8 | 5 | shoulder cap ×3; back head shell ×2 |
| M2 × 6 | 17 | motor clamp ×4; power board ×2; head frame → face shell ×4; gimbal ring axes ×4; arm pivots ×2; main board lock ×1 |
| M1 × 4 self-tapping | 4 | stock double horn → shoulder mount hub |
| M1 × 6 self-tapping | 4 | neck link hinges (top and bottom) |

**Servo horns must be trimmed:** cut the double horns for the arm-swing servos to 5.5 mm from the shaft centre on both ends; cut the single horns for the arm-open and neck servos to 7 mm from the shaft centre. The arm-open servos do not need their mounting ears trimmed.

## Assembly

**Before you start:** power up all six servos and centre them.

### 1. Chassis

<p>
<img src="images/assembly/a01_chassis.png" width="45%">
<img src="images/assembly/a02_deck.png" width="45%">
</p>

1. Fit the O-rings on the wheels and press the wheels onto the motor shafts. Drop the motors (with wheels) into the U-shaped cradles of the base shell.
2. Push the caster cup into the hole at the rear of the base from the inside and drop in the steel ball.
3. Put on the motor clamp and tighten its 4 × M2 × 6 in a cross pattern until the motors can no longer turn or slide. A gap of about 0.6 mm between clamp and cradle is normal.
4. Foam-tape the battery onto the clamp; route the motor wires up past the two rear corners of the battery.
5. Tilt the front edge of the power board under the deck's retaining posts, lay it flat and fix it with 2 × M2 × 6.
6. Lower the mid deck into the base shell through the top opening. Pass the battery and motor wires up through the three holes and plug them in. Fix the deck from below with 4 × M2 × 12.

### 2. Servo table and neck drive

7. Mount the four body servos on the servo table with their stock screws through the ears.
8. Press a trimmed single horn into the slot on the back of each neck crank, push both onto the neck servo shaft and tighten the horn screw through the centre hole (at centre, the horn points horizontally outward).
9. Attach the lower end of each neck link to the crank tip with an M1 × 6 from the front. Screw it all the way in, then back off half a turn so the link turns freely.
10. Set the servo table on the four deck posts and fix it with 4 × M2 × 10. Drop the servo cables through the central opening and plug them into the power board. Plug the 12-pin cable into the power board and leave its other end on top.

### 3. Body shell and arms

<img src="images/assembly/a04_body.png" width="45%">

11. Lower the upper body shell over the stack; its bottom rim locks onto the tongue of the base shell.
12. Put on the shoulder cap: the neck links pass through the two long slots and the 12-pin cable through the central opening. Fix with 3 × M2 × 8.
13. Press a trimmed double horn into the slot on the end of the shoulder mount hub and fix it with 2 × M1 × 4. Pass the shoulder mount through the shoulder hole from outside, press it onto the arm-swing servo shaft and tighten the horn screw through the centre hole.
14. Outside the body, put the arm-open servo into the pocket on the back of the shoulder disc and fix it with its ear screws.
15. Slide the arm's two lugs into the two slots on the face of the disc, with the rear lug over the output shaft. From behind, press a trimmed single horn onto the shaft and tighten the horn screw. Use one M2 × 6 as the pivot through the front lug.
16. Feed the arm-open servo cable into the body through the shoulder hole, past the open sides of the shoulder mount. Push the whole disc into the shoulder hole and fix it to the shoulder mount with 3 × M2 × 12 through the top three holes (reachable with the arm hanging down).

### 4. Head

<p>
<img src="images/assembly/a06_head_frame_rear.png" width="45%">
<img src="images/assembly/a07_neck.png" width="45%">
</p>

17. Plug 14 Dupont wires onto the display header. Slide the display flat into the locating ring from behind the face shell; the Dupont connectors point straight back and rest in the groove in the chin. Put the camera in its seat above the display and **fix it with a strip of tape or a dot of hot glue** (the seat only locates it; nothing presses on it from behind).
18. Slide the main board sideways into the slot on the back of the head frame and lock it with one M2 × 6 in the lower-right corner. Plug the camera ribbon into J3 on the top edge of the board.
19. Put foam tape on the front of the head frame back plate, press it onto the display from behind and fix it with 4 × M2 × 6 into the face shell bosses.
20. Bend the 14 display wires upward inside the head and plug them into J4 on the back of the main board.
21. Place the gimbal ring between the front and rear supports on the shoulder cap and fit one M2 × 6 at the front and one at the rear (roll axis).
22. Straddle the ring with the two fork arms of the head frame and fit one M2 × 6 on each side (pitch axis). Screw all four axis screws fully in, then back off half a turn.
23. Attach the upper ends of the neck links to the fork-arm tips with M1 × 6 from behind (fully in, then back off half a turn). Pull the 12-pin cable up through the ring and plug it into J1 on the main board.
24. Slide on the back head shell and fix it with one M2 × 8 on each side.

## Design verification

All checks were run in Autodesk Fusion as Boolean intersections between the actual part bodies; any overlap larger than 0.1 to 0.3 mm³ counts as a collision. The space taken by connectors and wires (above the power-board sockets, Dupont connectors and their bend zones for the display and the main board) was modelled as reference bodies and included in the checks. Every motion check was paired with a control run pushed past the limit, to confirm the check really detects collisions.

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

### Operating limits

- **Head:** nod down 8°, nod up 15°, tilt ±10°. The neck is only 4.5 mm long, so nodding further down presses the front of the head onto the shoulder cap.
- **Arm opening:** up to 55°. 60° is still clear; at 70° the top of the arm touches the shoulder disc and its screws.
- **Arm swing:** ±150° with the arm closed. With the arm closed, raising it past about 165° hits the head; with the arm open 60°, a full 180° is clear. In practice the range is also limited by the 2 g servo's own travel.

## Status and known limitations

This is a CAD-verified design that **has not been printed or assembled yet**. Please treat it as a work in progress.

- Clearances and hole sizes carry over from the previous revision (KF). Printing KF led to three fixes (mid deck, wheel D-holes, motor clamp), and all three are included here.
- **Neck hinges:** the link holes are hourglass-shaped (Ø1.3 mm at the waist, Ø1.8 mm at the mouths) so the M1 screw can both rotate and tilt; the top hinge tilts up to 17.7°. Expect a little play in the head; it has not been measured.
- **Display header** position (24.5 mm below the display centre, ±17 mm wide) is assumed, not measured on real hardware.
- **Main board slot** is designed for a 22 × 37.6 mm board with no components within 0.9 mm of the edge; the lips overlap the board by 0.8 mm. Not tried with the real board.
- **Camera seat** is sized for an 8.5 mm square base, Ø7 mm lens barrel and 6 mm total depth, and is only 2.6 mm deep, so the camera must be fixed with tape or glue.
- **Stock servo horn dimensions** (hole spacing 4 / 6 / 8 mm, arm width 4.5 mm, hub Ø6 mm) are estimates.
- **No mounting points yet** for a speaker or a power switch.
- **Head centre of mass** is about 8 mm in front of the gimbal ring, so the neck servos hold a small constant load (estimated about 0.02 kg·cm, roughly a tenth of a 2 g servo's rated torque). Not measured.
- **Shoulder cap** has a large rounded central opening; its stiffness has not been verified.
- The battery bay is sized for a 10 mm thick cell.

## Repository contents

| Path | Contents |
|---|---|
| `stl/` | 23 print-ready STL files (in assembled position), named `KGxx_part_name[_L/_R].stl` |
| `images/hero/` | whole-robot renders |
| `images/parts/` | one render per part design |
| `images/assembly/` | sub-assembly renders used in the assembly guide |
| `media/` | arm and head motion previews (MP4 and GIF) |

## Acknowledgements

The overall proportions take inspiration from the open-source ElectronBot desktop robot; Kero is scaled up about 1.6× to leave room for wiring, a larger battery and direct-drive arms. All parts in this repository were designed from scratch with parametric Python scripts in Autodesk Fusion and CadQuery.
