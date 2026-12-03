# Recipe: illustrations, cycles, maps, charts (tranh, chu trình, bản đồ, biểu đồ)

Way: `svg`, built from plain elements so each part stays editable.

1. Background first, then large areas, then details, then arrows, then labels (later elements draw on top).
2. Plain elements: `rect`, `circle`, `ellipse`, `polygon`, `line`, `polyline`; `path` with Q/C curves only for a real curve
   (a wave, a coast, a leaf).
3. Arrows: `line` + `marker-end`; a cycle's arrows all in one direction.
4. A bar or column chart: axes as `line`s, bars as `rect`s from the axis, values as `text`; scale the bars to the numbers.
   A diagram of quantities (a pyramid, a map) is drawn to look right, the numbers are labels.
5. Soft fills (#e3f2fd, #a5d6a7, #ffe082), dark outlines, two or three colours.

Example: vong-tuan-hoan-nuoc.svg
