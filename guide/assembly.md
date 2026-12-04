# Assembly

[Guide index](README.md) · [Design](design.md) · [Printed parts](printing.md) · [Bill of materials](bom.md) · **Assembly** · [Verification](verification.md) · [Known limitations](limitations.md)

---

Assembly takes 24 steps in four stages: [chassis](#1-chassis), [servo table and neck drive](#2-servo-table-and-neck-drive), [body shell and arms](#3-body-shell-and-arms) and [head](#4-head).

## Before you start

- Print all 23 pieces ([Printed parts](printing.md)).
- Have every purchased part and screw on the [Bill of materials](bom.md) at hand.
- Trim the servo horns as described in [Trimming the servo horns](bom.md#trimming-the-servo-horns).
- **Power up all six servos and centre them.** With the [Kero firmware](https://github.com/Kero-Agent/kero-pet-firmware), `servo all 90` on the serial console moves 180° servos to their middle (see the firmware's [command reference](https://github.com/Kero-Agent/kero-pet-firmware/blob/main/guide/commands.md)).

## 1. Chassis

<p>
<img src="../images/assembly/a01_chassis.png" width="45%">
<img src="../images/assembly/a02_deck.png" width="45%">
</p>

1. Fit the O-rings on the wheels and press the wheels onto the motor shafts. Drop the motors (with wheels) into the U-shaped cradles of the base shell.
2. Push the caster cup into the hole at the rear of the base from the inside and drop in the steel ball.
3. Put on the motor clamp and tighten its 4 × M2 × 6 in a cross pattern until the motors can no longer turn or slide. A gap of about 0.6 mm between clamp and cradle is normal.
4. Foam-tape the battery onto the clamp; route the motor wires up past the two rear corners of the battery.
5. Tilt the front edge of the power board under the deck's retaining posts, lay it flat and fix it with 2 × M2 × 6.
6. Lower the mid deck into the base shell through the top opening. Pass the battery and motor wires up through the three holes and plug them in. Fix the deck from below with 4 × M2 × 12.

## 2. Servo table and neck drive

<p>
<img src="../images/assembly/a03_servo_table.png" width="45%">
<img src="../images/assembly/a03_servo_table_rear.png" width="45%">
</p>

7. Mount the four body servos on the servo table with their stock screws through the ears.
8. Press a trimmed single horn into the slot on the back of each neck crank, push both onto the neck servo shaft and tighten the horn screw through the centre hole (at centre, the horn points horizontally outward).
9. Attach the lower end of each neck link to the crank tip with an M1 × 6 from the front. Screw it all the way in, then back off half a turn so the link turns freely.
10. Set the servo table on the four deck posts and fix it with 4 × M2 × 10. Drop the servo cables through the central opening and plug them into the power board. Plug the 12-pin cable into the power board and leave its other end on top.

## 3. Body shell and arms

<p>
<img src="../images/assembly/a04_body.png" width="45%">
<img src="../images/assembly/a05_arm_rear.png" width="45%">
</p>

11. Lower the upper body shell over the stack; its bottom rim locks onto the tongue of the base shell.
12. Put on the shoulder cap: the neck links pass through the two long slots and the 12-pin cable through the central opening. Fix with 3 × M2 × 8.
13. Press a trimmed double horn into the slot on the end of the shoulder mount hub and fix it with 2 × M1 × 4. Pass the shoulder mount through the shoulder hole from outside, press it onto the arm-swing servo shaft and tighten the horn screw through the centre hole.
14. Outside the body, put the arm-open servo into the pocket on the back of the shoulder disc and fix it with its ear screws.
15. Slide the arm's two lugs into the two slots on the face of the disc, with the rear lug over the output shaft. From behind, press a trimmed single horn onto the shaft and tighten the horn screw. Use one M2 × 6 as the pivot through the front lug.
16. Feed the arm-open servo cable into the body through the shoulder hole, past the open sides of the shoulder mount. Push the whole disc into the shoulder hole and fix it to the shoulder mount with 3 × M2 × 12 through the top three holes (reachable with the arm hanging down).

## 4. Head

<p>
<img src="../images/assembly/a06_head_frame_rear.png" width="45%">
<img src="../images/assembly/a07_neck.png" width="45%">
</p>

17. Plug 14 Dupont wires onto the display header. Slide the display flat into the locating ring from behind the face shell; the Dupont connectors point straight back and rest in the groove in the chin. Put the camera in its seat above the display and **fix it with a strip of tape or a dot of hot glue** (the seat only locates it; nothing presses on it from behind).
18. Slide the main board sideways into the slot on the back of the head frame and lock it with one M2 × 6 in the lower-right corner. Plug the camera ribbon into J3 on the top edge of the board.
19. Put foam tape on the front of the head frame back plate, press it onto the display from behind and fix it with 4 × M2 × 6 into the face shell bosses.
20. Bend the 14 display wires upward inside the head and plug them into J4 on the back of the main board.
21. Place the gimbal ring between the front and rear supports on the shoulder cap and fit one M2 × 6 at the front and one at the rear (roll axis).
22. Straddle the ring with the two fork arms of the head frame and fit one M2 × 6 on each side (pitch axis). Screw all four axis screws fully in, then back off half a turn.
23. Attach the upper ends of the neck links to the fork-arm tips with M1 × 6 from behind (fully in, then back off half a turn). Pull the 12-pin cable up through the ring and plug it into J1 on the main board.
24. Slide on the back head shell and fix it with one M2 × 8 on each side.

## After assembly

Flash the firmware and bring up one module at a time, following the firmware's [Getting started](https://github.com/Kero-Agent/kero-pet-firmware/blob/main/guide/getting-started.md) guide. Keep the head and arms inside their [operating limits](verification.md#operating-limits).

---

Next: [Design verification →](verification.md)
