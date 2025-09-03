# Gemini Fitness — Static Site

A single-page static site for a gym, built with plain HTML/CSS/JS.

## Project Structure
- `index.html`: Main page markup
- `assets/css/`: Tokens, base styles, components
- `assets/js/`: Minimal JS (`main.js` slider + nav)
- `assets/images/`: Hero, trainers, facility, cases, and `local.png` (map)
- `seo/`: Placeholders for metadata, robots, sitemap

## Local Preview
You can serve the site locally with any static server. For example:

- Python 3: `python3 -m http.server 8080`
- Node (http-server): `npx http-server -p 8080`

Then open `http://localhost:8080`.

## Deploy — GitHub Pages
This repo is static and ready for GitHub Pages.

1) Push the repo to GitHub (see below).
2) In GitHub: Settings → Pages → Build and deployment
   - Source: Deploy from a branch
   - Branch: `main` and `/ (root)`
3) Save. Your site will be available at the URL GitHub shows.

Tip: Add `.nojekyll` (already handled if needed) to avoid Jekyll processing.

## First Commit & Push
```
# one-time init in this folder
git init
git add .
git commit -m "chore: initial site"

# set main and remote
git branch -M main
git remote add origin https://github.com/sin77812/gym.git

# push
git push -u origin main
```

If prompted, sign in to GitHub or create a Personal Access Token (classic) with `repo` scope and use it as the password.

## Notes
- Map area uses `assets/images/local.png` as a static placeholder.
- Hover contrast in navigation is adjusted for readability.
- Images are lazy-loaded where appropriate.
