# Dark-light-mode_suit

## Keep the theme switch usable without decorative animation

[style.css](style.css) gives both `.circle` pseudo-elements infinite `waves` animations and rotates the icon when `.dark-mode` is set. For a reduced-motion version, disable the decorative waves and shorten or remove the icon and body transitions while retaining the alternate wallpaper and icon classes. Test the switch in both directions; suppressing motion should not suppress the actual theme change.
