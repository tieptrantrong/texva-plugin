# Recipe: flowcharts and block diagrams (sơ đồ khối, lưu đồ thuật toán)

Way: `svg`. Arrowheads, alignment and branch labels are easiest to get right there.

0. **The logic first, as a list, checked against the solution**: every case the solution names is a path in the chart
   (ax + b = 0: a ≠ 0 → x = −b/a; a = 0 and b = 0 → vô số nghiệm; a = 0 and b ≠ 0 → vô nghiệm). A run that cut a case drew
   "a ≠ 0? → Không → Vô nghiệm", which is wrong. Every decision has TWO exits, each labelled (Có/Không).
1. Grid first: one column at x = W/2 for the main path, boxes 140 × 40 with a gap of 30 between rows; side branches one
   column to the right (x + 170). Write every box's x, y before the SVG.
2. Shapes: start/end = `rect` with `rx` = half the height; process = `rect`; input/output = `polygon` parallelogram;
   decision = `polygon` diamond.
3. Connectors: `line` (or `polyline` for a corner) from box edge to box edge, with `marker-end="url(#m)"` and ONE
   `<marker id="m">` in `<defs>`: they become the editor's own arrows.
4. Branch words (Có/Không, Đúng/Sai): small `text` next to the START of the branch's arrow, never inside or on a box.
5. Text centred with `text-anchor="middle"`, maths in `$…$` ("$a \ne 0$?", "$x = -\frac{b}{a}$"), `font-size` from the
   size rule of the skill (viewBox 580 wide at 12 cm → 16).
6. Look: every box reached by an arrow, every decision with two labelled exits, every branch ends somewhere, no label over a
   line, and the paths match the solution's cases one for one.

Example: so-do-quy-trinh.svg
