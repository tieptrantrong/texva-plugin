# Recipe: plane geometry (tam giác, tứ giác, đường tròn, tiếp tuyến)

Way: `spec.construction`. The editor computes every derived point; never type the coordinates of a foot, midpoint,
centre or tangent point.

1. Free points only get coordinates, chosen so the facts are exact: right angle at A → A=(0,0), B on the x-axis, C on the
   y-axis; isosceles at A → B, C symmetric about the y-axis; lengths in proportion (BC = 6, AH = 4 → B=(-3,0), C=(3,0), A=(0,4)).
2. Name every object the text names, with the text's letters: sides `a=Segment(B,C)`, then `H=Foot(A,a)`, `M=Midpoint(B,C)`.
3. Sides and cevians are `Segment`; `Line` only for what is infinite (a tangent, a perpendicular bisector).
4. Mark angles and right angles natively:
   - General angle at vertex V: `ang=AngleMark(P1,V,P2)` in `construction` sweeps **counter-clockwise** from ray `V→P1` to `V→P2` (for an interior angle < 180°, list `P1` clockwise of `P2` around `V`, e.g. at `B=(6,0)` with `A=(0,0), C=(0,4)` write `AngleMark(C,B,A)`).
   - Right-angle square at vertex V with rays toward P1, P2: `shapes: [{"kind":"anglemark","points":[[Vx,Vy],[P1x,P1y],[P2x,P2y]],"props":{"right":true,"radius":0.45}}]` (or a 3-point `polyline` square if you prefer).
5. Surgical editing of an existing construction: call `read_figure`, then `update_figure` (`mode: "add"`) with `move: {"A": [x,y]}` (derived points update automatically!), `style: {"k": {"stroke": "#dc2626", "dash": "dashed"}}`, `remove: ["H"]`, `hide_labels` / `show_labels`, or extra `construction` lines.
6. Look: every named point labelled once, no label on a line, the figure's proportions match the numbers.

Examples: tam-giac-duong-cao-trung-tuyen.json, tiep-tuyen-tu-diem-ngoai.json, tam-giac-ngoai-noi-tiep.json, hinh-binh-hanh-duong-cheo.json, phan-giac-trung-truc.json
