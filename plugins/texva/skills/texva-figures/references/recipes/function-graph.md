# Recipe: graph of a function (đồ thị hàm số)

Way: `spec.shapes` (`axes` + `func`) and `spec.construction` for the named points.

1. Pick the window the exercise is about: the roots, the vertex or extremum, the intercepts, with about 1 unit of margin.
2. `axes`: 2 points = the window's corners [[xmin,ymin],[xmax,ymax]]; `xlabel` "x", `ylabel` "y".
3. `func`: ONE point [[0,0]] (its origin), `expr` in x ("x*x-2*x-3", "sin(x)", "1/x"), and ALWAYS `from`/`to` inside the
   window. Never an equation line `f(x)=…` in construction: it plots over a huge default range.
4. Named points (roots, vertex, intercepts) as construction points with their exact coordinates: `A=(-1,0)`, `I=(1,-4)`.
5. The equation as a `text` shape in `$…$`, placed in an empty corner, not on the curve.
6. Two curves: two `func` shapes with different `stroke` colours and a label each.

Example: do-thi-parabol.json
