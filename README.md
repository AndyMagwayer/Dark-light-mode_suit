# Dark-light-mode_suit

Source: [entry page](index.html).

## Inspect base selector before styling the theme button

The default rule in [style.css](style.css) is `toggle-btn` (an element selector), but [index.html](index.html) uses `<button class="toggle-btn">`. Consequently its intended 140×60px sizing, rounded border and light image are not applied by that rule. The dark override uses `.dark-mode .toggle-btn` and can match. Compare computed styles in both states; the base selector should target the same class before debugging the background artwork.
