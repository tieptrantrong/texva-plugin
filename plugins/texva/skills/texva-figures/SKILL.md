---
name: texva-figures
description: "Draw and edit ANY figure in a Texva document with the Graph editor, through the Texva connector: 2D geometry, function graphs, variation tables, 3D solids and cross-sections, node-edge graphs, number lines, circuits, lab setups, flowcharts, charts."
---

# Figures in Texva (the Graph editor)

Every figure is drawn by the Graph editor's own builders and stored as an editable figure: the teacher can drag points,
restyle lines and click table cells afterwards. Never write TikZ, never insert a picture of a drawing.

The Graph editor has three live layers, **dynamic 2D constructions** (`construction`), **structured shapes** (`shapes`,
~170 subject and maths kinds including `vartable`, `func`, `axes`, `anglemark`) and **nodes/edges** (`solid` for 3D
solids and cross-sections, `graph` for automata, trees and graphs), plus **SVG import** (`svg`) as a fallback.

## Choosing the channel

| The figure is… | Draw it with | Why |
|---|---|---|
| Plane geometry with facts (AB = 5, vuông góc, trung điểm, tiếp tuyến, góc) | `spec.construction` | The editor computes derived points; constraints stay live when dragged |
| 3D solid (hình chóp S.ABCD, SA ⊥ đáy, lăng trụ, hình hộp, Oxyz, thiết diện) | `spec.solid` with `points`, `segments`, `faces`, `sections` | Hidden edges dashed by themselves, exact cross-sections |
| Function graph, implicit curve, region, number line, interval, Venn, round solid | `spec.shapes` (`axes`, `func`, `implicit`, `region`, `numberline`, `interval`, `venn2`, `cylinder3d`…) | Exact plots from expressions |
| Variation table / sign table (bảng biến thiên, bảng xét dấu) | `spec.shapes` (`kind: "vartable"`, `props.vt`) | Every cell stays editable |
| Node-edge graph, tree, state machine | `spec.graph` (`nodes`, `edges`, `layout?`) | Draggable nodes, curved and labelled edges |
| Lab apparatus, circuits, lenses, springs, molecules | `spec.shapes` (`beaker`, `burner`, `battery`, `bulb`, `lensconv`, `spring`, `benzene`…) | Native subject symbols |
| Statistics chart from data (bar, line, pie, histogram, boxplot) | `figure_chart` | The chart is data, re-rendered by Texva |
| Infographic layout in a document (steps, timeline, SWOT, comparison, venn) | `figure_smart_layout` | A native designed block |
| Lens, mirror, prism, incline, projectile, RLC circuit, molecule with solved numbers | `figure_science_scene` | Exact values and the worked steps come back |
| Custom scene, map, flowchart, cycle, free illustration | `svg` | Rebuilt into editable shapes |

**`svg` only for the last row.** Mix `construction` and `shapes` in one `spec` (a parabola `func` + `axes` + named points
+ a right-angle `anglemark`).

## Tools

| Tool | Use |
|---|---|
| `figure_commands {topic}` | The recipe and verified examples for one kind: `geometry`, `function-graph`, `variation-table`, `solid`, `graph-diagram`, `number-line`, `circuit`, `lab`, `flowchart`, `illustration`. Call once per kind before drawing. Without `topic`: the whole vocabulary (every command, shape kind, style prop). The same files are in `references/`. |
| `draw_figure {document_id, spec \| svg, after_block_id? \| position?, width?, caption?}` | Build and insert a figure. Returns refused lines (`problems`) and `[measured]` layout faults (overlapping labels, colliding vertices, a wire through a symbol). |
| `read_figure {document_id, block_id}` | A figure's live state as command lines: named points and objects with styles, every shape as `[#idx kind] points label props`, 3D vertices, edges, faces and sections, plus measured faults. **Call it before changing a figure.** |
| `update_figure {document_id, block_id, spec \| svg, mode?: "add" \| "replace", width?, caption?}` | `mode: "add"` (default) edits in place and keeps everything not named; `replace` redraws (`svg` needs `mode: "replace"`). It applies to the figure as it is NOW: someone may have changed it since your `read_figure`, so read it right before you change it. |

The older one-purpose tools (`figure_geometry`, `figure_solid`, `figure_function_plot`, `figure_variation_table`,
`figure_chart`, `figure_diagram`, `figure_smart_layout`, `figure_science_scene`, `figure_from_svg`) still work and build
the same figures. Three of them have no `draw_figure` equivalent: `figure_chart`, `figure_smart_layout` and
`figure_science_scene` (see the table above).

## Editing a figure (prefer `mode: "add"`)

