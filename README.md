# Dark-light-mode_suit

Static suit-themed UI with a JavaScript wallpaper switch. [Entry point](index.html).

## Theme state and reload behavior

The inline handler switches `body.dark-mode` and toggles the sun/moon classes on `.icon`. There is no persisted theme value or system color-scheme lookup in the markup/script. Refreshing recreates the initial body without `dark-mode`, so the page returns to its default wallpaper. When adapting this prototype, decide whether theme choice should be session-only before introducing a storage mechanism. Check separately that the control's accessible name and pressed state describe whichever mode is active.
