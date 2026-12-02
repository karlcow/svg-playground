# svgwg#1227: getPathData() must define how to normalize path data

Issue: https://github.com/w3c/svgwg/issues/1227
Spec: https://w3c.github.io/svgwg/specs/paths/#InterfaceSVGPathData

The SVG Paths module says `getPathData({normalize: true})` converts to `M`, `L`, `C` and `Z` "with the values adjusted accordingly", without an algorithm. The open question is how an elliptical arc becomes cubic curves: how many, and what happens with degenerate arcs.

**Status.** Not resolved. A spec PR is a TPAC action (2026-10-30).

## Page

| page | what it asks |
|---|---|
| [probe-1227-normalize-arcs.html](probe-1227-normalize-arcs.html) | Calls `getPathData({normalize: true})` on 13 `d` strings and records the segment types and values (rounded to 4 decimals). |
| [probe-1227-normalize-all.html](probe-1227-normalize-all.html) | Every command, not only arcs, with each source segment shown beside the segments it became. Add [`?polyfill=1`](probe-1227-normalize-all.html?polyfill=1) to load the [path-data-polyfill](https://github.com/jarek-foksa/path-data-polyfill) (copy in [polyfill/](polyfill/), MIT), used only where the browser has no native method. |

Controls: the method exists; `M 0 0 L 10 0` comes back unchanged; a quarter turn and three quarter turns give different numbers of curves.

## Results

From the files in [results/](results/), 2026-11-24. Chrome Canary 160 with `chrome://flags/#enable-experimental-web-platform-features` and Firefox Nightly 163 passed the controls. Safari Technology Preview 257 has no `getPathData()`.

| `d` | Chrome Canary 160 | Firefox Nightly 163 |
|---|---|---|
| `M 0 0 A 10 10 0 0 1 10 10` (quarter turn) | `M C` | `M C` |
| `M 0 0 A 10 10 0 1 0 20 0` (half turn) | `M C C` | `M C C` |
| `M 0 0 A 10 10 0 1 1 10 10` (three quarters) | `M C C C` | `M C C C` |
| `M 0 0 A 10 10 0 1 1 0.5 0` (almost a full turn) | `M C C C C` | `M C C C C` |
| `M 0 0 A 20 10 30 1 1 30 10` (x-axis rotation 30) | `M C C C` | `M C C C` |
| `M 0 0 A 1 1 0 0 1 10 0` (radii too small, scaled to 5) | `M C C` | `M C C` |
| `M 10 10 a 10 10 0 0 1 10 10` (relative) | `M C` | `M C` |
| `M 0 0 A 0 10 0 0 1 10 10` (one radius 0) | `M 0 0 L 10 10` | `M 0 0 C 5 5 5 5 10 10` |
| `M 0 0 A 0 0 0 0 1 10 10` (both radii 0) | `M 0 0 L 10 10` | `M 0 0 C 10 10 10 10 10 10` |
| `M 5 5 A 10 10 0 0 1 5 5 L 20 20` (end point is the start point) | `M 5 5 L 5 5 L 20 20` | `M 5 5 L 20 20` |

Where the types agree, the values agree too: the largest difference is 0.0001, the rounding of the probe. So both make one cubic per started quarter turn of the swept angle, with the same control points, and the x-axis rotation does not change the count. They differ only on the degenerate arcs: Chrome turns them into `L` and keeps the arc as a segment; Firefox draws a zero radius as a straight `C` and drops an arc that ends where it starts.

## Results, 2026-12-02: every command, and the polyfill

From the `*-normalize-all*` files in [results/](results/). Chrome Canary 160 (experimental web platform features on) and Firefox Nightly 163 answer natively; Safari Technology Preview 257 has no `getPathData()`, so with `?polyfill=1` the polyfill answers. All three pass the controls.

**Everything except arcs: the same output in Chrome, Firefox and the polyfill.**

| before | after |
|---|---|
| `m 10 10`, `l 10 0` | `M 10 10`, `L 20 10` |
| `M 0 0 10 0` (implicit lineto) | `M 0 0`, `L 10 0` |
| `H 10`, `V 10` (after `M 0 0`) | `L 10 0`, `L 10 10` |
| `Q 10 0 10 10` (after `M 0 0`) | `C 6.6667 0 10 3.3333 10 10` |
| `S 20 -10 20 0` after `C 0 10 10 10 10 0` | `C 10 -10 20 -10 20 0` (first control point reflected) |
| `S 20 20 20 10` after `Q 10 0 10 10` | `C 10 10 20 20 20 10` (no reflection after a different command) |
| `T 0 20` after `Q 10 0 10 10` | `C 10 16.6667 6.6667 20 0 20` (control point reflected to 10 20) |
| `T 20 0` after `C 0 10 10 10 10 0` | `C 10 0 13.3333 0 20 0` (no reflection) |
| `Z`, then `m 5 5` (subpath started at 10 10) | `Z`, `M 15 15` |

**Arcs: Chrome and Firefox agree, the polyfill does not.** Chrome and Firefox cut an arc into one cubic per started 90 degrees (values equal to 0.0001). The polyfill cuts it into pieces of up to 120 degrees.

| `A` segment | Chrome, Firefox | polyfill |
|---|---|---|
| `M 0 0 A 10 10 0 1 0 20 0` (half circle) | `C 0 5.5228 4.4772 10 10 10`, `C 15.5228 10 20 5.5228 20 0` | `C 0 7.698 8.3333 12.5093 15 8.6603`, `C 18.094 6.8739 20 3.5727 20 0` |
| `M 10 0 A 10 10 0 0 1 -1.7365 9.8481` (100 degrees) | 2 curves | 1 curve |
| `M 10 0 A 10 10 0 1 1 -9.3969 -3.4202` (200 degrees) | 3 curves | 2 curves |
| `M 0 0 A 10 10 0 1 1 0.5 0` (almost a full circle) | 4 curves | 3 curves |

**Degenerate arcs: no agreement.**

| `A` segment | Chrome | Firefox | polyfill |
|---|---|---|---|
| `A 0 10 0 0 1 10 10` after `M 0 0` (one radius 0) | `L 10 10` | `C 5 5 5 5 10 10` | `C 0 0 10 10 10 10` |
| `A 10 10 0 0 1 5 5` after `M 5 5` (ends where it starts) | `L 5 5` | dropped | dropped |

