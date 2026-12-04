# Release v0.2.3

Summary
- Fix the sender header rendering at the bottom of the window, below the composer, on
  Beeper 4.3.386.
- Keep the contact avatar and name inside the header bar when the window is too narrow for
  the MSN side rail. Thanks to @strdr4605 for the fix.

Changelog
- fix(compat): stop the sender header from landing below the composer (01d930b)
- fix(header): keep avatar and name inside the header below the side-rail breakpoint
  (150c292, #3, by @strdr4605)

Notes
Beeper 4.3.386 rebuilt the conversation as a two-row grid, messages above and the composer
below, and takes the thread header out of that flow with `position: absolute; top: 0`. The
theme's side-rail block had forced `position: relative` on the same header ever since the
MSN rail was added, which turned it back into an in-flow grid item. Grid auto-placement
then had nowhere to put it but an implicit third row, so the sender pill and the Feedback
button ended up underneath the composer at the very bottom of the window.

The theme no longer sets `position` on that header at all. Every v4 build positions this
header itself, so deferring to Beeper is what keeps working across versions rather than
pinning a value that happens to suit one build. `transform: none` stays, because Beeper
sets `translate(0, 0)` there and a transformed ancestor would capture the
fixed-position MSN avatar rail.

Below the 900px side-rail breakpoint, Beeper keeps its default stacked avatar-and-name
card. The MSN header is an opaque 50px bar, so the 114px stack overflowed it by 72px and
the name pill landed on top of the message list. The card is now laid out as a row that
fits inside the bar. The rule is scoped to `max-width: 899px`, so the side rail above that
width is untouched.

Both fixes were verified against Beeper Desktop 4.3.386's own stylesheets.

Upgrading from v0.2.2 requires no action for `@import` installs; copy `custom.css` again for
manual installs.
