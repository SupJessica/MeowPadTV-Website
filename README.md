# MeowPadTV Website

A static promotional website for **MeowPadTV**, an Android cat entertainment app by [Hartsoft.us](https://hartsoft.us).

The page presents the app, screenshots, featured Cat TV and toy experiences, and a coming-soon Google Play call to action. It includes a responsive layout, a screenshot lightbox, keyboard interactions, subtle ambient animation, and an encoded support-email link.

**Live site:** https://meowpadtv.hartsoft.us

## About MeowPadTV

MeowPadTV is designed to turn an Android phone or tablet into a cat-friendly playground:

- 20 shuffled Cat TV wildlife channels with natural and optional cartoon-style audio
- 7 interactive paw-swipe games and toys
- Oversized, high-contrast controls for cats
- Left/right swipes to change channels or games
- Up/down swipes to return home
- A configurable 3-to-5-second human hold lock to prevent accidental exits
- An unlock screen that automatically returns to Play Mode

The launch page highlights animated launcher scenes, Cat TV, a koi pond, and games such as yarn bounce, Purr Piano, mouse peek, and feather wand.

## Project Structure

```text
.
├── index.html          # Complete landing page: markup, CSS, and JavaScript
├── CNAME               # GitHub Pages custom domain
├── assets/
│   ├── logo.jpg
│   ├── meowpadtv-icon.jpg
│   ├── hartpad-icon.png
│   └── screenshot-*.jpg
└── videos/
    ├── *.mp4           # 31 bundled wildlife and pet video clips
    └── videos.xml      # Local MP4 and Vimeo catalog metadata
```

This repository has no package manifest or build step. `index.html` contains all of the page styling and behavior in plain HTML, CSS, and JavaScript.

## Run Locally

The page can be opened directly in a browser:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

Any static HTTP server can serve the project; no dependencies or framework setup are required.

## Video Catalog

`videos/videos.xml` is an inventory of:

- 31 local MP4 files with portrait or landscape orientation metadata
- 32 Vimeo-hosted videos with titles and orientation metadata

The MP4 files are stored in `videos/`, while the XML supplies catalog metadata that can be consumed by app tooling or future integrations.

## Deploy

The repository is prepared for GitHub Pages with a custom domain:

1. Enable GitHub Pages for the repository.
2. Configure the site to publish from the repository's default branch.
3. Keep `CNAME` in the published branch with the custom domain value.
4. Configure DNS for `meowpadtv.hartsoft.us` at the domain provider.

No build output is required; deploy `index.html`, `assets/`, and `videos/` as static files.

## Browser Features

- Responsive desktop, tablet, and mobile layouts
- Animated floating firefly accents
- Four interactive screenshot cards
- Click, Enter, and Space activation for previews
- Modal close by close button, backdrop click, or Escape key
- Lazy-loaded screenshot images
- Support email link

## License

No license file is currently included. All rights to the MeowPadTV name, artwork, screenshots, and media remain with their respective owners unless otherwise stated.
