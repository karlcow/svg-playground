# svgwg#1279: is a text chunk "filled and stroked as if it were a single path"?

Issue: https://github.com/w3c/svgwg/issues/1279
Spec: https://w3c.github.io/svgwg/svg2-draft/text.html#TextRenderingOrder

SVG 2 says each text chunk "is filled and stroked as if it were a single path. This means that all glyphs in the chunk should be filled, then all glyphs stroked at once". It shows where glyphs overlap. With a fill that is not opaque, as one path the overlap is painted once; glyph by glyph it is painted twice and comes out darker. With a stroke and an opaque fill, as one path the first glyph's outline stays visible across the second glyph; glyph by glyph the second glyph's fill hides it.

## Page

The page lives in the #820 folder, because it serves both issues: [../820/visual-820-text-overlap.html](../820/visual-820-text-overlap.html). Cells 4 to 8 are the fill cases, the stroked reference and cell 10 the stroke cases. The two reference cells (shapes) show what "one path" and "two fills" look like in every browser.

## Results

All on 2026-12-02, preview builds: Safari Technology Preview 257, Firefox Nightly 163, Chrome Canary 160. Read from the screenshots by counting pixels: a single ring at `fill-opacity="0.5"` is about `#7fbf7f`, an overlap painted twice about `#3f9f3f`; for strokes, the outline edges visible along one row (the references give 4 for one path and 3 for two rects in all three browsers).

Two overlapping `o` glyphs, `fill="green" fill-opacity="0.5"`:

| Markup | Chunks | Spec | STP 257 | Firefox 163 | Chrome 160 |
|---|---|---|---|---|---|
| `<text letter-spacing="-16">oo</text>` | one | painted once | **twice** | once | **twice** |
| `<text>o<tspan dx="-16">o</tspan></text>` | one | painted once | **twice** | **twice** | **twice** |
| `<text x="10 28.2">oo</text>` | two | twice | twice | twice | twice |
| `<text fill="red">o<tspan dx="-16" fill="blue">o</tspan></text>` | one | ? | blue over red | blue over red | blue over red |

Two overlapping `I` glyphs, `fill="#f0e6e0" stroke="#a8320f" stroke-width="4"`, stems overlapped by half:

| Markup | Chunks | Spec | STP 257 | Firefox 163 | Chrome 160 |
|---|---|---|---|---|---|
| `<text letter-spacing="-16.23">II</text>` | one | first outline visible | **hidden** | visible | visible |
| `<text>I<tspan dx="-16.23">I</tspan></text>` | one | first outline visible | **hidden** | **hidden** | **hidden** |

Screenshots: [fill cases](../820/results/screenshot-2026-12-02-stp257-firefox163-chrome160-visual-820-text-overlap.png), [stroke cases](../820/results/screenshot-2026-12-02-stp257-firefox163-chrome160-visual-820-stroke-cells.png).

No browser follows the sentence across a `tspan`. Inside one element, Firefox follows it for fills and strokes, Chrome for the stroke order only, Safari for neither.

Other implementations, read from source (not run): resvg, librsvg, Krita and Inkscape fill the glyphs of one span as one outline, Ladybird the glyphs of one element. None of them builds one outline across two elements.
