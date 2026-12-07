# Memory Sketcher

> **Your moments, in every stroke.**  
> Three photos, one story — hand-sketched live photo strip studio & booth queue web app (`@memosketch_`).

## Highlights
- **Single-File HTML Architecture**: All markup, styles, motion graphics, and interactive booth logic live inside [`index.html`](./index.html) (no build step required).
- **Living Sketchbook Motion Graphics**:
  - Studio intro curtain with illustrated mascot reveal
  - Live self-drawing 3-frame hero photo strip with animated sketching pencil & 3D interactive strip deck
  - 3-Act animated motion storyboard (*Snap → Sketch → Print*)
  - Velocity-reactive dual kinetic marquee, scroll-progress pencil track, parallax margin doodles, and canvas sparkle/confetti FX
  - Built-in **Motion / Calm** toggle (`prefers-reduced-motion` aware) and **Light / Dark** theme switch
- **Customer Booth Configurator**: Pick from 3 signature strips (*Misty Star*, *Sky Pinstripe*, *Cream Star*), upload or capture 3 photos with live center-cropped preview, and track live queue progress.
- **Artist / Seller Panel**: PIN-protected workspace (default demo PIN: `2026`) with queue open/pause controls, status workflow (`Waiting → Drawing → Ready`), reference zoom lightbox with 3×3 proportion grid & B&W sketch contrast, plus Firebase Firestore sync with automatic `localStorage` fallback.

## Project Structure
```text
memorysketcher/
├── index.html                           # Main single-file website
├── README.md                            # Project documentation
├── .gitignore                           # Git ignore rules
└── assets/
    ├── images/
    │   └── mascot-logo.png              # Memory Sketcher illustrated mascot logo
    └── templates/
        ├── strip-cream-star.png         # Cream Star print strip template
        ├── strip-misty-star.png         # Misty Star print strip template
        └── strip-sky-pinstripe.png      # Sky Pinstripe print strip template
```

## Run Locally & Deploy
- **Local preview**: Open `index.html` directly in a browser, or run any static server (e.g. `npx serve .` or `python -m http.server`).
- **Deploy to Netlify / GitHub Pages**: Connect this repository directly with root publish directory (`.`) and no build command.
