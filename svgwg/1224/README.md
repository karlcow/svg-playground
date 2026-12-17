# svgwg#1224: synthesized viewBox for SVG used as an image, each axis on its own

Issue: https://github.com/w3c/svgwg/issues/1224
Spec PR: https://github.com/w3c/svgwg/pull/1248
Spec: https://w3c.github.io/svgwg/svg2-draft/coords.html#SynthesizedViewBox

Resolution (TPAC, 2026-10-30): "do what chrome is doing (3rd tab) except for G, where it should do like C" (https://www.w3.org/2026/10/30-svg-minutes.html#8cac). Rows A to J are the cases from the issue. Rows K to X and the `_attr` rows answer the review of PR #1248: an invalid viewBox, a view in the fragment identifier, CSS against the attributes, `calc()` and sizing keywords.

## Pages

| page | what it asks |
|---|---|
| [probe-1224-viewbox-synthesis-per-axis.html](probe-1224-viewbox-synthesis-per-axis.html) | Each row draws an SVG with no usable viewBox as a 120 by 80 `img`, with a red outline where the blue rect must land if the expected rule holds. The person running it says whether the blue rect fills the outline. The markup of each case is printed beside it. |

Controls: A and B (both lengths, neither set) must match; A_again must match A; Z_wrong has a deliberately wrong outline and must be marked "no"; N_frag (explicit viewBox plus an `svgView()` fragment) must follow the fragment, otherwise the fragment rows say nothing.

## Results

From the files in [results/](results/), 2026-12-10. Safari Technology Preview 257, Firefox Nightly 164, Chrome Canary 161. All runs passed their controls.

| case | Chrome | Firefox | Safari | PR #1248 |
|---|---|---|---|---|
| C to G: one length, percentages, negative height (issue table) | per axis | per axis | no per-axis synthesis | per axis |
| K, L: `viewBox="0 0 -10 10"`, `viewBox="0 0 abc"` (invalid) | synthesized | synthesized | no per-axis synthesis | synthesized |
| M, M_vis: `viewBox="0 0 0 10"` (zero, valid) | not drawn | not drawn | not drawn | not drawn |
| O, P: `#svgView(viewBox(0,0,30,40))`, `#v` on a `view` with a viewBox | view's viewBox | view's viewBox | view's viewBox | view's viewBox |
| Q: `#svgView(preserveAspectRatio(xMinYMin))`, no viewBox in the view | synthesized, view's xMinYMin | synthesized, stretched | (no per-axis synthesis) | synthesized, view's xMinYMin |
| R, S: `width` from a style sheet, or `style="width: 30px"` over `width="60"` | CSS not used | CSS not used | CSS not used | attributes only |
| T_attr: `width="calc(25% + 30px)"` | 60, per axis | does not use 60 | no per-axis synthesis | 60 |
| X_attr: `height="calc(0% + 0px)"` | zero, no synthesis | not zero | no synthesis | zero, no synthesis |
| U_attr: `width="min-content"` | as `auto` | as `auto` | as `auto` | as `auto` |

So Chrome and Firefox agree everywhere except a view that only sets `preserveAspectRatio` (Q) and `calc()` in the attribute (T_attr, X_attr), where Firefox does not parse `calc()`. The resolution follows Chrome. CSS `width` and `height` on the root change neither the synthesized viewBox nor the natural size in any browser (row S: natural width 60, the attribute). For the natural size, that is svgwg#794. Safari does not yet synthesize each axis on its own.

Rows T, U, V, W, X put `calc()` and the keywords in a `style` attribute; since CSS is not used, they say nothing about those values, and the `_attr` rows replace them.
