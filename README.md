# Kekana Mining Logistics website

A one-page scroll website for Kekana Mining Logistics (drilling and side tipper services). Plain HTML, CSS and JavaScript. No framework and no build step.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: layout, fonts, text and scroll code |
| `media/clip-1080.mp4` | Animation used on desktop and large screens |
| `media/clip-720.mp4` | Lighter version used on screens 900px wide or less |

Keep `index.html` and the `media` folder together. Without `media`, the animation will not show.

## Deploy with GitHub Pages

For the first deployment, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**, then run **Deploy static site to GitHub Pages** from the **Actions** tab. After that, pushes to `main` deploy automatically. The live URL appears under **Settings → Pages**.

To test on your computer, open `index.html` in a browser.

## How it works

Scrolling plays the animation back and forward: the excavator loads the truck, the camera pulls back, then "OUR SERVICES" and the service cards slide across. The video is never played, only stepped through as you scroll.

## Changing things

All edits are in `index.html`. Search for the text you want to change.

- **Phone number:** search for `084 257 5205` (shown in the intro, a card and the bottom button) and `27842575205` (the tap-to-call links).
- **Headline and intro text:** search for `DRILLING AND HAULING`.
- **Service cards:** each one is a `<li class="card">` block with an icon, a two-line title and a short description. Copy a block to add a service. The page resizes itself.
- **Logo:** search for `KML`.
- **Colours:** at the top of the `<style>` section, under `:root`.
- **Animation:** replace the files in `media`, keeping the same names. The video should have a white background and a flat black ground strip, because the page layout is lined up to it. The clip is about 4 seconds at 24 frames per second.

## Notes

- Fonts (Anton, Archivo, JetBrains Mono) are built into `index.html`, so no internet is needed to load them.
- Tested in Chrome at desktop, tablet and phone sizes. Not yet tested in Safari, iPhone or Firefox.
- The video is an illustration made for this site, not real footage.
