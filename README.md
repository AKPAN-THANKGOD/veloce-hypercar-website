# VELOCE – Hypercar Launch Site

A scroll-driven, motion-heavy landing page for a fictional limited-edition hypercar. The car stays put while the whole page changes paint: background, giant headline, accent color and car tint swap together.

**Live demo:** https://akpan-thankgod.github.io/veloce-hypercar-website/
**Repository:** https://github.com/AKPAN-THANKGOD/veloce-hypercar-website

## Features
- **Paint-swap hero:** five colorways auto-cycle, with the car driving out and a new one sliding in, spinning wheels and speed lines
- **Giant kinetic type:** the headline sits behind the car and animates letter by letter
- **Pinned wipe cards:** Engine, Aero and Cabin panels slide over each other with a dimming layer
- **Scroll-scrubbed speed scene:** a road and speedometer build as you scroll (0 → 340 km/h)
- **Count-up stats, marquee and sunburst:** constant gentle motion throughout
- **Responsive:** tuned for phones and desktop, with smooth scrolling (Lenis)

## Tech stack
HTML, CSS and vanilla JavaScript with [GSAP](https://gsap.com/) + ScrollTrigger and [Lenis](https://lenis.darkroom.engineering/), loaded from CDNs. No build step. Single file.

## Run locally
Open `index.html` in a browser (internet needed for the CDN scripts and Google Fonts).

## Deploy on GitHub Pages
1. Push `index.html` to the root of a repository.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.**
3. Your site goes live at `https://<username>.github.io/<repo>/`.

## Customize
- **Colorways, names and copy:** the `W` array in the `<script>`.
- **Car image:** replace the `src` of `<img id="carimg">` with your own transparent PNG/WebP. The paint swap works by hue-shifting a red car, so tweak the `CF` filter array if your car is another color.
- **Sections and text:** plain HTML at the top of `<body>`.

## Image credit and licensing
The code is released under the MIT License (see `LICENSE`). The car photo is a placeholder and is **not** covered by that license. Replace it with an image you own or have rights to before using this commercially.
