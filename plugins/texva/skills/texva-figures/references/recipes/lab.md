# Recipe: lab setups (thí nghiệm hoá học, vật lí, sinh học)

Way: `spec.shapes` with the lab symbols (`testtube`, `beaker`, `erlenmeyer`, `flaskround`, `trough`, `burner`, `funnel`,
`pipette`, `burette`, `petridish`, `glasstube`, `stopper`, `microscope`), plus plain shapes for what has no symbol.

1. **A symbol is drawn upright in its box: give it its natural box** (a test tube is narrow and tall: 1.2 wide × 4 high;
   a beaker about 3 × 3.5) and turn it with `rotate` (degrees, counter-clockwise). A wide box squashes it: a tilted test
   tube drawn in a 4 × 1.2 box became a dish.
2. Liquids: `liquid` 0–1 and `liquidcolor`; the liquid always fills from the CLOSED end. A tube turned upside down to
   collect a gas over water therefore needs its water as a separate `rect` near its mouth (gas at the top, water below),
   drawn before the tube.
3. Delivery tubes and stands: `polyline` with the corners, from the mouth of one vessel into the other.
4. A bench line under everything (a thin `rect`), the burner under the part it heats.
5. Labels: `text` beside each part (not over it), formulas in `$…$`: "$KMnO_4$", "Khí $O_2$", "Chậu nước".
6. Look like a teacher: is it physically right (gas collects at the top, the tube's mouth slightly down when heating a
   solid, the delivery tube ends inside the collecting vessel)?

Examples: dieu-che-oxi-day-nuoc.json (heating KMnO₄, collecting O₂ over water), thi-nghiem-dun-nong.json
