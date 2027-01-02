# UI module dependencies

This inventory records direct references between modules in `crates/ui/src`. It is based on
`crate::` references in production code and module tests; external crates and the public re-export
surface in `lib.rs` are not shown here.

```text
arrow_ring -> motion, theme
artwork -> ground, metrics, palette, skeleton, smooth, theme
badge -> smooth, theme
button -> clipped_text, glass, metrics, motion, panel, smooth, theme, tooltip
card -> artwork, button, clipped_text, glass, label, metrics, motion, plate, skeleton, smooth, table, theme, time, tooltip
checkbox -> metrics, motion, smooth, theme
clipped_text -> runout, soft, tooltip
controls -> motion, smooth, theme
deck -> artwork, hold, table
drag -> artwork, clipped_text, metrics, smooth, theme
dropdown -> glass, input, linger, metrics, motion, smooth, theme
filters -> theme, time
flight -> motion
form -> clipped_text, metrics, theme
glass -> motion, smooth, theme, wallpaper
ground -> artwork, motion
hint -> metrics, theme, tooltip
info_card -> label, smooth, theme
inline_links -> clipped_text, pin, runout, soft, tooltip
input -> motion, theme
input::element -> button, glass, input, menu, motion, popup, smooth, theme
kbd -> metrics, smooth, theme
label -> clipped_text, metrics, theme
lattice -> shader
linger -> motion
long_press -> menu, popover
menu -> clipped_text, form, glass, input, linger, metrics, motion, scrollbar, scroller, separator, shield, smooth, table, theme, tooltip
modal -> button, form, input, linger, menu, metrics, motion, scrollbar, scroller, shield, smooth, theme
notice -> metrics, smooth, theme
option_card -> button, clipped_text, menu, metrics, motion, popover, smooth, theme, tooltip
otp -> input, smooth, theme
page_dots -> metrics, motion, theme
palette -> artwork
panel -> metrics, scrollbar
picker -> button, menu, popover, scrollbar, theme
pin -> drag
plate -> artwork, ground, metrics, motion, smooth, theme
popover -> button, long_press, menu
popup -> menu
radio -> motion, theme
rail -> glide, motion, theme
response_graph -> smooth
response_sketch -> response_graph, theme
runout -> motion, soft, tooltip
scrollbar -> glide, metrics, motion, theme, tooltip
scroller -> button, glass, glide, hold, scrollbar, theme, veil
scrubber -> metrics, motion, theme
separator -> theme
shade -> glass, metrics, smooth, theme, veil
skeleton -> motion, smooth, theme
slots -> motion
sparkle -> theme
spinner -> motion, theme
split_button -> button, menu, motion, panel, popover, smooth, theme
switch -> metrics, motion, theme
table::layout -> metrics
table -> artwork, clipped_text, drag, filters, input, layout, menu, metrics, motion, pin, popup, scrollbar, scroller, shade, skeleton, smooth, theme, tooltip
tabs -> button, glass, glide, motion, smooth, theme
theme -> metrics, motion, palette
toast -> arrow_ring, button, clipped_text, metrics, modal, motion, smooth, spinner, theme
tooltip -> metrics, smooth, theme
traffic_light_controls -> controls
unfold -> motion, veil
vacancy -> label, metrics, theme
wallpaper -> artwork
```

The shared foundations are `theme`, `metrics`, `motion`, `artwork`, and `smooth`; controls,
navigation, and table modules build on them. `artwork` and `palette` intentionally depend on each
other, and `glass` uses `wallpaper` for its shared blur treatment. The Oliva UI crate also depends
on GPUI, `i18n`, `icons`, image-processing crates, and serialization crates as listed in
`crates/ui/Cargo.toml`.

Oliva-specific adaptation keeps the upstream `palette` and `deck` implementations, retains
`artwork`, and changes pin kinds and grouped dragging to Oliva's papers, authors, projects, and
notes. The UI surface is player-agnostic: `Card` exposes generic actions rather than playback
controls, table state uses active rows, and artwork and duration APIs use generic names. The card
badge and scrollbar marker no longer expose media-specific labels. The app currently has no direct
pin/deck/palette call sites; the public components remain available for screen integration.
