# TAOPA 360° · process page

A static web page (plain HTML and CSS, no build step) about TAOPA 360°: a remix of a sea fragment from a silhouette
film by Lotte Reiniger for a cylindrical 360° screen. It explains the cylindrical multiplane principle and collects
notes and images from the process.

```
index.html     the page
style.css      the styling
img/
  principle/   explanatory images
  process/     work images, named YYYY-MM-DD_name.jpg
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

## Add a process entry

1. Put the image(s) in `img/process/`, named `YYYY-MM-DD_short-name.jpg` (JPEG, at most ±2400 px wide).
2. In `index.html`, copy the commented **template** at the top of the Process section and paste it where it says
   `New entries go here`. Fill in the date, title, text and image paths.
3. Commit and push.

Keep images small: GitHub refuses files over 100 MB and Pages sites should stay under 1 GB. For video, use a short,
compressed MP4 (or link to Vimeo/YouTube).
