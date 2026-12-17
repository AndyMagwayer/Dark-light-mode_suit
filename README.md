# Dark-light-mode_suit

## Check the light switch selector

In [index.html](index.html) the switch has the class `toggle-btn`, but the base rule in [style.css](style.css) is written as the element selector `toggle-btn`. The dark rule uses `.dark-mode .toggle-btn` and can match. If dimensions or the light switch graphic are missing, inspect this selector mismatch separately from theme switching.
