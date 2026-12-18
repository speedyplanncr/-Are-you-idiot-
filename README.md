# Are You an Idiot? 🤨

A tiny, silly browser game with one rule: you can't say "No".

Every time you press **No**, it shrinks, spins and fades away while **Yes** keeps growing. After four presses "No" disappears completely, and the only way out is **Yes**.

## Features

- "No" button that shrinks, rotates and fades on every press, with a small particle burst
- "Yes" button that grows with each failed attempt
- Confetti celebration and an animated success message
- Animated aurora background, glass-style card with a rotating gradient border
- 3D tilt and light that follow the pointer on devices with a mouse
- Respects `prefers-reduced-motion`
- No dependencies and no build step: everything lives in a single `index.html`

## Run it

Open `index.html` in any modern browser.

## Built with

- HTML5
- CSS3 (custom properties, `conic-gradient` border, `backdrop-filter`, keyframe animations)
- Vanilla JavaScript (DOM and Canvas confetti)
