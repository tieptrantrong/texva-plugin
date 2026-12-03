# Recipe: solids (hình chóp, lăng trụ, hộp, tứ diện, chóp cụt)

Way: `spec.solid`, a real 3D solid built by the editor: hidden edges are dashed for you, every vertex can be dragged, and the
points you add stay constructed (M stays the midpoint of SC). Never project 3D coordinates by hand (a model put C on the
edge SB that way), and never the flat `pyramid4` shape for a solid the task states facts about: it is always regular.

1. Pick the kind from the task:
   - `pyramid4-sa`: S.ABCD, đáy ABCD, **SA ⊥ (ABCD)** (S above A). The most common exam pyramid.
   - `pyramid4`: S.ABCD regular (chóp tứ giác đều, S above the centre); `pyramid4-height`: the same with O and SO drawn.
   - `pyramid3`: S.ABC; `tetra`: tứ diện ABCD (A on top).
   - `prism3` ABC.A'B'C', `prism4` ABCD.A'B'C'D', `oblique-prism`, `box` / `cube` ABCD.A'B'C'D', `frustum3` / `frustum4`,
     `octahedron`, `oxyz` (axes Oxyz).
2. Vertex names come in the solid's own order (base vertices first, apex last; `pyramid4` / `pyramid4-sa` default to `["A","B","C","D","S"]`, so omit `labels` when you want `S.ABCD`). To rename, pass `labels` in that exact order (`"labels": ["M","N","P","Q","S"]` for `S.MNPQ`; `read_figure` and the `draw_figure` response always list the current vertex order).
3. Points the task adds, by construction (never guessed) or exact Oxyz coordinates:
   - Constructed: `{"name":"M","op":"mid","of":["S","C"]}`; `ratio` with `t` (SM = 2/3 SC: `{"name":"N","op":"ratio","of":["S","C"],"t":0.667}`); `centroid` of 3 vertices (trọng tâm); `foot` [P, A, B] = foot of perpendicular from P onto line AB; `intersect` [A, C, B, D] = AC ∩ BD (O, tâm đáy).
   - Exact Oxyz coordinates: `{"name":"M","coord":[2,1,3]}` (great with `kind: "oxyz"`).
4. Segments, shaded faces, and cross-sections (thiết diện):
   - `segments`: `[["A","C"], ["B","D"], ["A","M"]]` (hidden lines are auto-dashed!).
   - `faces`: `[{"vertices":["A","M","N"], "fill":"#f59e0b", "opacity":0.35}]` — shades an explicit face/triangle.
   - `sections`: `[{"plane":["A","M","N"], "fill":"#f59e0b", "opacity":0.35}]` — auto-computes the exact cross-section polygon (thiết diện) slicing the solid along plane (AMN), draws its edges, and shades it!
5. Incremental editing: call `read_figure` (returns vertices, coordinates, edges, faces), then `update_figure` with `mode: "add"` and `spec: { solid: { points?, segments?, faces?, sections?, remove?, remove_segments?, view? } }` (OMIT `kind` to keep the existing solid and edit it in place!).
6. If a vertex hides behind another (`[measured]` warns you), turn the solid: `"view": {"turn": 30}` (degrees about its vertical axis; triangular bases are already turned a little), or `angle` / `depth` of the oblique view.
7. Look: the right vertex above the base, hidden edges dashed, every named point labelled and placed where the text says.

Examples: lang-tru-dung.json (ABC.A'B'C'), hinh-chop-sa-vuong-day.json (S.ABCD, SA ⊥ đáy, O = AC ∩ BD, M trung điểm SC), hinh-chop-tu-giac.json (flat shape, only for a picture of a regular pyramid)
