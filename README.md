# Where the Frame Ends · working notes

A static web page (plain HTML and CSS, no build step) with working notes on remixing Lotte Reiniger's
*The Adventures of Prince Achmed* (1926) for shared 360° cinema. For now it shows one topic: the glass plates of
Reiniger's multiplane set-up and how they become cylinders around the audience. More sections are added one by one.

```
index.html     the page
style.css      the styling
img/
  outpainting/   images of the outpainting of shot 345 (text is HTML, not in the images)
  glass-plates/  renders of the flat and cylindrical multiplane + a historical photo (labels are HTML)
```

## View it locally

Open `index.html` in a browser.

## Publish with GitHub Pages

1. Create a new repository on GitHub and upload the contents of this folder (`index.html`, `style.css`, `img/`,
   this README) to the root of the repository.
2. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`,
   folder `/ (root)`, **Save**.
3. After a minute the page is online at `https://<user-or-organisation>.github.io/<repository-name>/`.

Every change pushed to `main` is published again automatically.

## Add a section

1. Put the images in `img/<section-name>/` (JPEG, at most ±2400 px wide).
2. In `index.html`, copy the commented **NEW SECTION** block, paste it above the footer and fill it in.
   Add a link to it in the `<nav>` at the top.
3. Commit and push.

Labels on an image: wrap the image in `<div class="stage">`, add an `<svg class="leaders">` with one `<line>` and
`<circle>` per label (in image pixels), and a `<span class="tag" style="left:X%;top:Y%">text</span>` at the end of
each line (`class="tag left"` puts the text to the left of that point). See the Glass plates section.

Web images are made with `scripts/tools/bouw_website_beelden.py` in the project folder (list of sources at the top).

Keep images small: GitHub refuses files over 100 MB and Pages sites should stay under 1 GB. For video, use a short,
compressed MP4 (or link to Vimeo/YouTube).
