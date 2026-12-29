# Sanket Chandrakant Katale — Portfolio Website

A responsive, single-page portfolio built with plain HTML, CSS, and JavaScript. No frameworks, packages, or build step required.

The design uses a transit-wayfinding visual language: an SVG route diagram ties together the .NET/Angular stack, Transfer Convey, Jenkins, and the travel and content-creation side.

## Preview locally

Open `index.html` in any browser, or run a local server from this folder:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Before publishing (important)

Replace the placeholder details marked with `TODO` in `index.html` and `script.js`:

1. **Email address** — `your.email@example.com` appears in `index.html` (Contact links and form note) and in `script.js` (`recipient`).
2. **Social links** — update the LinkedIn, Facebook, YouTube, and GitHub URLs with your real profile/channel links.
3. **Transfer Convey** — refine the project description, your specific role, and the impact.
4. **Optional:** add a profile photo, resume link, or more projects.

## Customising

- **Content:** all text lives in `index.html`, including the SVG route diagram labels.
- **Colours and type:** CSS variables at the top of `styles.css` (`:root`).
- **Interactions:** mobile menu, active nav highlighting, and contact form in `script.js`.

## Deploy for free

- **GitHub Pages:** push these files to a GitHub repository, then go to **Settings → Pages → Deploy from a branch** (`main`, `/root`).
- **Netlify / Vercel:** drag-and-drop the folder, or connect a Git repository. No build command needed.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure, content, and SVG route diagram |
| `styles.css` | Wayfinding styling, responsive layout |
| `script.js` | Menu, active nav, contact form |
