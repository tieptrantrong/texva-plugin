# Recipe: node-edge graphs, automata, trees (đồ thị, cây, automat hữu hạn)

Way: `spec.graph`. Nodes and edges stay live in the Graph editor — the teacher can drag any node and its edges follow and bend smoothly.

1. `nodes`: `[{ id, x?, y?, label?, style?, fill?, stroke?, double? }]`:
   - `style`: `"white"` (circle, default — states & graph vertices), `"box"`, `"rounded box"`, `"diamond"`, `"triangle"`, `"dot"`, `"text"` (invisible label anchor).
   - `double: true`: double circle (accepting state in DFA/NFA).
   - `label` supports `$…$` maths (`"$q_0$"`, `"$v_1$"`).
2. `edges`: `[{ from, to, label?, directed?, bend?, dash?, stroke? }]`:
   - `directed`: `true` (default, arrow) or `false` (undirected plain edge for graph theory).
   - `bend`: degrees (e.g. `25` / `-25`) so parallel edges between two nodes do not overlap!
3. Coordinates: give explicit `x, y` (about 2–3 cm apart) for clean symmetry, OR omit `x, y` and pass `layout`: `"tree" | "layered" | "circular" | "grid" | "force"`.
4. To edit an existing node-edge figure: `read_figure` lists every vertex and edge; add nodes/edges with `update_figure` `mode: "add"` (`spec.graph`), or `replace` to re-layout.

Example: do-thi-automaton.json
