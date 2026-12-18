# 💗 My Love — a little universe

A single-file interactive love letter with four scenes to explore. No build step, no dependencies, no tracking.

1. **Home** — a glowing heart gate, then a shimmering headline and typed message
2. **Reasons** — six flip cards
3. **Stars** — tap eight stars to draw a heart constellation, each one unlocks a memory
4. **Note** — a typed note, then hold the heart to send it

Tap anywhere to continue, or swipe, use the dots, arrow keys or `1`–`4`.

## Smooth by design
One canvas draws stars, shooting stars and hearts from pre-rendered sprites. No blur filters, animations use only transform and opacity, the frame loop pauses on hidden tabs, and quality drops automatically on slow devices. `prefers-reduced-motion` is respected.

## Make it yours
Edit the `CONFIG` block at the top of the `<script>` in `index.html`: all text, the six reasons and the eight memories live there.

## Publish with GitHub Pages
Upload the files, then **Settings → Pages → Deploy from a branch → `main` / root**. Your page goes live at `https://<username>.github.io/<repo>/`.

## License
[MIT](LICENSE). Put your own name in the license file. Fonts: DM Sans and Playfair Display (SIL OFL) via Google Fonts.
