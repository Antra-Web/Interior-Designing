# Studio Faye — Interior Design Website

A 5-page animated marketing site for a residential interior design studio. Pure HTML/CSS/JS — no build step, no dependencies to install.

## Pages
- `index.html` — Home (animated floor-plan hero, material swatch rail, featured projects, process)
- `about.html` — Studio story, values, team
- `portfolio.html` — Filterable project grid
- `services.html` — Pricing tiers, timeline, FAQ accordion
- `contact.html` — Contact form + studio info

## Structure
```
studio-faye/
├── index.html
├── about.html
├── portfolio.html
├── services.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── assets/
│   ├── favicon.svg
│   └── og-image.svg
└── README.md
```

## Run it locally
No build tools needed. Either:
1. Double-click `index.html` to open it in a browser, or
2. Serve it locally for a cleaner experience:
   ```bash
   python3 -m http.server 8000
   ```
   then visit `http://localhost:8000`

## Upload to GitHub

**Option A — GitHub website (no command line):**
1. Go to [github.com/new](https://github.com/new) and create a new repository (e.g. `studio-faye-website`). Don't initialize it with a README.
2. On the new repo page, click **"uploading an existing file"**.
3. Drag in every file and folder from this project, keeping the folder structure (`css/`, `js/`, `assets/` must stay as folders).
4. Commit the files.

**Option B — Git command line:**
```bash
cd studio-faye
git init
git add .
git commit -m "Initial commit: Studio Faye website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/studio-faye-website.git
git push -u origin main
```

## Publish it for free with GitHub Pages
1. In your repo, go to **Settings → Pages**.
2. Under "Build and deployment," set **Source** to `Deploy from a branch`.
3. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
4. Your site goes live at `https://YOUR-USERNAME.github.io/studio-faye-website/` within a minute or two.

## Customizing
- **Colors, fonts, spacing:** all defined as CSS variables at the top of `css/style.css` under `:root`.
- **Copy and studio details:** edit directly in each `.html` file (name, address, phone, and email currently use placeholder values — search for "Studio Faye" and the placeholder phone/email to swap in real details).
- **Fonts:** loaded from Google Fonts (Fraunces, Work Sans, IBM Plex Mono) via `<link>` tags in each page's `<head>`.
- **Photos:** the site currently uses line-drawn SVG illustrations instead of photography so it works immediately with no assets to source. To swap in real project photos, replace the `<svg>` blocks inside `.project-thumb` and `.team-avatar` with `<img>` tags pointing to files you add under `assets/`.
- **Favicon / social preview:** `assets/favicon.svg` and `assets/og-image.svg` are simple placeholder marks in the site's palette — swap them for your real logo whenever you have one.
- **Contact form:** currently shows a success message on submit but doesn't send anywhere. To make it functional, point the `<form>` at a service like Formspree, Netlify Forms, or your own backend endpoint.

## Browser support
Modern evergreen browsers (Chrome, Firefox, Safari, Edge). Respects `prefers-reduced-motion` for users who disable animations at the OS level.
