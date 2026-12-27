# Ink plate

A footer band cut from a photograph. Built after watching an eight-footer design reel
(@charles.unemployed, "8 footers worth scrolling for").

The reel is not a tool and not a template. Eight finished footers, each held up while the author
names it, and one rule underneath all of them: the links sit on one flat colour, and the last
thing on the page is a single image that carries the business. One focal point. The image is the
last word.

Reproducing that costs nothing. Two of the eight are photographs, four are hand illustration, two
are print treatments. Only the print treatments can be made from a photograph you already have,
which is what this page does.

## What it does

Drop a photo, or use one of the four that ship with it (the shop's own photographs, from its site).
Pick a treatment, an ink and a paper, drag the focus until the band holds one thing, take the PNG.

Three treatments, all computed from the photo's own tone and edges:

- **Line and wash**: six flat washes of one ink over the paper, plus drawn edges. The washes come
  from a median-filtered, blurred luminance so the tone steps follow masses, not grain.
- **Pen and ink**: edge line work, then hatching at 45° in the shadows and a second pass at 115°
  in the deepest ones. Line spacing and edge threshold follow the line-weight slider.
- **Engraving**: the same machinery with a tighter, single-direction line at 62° and a heavier
  weight on the darkest tone, the way intaglio reads.

Every band is a 3:1, 4:1 or 5:1 crop around the focus point, at 1600 px wide. One click exports a zip: `plate.png`, `FooterBand.jsx` and a two-line readme. The component takes
the image path as a prop (`src`), so it drops into any client site without editing.

## What it does not do

- It cannot draw. The hand illustrations in the reel are an illustrator's work. A drawn camel or a
  drawn mountain is a commission, not a filter.
- It will not invent a scene. A band of a photo with nothing in it is a band of nothing. One
  subject filling the height is the whole requirement.
- It does not write your footer. The links, the address and the number in the demo are the shop's
  real ones, typed in by hand, not generated.

## Run it

```
npm install
npm run dev
npm run build
```

`base: './'` in `vite.config.js`, so `dist/` works from any subpath, including GitHub Pages.

## Files

- `src/plate.js`: the image maths: normalise, median, blur, Sobel, dilate, hatch, compose.
- `src/App.jsx`: the page: the eight devices, the maker, the footer in place, the limits.
- `public/refs/`: the four photographs the page ships with.
