# svgwg#1276: moveBefore() on the SVG `style` element

Issue: https://github.com/w3c/svgwg/issues/1276
Spec: https://w3c.github.io/svgwg/svg2-draft/styling.html#StyleElement and https://w3c.github.io/svgwg/svg2-draft/struct.html#UseStyleInheritance
Related: https://github.com/whatwg/html/pull/13350 (moving steps for HTML `style` and `link`), https://github.com/w3c/csswg-drafts/pull/14894 ("move a CSS style sheet"), https://github.com/web-platform-tests/wpt/pull/65906 (tests, HTML only)

SVG 2 says an SVG `style` element is processed "the same as" the HTML `style` element. whatwg/html#13350 gives HTML `style` moving steps, so that `moveBefore()` keeps the same style sheet and moves it to the tree the element joins. Those steps only run for elements in the HTML namespace, and the `<style>` written inside an inline `<svg>` is in the SVG namespace. So SVG needs a sentence of its own.

**Status.** Open. Proposed text: "The moving steps for a ‘style’ element are the same as for the HTML ‘style’ element: its style sheet moves with it." To land after whatwg/html#13350.

## Pages

| page | what it asks |
|---|---|
| [probe-1276-style-moving-steps.html](probe-1276-style-moving-steps.html) | Moves `style` elements with `moveBefore()`, each case once with an HTML `style` and once with an SVG `style`: document to shadow root and back, shadow root to shadow root, a disabled sheet, a rule added with `insertRule()`, two `style` elements swapped in one tree (cascade order), `use` copies of what the sheet styles, and a standalone SVG file in an iframe. Reads `style.sheet`, the `styleSheets` lists and computed `fill`. Every case shows only green when correct. |

Controls: the parser puts `<style>` inside `<svg>` in the SVG namespace; moving with `appendChild()` builds a new sheet (new object, `disabled` reset, `insertRule()` rule gone); a `style` that is not moved keeps its sheet. Rows U3 and U4 move a `use` element or the element it points to, not a `style`: they are outside #1276. The probe needs `moveBefore()` (in Safari: Develop > Feature Flags > "DOM moveBefore()" if the build does not ship it).

## Results

From the files in [results/](results/), 2026-12-15. All runs passed their controls, and the eye agreed with the computed colours on every row.

| after `moveBefore()` of a `style` element | Safari Technology Preview 258 | Firefox 164 | Chrome 161 |
|---|---|---|---|
| styles the tree it moved into, stops styling the old one | no | yes | yes |
| cascade order follows its new position | no | yes | yes |
| `use` copies of what it styled follow | no | yes | yes |
| same `CSSStyleSheet` object afterwards | yes | no, new sheet | no, new sheet |
| `disabled` and `insertRule()` changes kept | yes | no | no |
| standalone SVG file, cascade order | no | yes | not run |

**Every cell is the same whether the moved element is an HTML `style` or an SVG `style`.** The browsers disagree on how to move a `style` element, but none of them treats the SVG one differently from the HTML one.

So Safari keeps the sheet but leaves it in the tree the element left (what the specs say today, without moving steps; WebKit bug https://bugs.webkit.org/show_bug.cgi?id=333099). Firefox and Chrome put a sheet in the right place by building a new one, as `appendChild()` does. whatwg/html#13350 asks for the same sheet in the new place, which no browser does yet.

Reading the files:

- In Firefox and Chrome, checks such as `in_shadow_styleSheets` read false because they look for the old sheet object, which those browsers threw away. The colours show where the new sheet applies; U1, which checks `style.sheet`, reads true.
- U4 and U4b were marked "use copy green" in all three. The copy there is a copy of a red rect, so green means the square behind it shows: the copy is gone, which is correct.
- Chrome's standalone row (S1) did not run, because the page was opened from file:// and Chrome blocks the iframe there.