1. `read_figure` first: exact names, coordinates, shape indices `[#idx]`, edges and faces.
2. 2D geometry and shapes, `update_figure {mode: "add", spec: {...}}`:
   - move free points: `move: {"A": [1, 2]}` (midpoints, feet and circles follow);
   - restyle named objects: `style: {"k": {"stroke": "#dc2626", "dash": "dashed", "line width": "1.5pt"}}`;
   - `hide_labels: ["O"]`, `show_labels: ["k", "d"]`;
   - remove: `remove: ["M"]` (dependents go too) or `remove_shapes: [2]` (the `[#2 …]` of your latest `read_figure`);
   - add `construction` lines or `shapes` that use existing names.
3. 3D solids, `update_figure {mode: "add", spec: {solid: {...}}}` **without `kind`** (a `kind` draws a new solid and is
   refused in add mode): add `points`, `segments`, `faces`, `sections`; remove with `remove` / `remove_segments`; turn
   the view with `view: {turn, angle, depth}` (`turn` is relative: each call turns it further).
4. `mode: "replace"` only to change the whole layout or channel, or for an SVG-only figure.

## Text and formulas inside a figure

Labels mix prose and `$…$` maths: `"Dung dịch $KMnO_4$"`, `"$v = \frac{s}{t}$"`. Inside `vartable` `props.vt` cells,
raw LaTeX **without** `$…$` (`"-\\infty"`, `"\\frac{1}{2}"`). A label is text and maths only: balanced braces, no TeX
commands that read or write files (they are refused). **Captions are plain text** (Unicode `KMnO₄`, `R₁`, never
`$…$`) and never start with "Hình N".

## The loop

1. Plan: the objects, their names, the facts, the labels, the language. `figure_commands {topic}`.
2. Lay out in numbers: `spec` is in cm with y UP (a figure ~6-14 units wide); `svg` uses its `viewBox` with y DOWN
   (`width` in cm scales it). Never estimate a foot, a midpoint or a tangent point by hand: construct it.
3. Write the exercise first, then `draw_figure` with `after_block_id` = the exercise's last block, a caption, `width`
   6-9 cm (up to 16 cm when it stands alone).
4. Fix every `problems` line and every `[measured]` fault with `update_figure`, then `read_figure` to confirm.
5. You do not see the drawing. Say what you built and checked (the facts, the measured faults that are gone), and ask the
   person to look at it in the editor. Never claim you compared it with an original picture.

## Writing SVG (last resort)

- One `<svg viewBox="0 0 W H">` with plain `rect` (`rx`), `circle`, `ellipse`, `line`, `polyline`, `polygon`, `text`
  (`path` only for real curves). Gradients, `<g>`, transforms and `marker-end` arrowheads carry over.
- Text size for the printed width: `font-size ≈ 0.35 × viewBoxWidth / widthCm` (viewBox 360 at 10 cm → 13). One `<text>`
  per line; `text-anchor="middle"` and keep labels clear of lines.
- Dropped (listed in warnings): filters other than a shadow, `mask`, `textPath`, `foreignObject`, images, animation.

## Traps (measured on the real editor)

1. **No nested calls in `construction`**: arguments are names or numbers (`a=Segment(B,C)` then `H=Foot(A,a)`, never
   `Foot(A,Segment(B,C))`).
2. **Declare before use; valid names**: letters/digits + optional `_suffix` (`A_1`), **no apostrophe** in `construction`
   (`A'` is fine in `solid.labels`).
3. **`Line` and `Tangent` are infinite**: `Segment` for sides and cevians. Second tangent from P to circle `c` centred O:
   `l=Line(O,P)`, `t=Tangent(P,c)`, `T=Intersect(c,t)`, `S=ReflectLine(T,l)`, then `Segment(P,T)`, `Segment(P,S)`.
4. **Angle marks**: `AngleMark(P1,V,P2)` sweeps counter-clockwise from ray V→P1 to V→P2 (at `B=(6,0)` with `A=(0,0)`,
   `C=(0,4)` write `AngleMark(C,B,A)`). A right-angle square is a `shapes` `anglemark` with `props: {right: true}`.
5. **Functions need a domain**: `shapes` `func` (`expr`, `from`, `to`) + `axes`, never `f(x)=…` in `construction`.
6. **3D solids** are always `spec.solid`, never hand-projected 2D points; `sections: [{plane: ["A","M","N"]}]` for a
   thiết diện; change `view.turn` when vertices overlap.
7. **Symbols**: a natural upright box then `rotate`; do not redraw a symbol's own parts.
8. **Circuits**: one `line` per stretch from symbol edge to symbol edge, never one rectangle through the symbols.
9. **Flowcharts (`svg`)**: every decision has two labelled exits; arrowheads with `marker-end`.
10. **Colours**: names (`red`) or hex (`#1565c0`); anything else is dropped. Edge `dash`: `dashed`, `dotted`, `dashdot`.
11. **Label collisions**: move a free point a little, or hide helper labels.
