# Let's Taco 'Bout It

Michael Liendo's very serious ten-slide case for street-style carne asada tacos.

[Open the deck](https://lets-taco-bout-it-seven.vercel.app)

## Run it

```sh
python3 -m http.server 8000
```

Visit <http://localhost:8000>. Use the arrow keys, spacebar, or the on-screen arrows to move between slides. On a phone, swipe left or right. To make local copy edits, press **E**. If you export the HTML, save it alongside the `assets/` folder so the image paths keep working.

## Structure

[![GitHub hosts index.html and assets. Vercel serves the files. The browser scales and runs the slides.](assets/architecture.png)](assets/architecture.html)

There is no build step. `index.html` contains the slides, styles, and controls; `assets/` holds the local photos and diagrams. The browser scales the fixed 16:9 stage to fit the window.

## Image credits

- Cover photo: `assets/true.jpeg`, supplied by Michael Liendo.
- Taco imagery: generated for this deck with FLUX.2 [klein] via Vercel AI Gateway.
- Social preview: composed for this deck using the generated carne asada photo.
