# MeowPadTV Website

A responsive product website for **MeowPadTV**, an Android cat-TV and interactive toy experience created by [Hartsoft.us](https://hartsoft.us).

The site presents the app's Cat TV channels and paw-friendly games, provides an interactive screenshot gallery, and indicates that the Android app is coming soon to Google Play.

**Live site:** [meowpadtv.hartsoft.us](https://meowpadtv.hartsoft.us)

## Features

- Animated, high-contrast landing page with an app-style visual theme
- App preview and a keyboard-accessible screenshot lightbox
- Overview of 20 wildlife Cat TV channels and 7 interactive games
- Coming-soon presentation for Google Play
- Responsive layout for phones, tablets, and desktop browsers
- Support email link that constructs the address in the browser
- Optional local hosting of 31 MP4 Cat TV clips

## App Highlights

- Looping wildlife and backyard animal videos with natural audio
- Independent background-music volume control
- Left/right swipes for changing channels or games
- Up/down swipes for returning to the home launcher
- A human hold lock designed to prevent accidental cat exits
- Interactive experiences such as Koi Pond, Bug Catcher, Yarn Bounce, Purr Piano, and Feather Wand

## Project Structure

```text
.
├── index.html       # Complete page markup, styles, and interaction scripts
├── CNAME            # GitHub Pages custom domain
├── assets/
│   ├── logo.jpg
│   ├── meowpadtv-icon.jpg
│   └── screenshot-*.jpg
└── videos/
    ├── videos.xml   # Local and Vimeo Cat TV catalog
    └── *.mp4        # Locally bundled wildlife clips
```

## Technology

This is a dependency-free static website:

- HTML5
- CSS3
- Vanilla JavaScript
- GitHub Pages hosting

No build step, package manager, or runtime dependency is required.

## Local Preview

From the repository root, start a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

You can also open `index.html` directly in a browser, but an HTTP server more closely matches GitHub Pages behavior.

## Media Catalog

`videos/videos.xml` is an XML catalog of the available content. It lists 31 local MP4 files and matching Vimeo entries, including each item's portrait or landscape orientation.

The catalog is currently not parsed by `index.html`; it is available for app integration or future catalog-driven pages.

## Deployment

The repository is configured for GitHub Pages through the `CNAME` file:

```text
meowpadtv.hartsoft.us
```

Push changes to the configured GitHub Pages branch to update the live site. DNS for the custom domain must continue to point to GitHub Pages.

## Support

For MeowPadTV support, use the support button on the website or contact:

**support@hartsoft.us**
