# Math you can watch

Short, self-contained visual explanations of math ideas. Each animation is **one HTML file**:
no build step, no libraries. Open it in a browser to watch it, open it in an editor to learn from it.

## Animations

| Folder | Idea |
|---|---|
| `odd-squares/` | 1 + 3 + 5 + … = n² |
| `tusi-couple/` | The Tusi couple |
| `fourier-circles/` | Fourier epicycles |
| `lissajous/` | Lissajous curves |
| `circle-area/` | Area of a circle by cutting it into slices |
| `pythagorean-theorem/` | Pythagorean theorem: slide four triangles |
| `geometric-series/` | Geometric series: halves that fill a square |
| `binomial-square/` | (a + b)² expanded by cutting a square |
| `difference-of-squares/` | a² − b² = (a − b)(a + b) by cutting an L |
| `derivative-tangent/` | Derivative: secant lines becoming a tangent |
| `integral-area/` | Integral as area, and why its slope is the height |
| `triangular-numbers/` | Triangular numbers: two staircases make a rectangle |
| `spirograph/` | Spirograph curves from a rolling circle |
| `fibonacci-spiral/` | Fibonacci squares and the golden spiral |

## Run one

Double-click any folder's `index.html`, or open the landing page `index.html` in this folder.
Add `#t=3.5` to the address to freeze an animation at 3.5 seconds (handy for screenshots).

## Look and feel

Every animation starts with the same `THEME` block of CSS variables (near-black background, one cyan accent,
monospace type). Copy that block into a new animation and it matches the rest. Change the colors there and
each file updates. Inside each file, the code is split into: the idea (a comment at the top), shared boilerplate,
and a short section marked "THE ANIMATION" where the actual math lives.

## Put it online (free)

1. Create a GitHub repo and push this folder.
2. Repo Settings, then Pages, then deploy from the `main` branch root.
3. Each animation gets a live link, for example `https://<you>.github.io/<repo>/odd-squares/`.
