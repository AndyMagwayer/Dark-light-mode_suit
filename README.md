# Dark-light-mode_suit

Source: [entry page](index.html).

## Review wallpaper coverage when changing viewport size

The two body styles in [style.css](style.css) set background-image but no background-size or background-repeat; they retain the default intrinsic sizing and tiling behavior. Test both wallpapers on a wide desktop and compare tall mobile view. If a continuous wallpaper is intended, set the sizing, repeat and focal position explicitly in a future change.
