# Dark-light-mode_suit

Source: [entry page](index.html).

## Give the theme button an accessible state

[index.html](index.html) has a native `.toggle-btn`, but its only child is the decorative `.circle` with a Font Awesome icon. The handler toggles the body class and icon classes, not a button label or `aria-pressed`. For a reusable theme picker, use a stable accessible name such as “Dark mode” and synchronize the pressed state with the body class. Inspect both the name and state after two activations in a future accessibility test.
