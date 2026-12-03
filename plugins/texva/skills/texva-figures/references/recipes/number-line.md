# Recipe: number lines, intervals, sets (trục số, khoảng, tập hợp)

Way: `spec.shapes`.

1. `numberline`: 2 points = its two ends on one horizontal line ([[-5,0],[5,0]]); ticks and numbers come with it.
2. `interval`: 2 points = the interval's ends ON THE SAME LINE as the numberline ([[-3,0],[2,0]]), `openleft` / `openright`
   true for an open end; a `stroke` colour and a thicker `line width` make it read.
3. The interval's name as a `text` in `$…$` just above it: `"$(-3; 2]$"`.
4. Venn diagrams: `venn2` / `venn3` in a box, set names as `text`.

Example: truc-so-khoang.json
