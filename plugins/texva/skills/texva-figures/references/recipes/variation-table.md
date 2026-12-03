# Recipe: variation tables and sign tables (bảng biến thiên, bảng xét dấu)

Way: `spec.shapes` with `kind: "vartable"`. The teacher can click any cell directly on the canvas to edit $x$, $f'(x)$, $f(x)$, add/remove points, or switch between variation table and sign table.

1. Place ONE `vartable` shape at `points: [[0, 0]]` with `props.vt` as a structured object:
   - `variant`: `"bbt"` (default, 3 rows: $x$, $f'(x)$, $f(x)$ with arrows) or `"sign"` (2 rows: $x$ and sign row only — bảng xét dấu).
   - `functionName`: `"y"` or `"f"` (controls row labels $y'$, $y$ or $f'(x)$, $f(x)$); override with `derivLabel` / `valueLabel` if needed (e.g. `derivLabel: "y'"`, `valueLabel: "y"`).
   - `columns`: interleaved **x-columns** and **gap sign-columns** (`{"x": "", "sign": "+" | "-"}`).
2. Each x-column has:
   - `x`: LaTeX math WITHOUT `$…$` (the editor wraps it automatically): `"-\\infty"`, `"-1"`, `"\\frac{1}{2}"`, `"+\\infty"`.
   - `sign`: `""` (endpoints $\pm\infty$), `"0"` (extremum / root — draws `0` in $f'$ row and dot in $f$ row), or `"||"` (vertical asymptote / undefined point — draws double vertical bar).
   - `fValue` and `fPosition`: `"top"` (local max / $+\infty$), `"middle"`, or `"bottom"` (local min / $-\infty$). Arrows connect adjacent `fPosition` levels automatically.
   - For an asymptote `"||"`, give left/right limits instead of `fValue`: `fLeft`, `fLeftPos`, `fRight`, `fRightPos` (e.g. `fLeft: "-\\infty"`, `fLeftPos: "bottom"`, `fRight: "+\\infty"`, `fRightPos: "top"`).
3. Check the preview image: signs alternate cleanly with arrow directions (`+` goes bottom→top, `-` goes top→bottom), and limits at $\pm\infty$ match the function.

Example: bang-bien-thien.json
