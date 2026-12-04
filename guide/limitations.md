# Status and known limitations

[Guide index](README.md) · [Design](design.md) · [Printed parts](printing.md) · [Bill of materials](bom.md) · [Assembly](assembly.md) · [Verification](verification.md) · **Known limitations**

---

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

If you print and build this revision, reports on any of the points above are very welcome as GitHub issues.

---

[← Back to the guide index](README.md)
