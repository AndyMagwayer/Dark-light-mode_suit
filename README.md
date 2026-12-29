# Dark-light-mode_suit

Source: [entry page](index.html).


## Avoid duplicate font-weight assumptions

In [style.css](style.css), the paragraph declares `font-weight: 600` followed by `font-weight: bolder`. The latter wins and is relative to the inherited weight; it is not a request for the exact 600 face. Check the computed weight before comparing the paragraph between fonts. The universal font name is also spelled `Monserrat`, without a font import or fallback list, so verify the rendered font rather than assuming the intended family is available.
