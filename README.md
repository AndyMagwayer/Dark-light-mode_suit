# Suit theme demo

## Check the global box-model declaration

The universal selector in [style.css](style.css) uses `border-style: border-box`, which is not a valid border style value. It does not activate border-box sizing. When changing paragraph or button widths, inspect computed `box-sizing`; an intended reset would use the separate `box-sizing` property. This is independent of the existing theme logic.
