# Night Building

An apartment building where every window hides a tiny animated scene. Light all nine and the sun comes up.

**Live demo:** https://bhavyatech-code.github.io/night-building/

Built with only HTML and CSS. No JavaScript, no images.

## How it works

- Each window is a `<label>` with a hidden checkbox. CSS uses `:checked` to turn the light on.
- The number of lit windows is counted with CSS counters.
- The sunrise uses `:has()` to check that no window is still dark.
- "Lights out" is a plain form reset button.
- Every scene is drawn with `clip-path`, gradients and rounded boxes, and moves with `@keyframes`.
- It works with a keyboard and respects reduced-motion settings.

## Run it

Download the files and open `index.html` in an up-to-date browser.
