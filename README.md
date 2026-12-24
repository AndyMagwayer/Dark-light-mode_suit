# Dark-light-mode_suit

Browser prototype. See [index.html](index.html) for the entry page.

## Diagnose missing sun and moon glyphs

[`index.html`](index.html) uses the classes `fas fa-sun` and `fa-moon`, but does not load an icon-font stylesheet or SVG artwork for the icon. [`style.css`](style.css) only supplies color, size and transform rules for those classes. In a local preview, a theme change may therefore update the wallpaper correctly while the icon remains empty. Check the icon dependency separately from the click handler; a plain text symbol or an accessible inline SVG is another option when reusing the control.
