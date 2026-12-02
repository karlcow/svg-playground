# svgwg#820: does fill-rule apply to text content elements?

Issue: https://github.com/w3c/svgwg/issues/820
Spec: https://w3c.github.io/svgwg/svg2-draft/painting.html#FillRuleProperty and https://w3c.github.io/svgwg/svg2-draft/text.html#TextRenderingOrder
CSS Fill and Stroke 3: https://drafts.csswg.org/fill-stroke-3/#fill-rule

SVG 2 contradicts itself. The `fill-rule` property table says "Applies to: shapes and text content elements"; the text chapter says "Since the 'fill-rule' property does not apply to SVG text elements...". CSS Fill and Stroke 3 says "Applies to: SVG shapes". The only place the difference shows is where two glyphs overlap: under `evenodd`, a region covered by both outlines is a hole. These pages measure whether each browser cuts that hole.

Related: svgwg#1279 (a text chunk is "filled and stroked as if it were a single path"; the overlap page here serves both issues).

## Pages

| page | what it asks |
|---|---|
| [probe-fill-fill-rule.html](probe-fill-fill-rule.html) | **Rows T1 to T8** are the #820 measurement: two overlapping bold `o` glyphs, each `evenodd` image compared pixel for pixel with its `nonzero` twin, drawn as an image into a canvas. T1 to T4 put the second glyph in a `<tspan dx="-14">`, T5 to T8 keep both in one element (`letter-spacing="-14"`); each set with a plain fill, `fill-opacity="0.99"`, a gradient and a stroke. The other rows (fill-rule on shapes, `fill-opacity`, paint fallback, `context-fill`, animation, parsing, `isPointInFill`) are a wider survey of `fill` for WPT coverage. |
| [visual-820-text-overlap.html](visual-820-text-overlap.html) | The same question as a picture, two columns for side-by-side screenshots. Left `nonzero`, right `evenodd`. Two shape references show the two looks everyone agrees on (one outline: overlap the same shade or a hole; two fills: overlap darker), then text in one element, across a `tspan`, in two chunks, and with two colours, at `fill-opacity="0.5"`; and stroked `II` for the paint order (svgwg#1279). |
| [examples-fill-rule-on-text.html](examples-fill-rule-on-text.html) | For authors: what they can do today to get the hole on text. Outline the text as a path, or keep the text and cut the overlap with a mask and `mix-blend-mode: difference`. |

Controls in the probe: a green rect must sample green, an empty SVG must sample white, a star must differ between `nonzero` and `evenodd`, a rect must not, the same case twice must be identical, and the two glyphs must overlap (in two elements and in one). Runs whose `controls_passed` is `false` are not counted.

## Results

From [results/](results/), all on 2026-12-02, probe version 3. Preview builds: Safari Technology Preview 257, Firefox Nightly 163, Chrome Canary 160. "hole" means the `evenodd` image differs from the `nonzero` one and has fewer painted pixels (134 to 136 pixels differ, 59 to 76 fewer painted).

| Two overlapping `o` glyphs, `fill-rule="evenodd"` | STP 257 | Firefox 163 | Chrome 160 |
|---|---|---|---|
| one element, `fill="green"` | no effect | no effect | no effect |
| one element, `fill-opacity="0.99"` | no effect | **hole** | no effect |
| one element, gradient fill | no effect | **hole** | no effect |
| one element, `stroke="black"` | no effect | **hole** | no effect |
| second glyph in a `<tspan dx>`, any of the above | no effect | no effect | no effect |

Firefox draws text as a path only in some cases (`SVGTextFrame::ShouldRenderAsPath`: a fill that is not solid or not opaque, a translucent shadow, a stroke), and only that path gets the fill rule. Safari and Chrome never apply `fill-rule` to text.

Screenshots, left to right STP 257, Firefox 163, Chrome 160:

- [visual-820-text-overlap](results/screenshot-2026-12-02-stp257-firefox163-chrome160-visual-820-text-overlap.png): cells 3 and 4 are the `fill-rule` cases (Firefox cuts the hole in cell 4, at `fill-opacity="0.5"`).
- [visual-820-stroke-cells](results/screenshot-2026-12-02-stp257-firefox163-chrome160-visual-820-stroke-cells.png): the stroke cells, for svgwg#1279.
- [examples-fill-rule-on-text](results/screenshot-2026-12-02-stp257-firefox163-chrome160-examples-fill-rule-on-text.png): the two workarounds render the same in all three.

Other implementations, read from source (not run): resvg forces `nonzero` on text and quotes the text chapter in its code; librsvg and Krita fill text with nonzero; Servo renders SVG through resvg; Inkscape and Ladybird apply the element's `fill-rule` to the glyphs of one span or element.
