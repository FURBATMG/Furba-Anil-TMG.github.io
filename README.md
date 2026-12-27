# Anil Tamang — Civil Engineering Portfolio

A responsive, static portfolio site for Anil Tamang. It uses plain HTML and CSS, so no build step or package installation is needed.

## Preview locally

Open `index.html` in a browser, or run a local static server from this directory, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Open the repository’s **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Once deployment finishes, open the site URL shown on the Pages settings screen.

The page is served from the repository root; its images and stylesheet use relative paths, which also work when Pages publishes the repository as a project site.

## Code structure

- `index.html` — page content, navigation, East-West Highway photos, survey-training photos, videos and redacted site records, Tukmachi HSE and villa site-visit galleries, experience, education and contact links.
- `styles.css` — colors, typography, responsive layout, and accessibility states.
- `assets/` — the portrait and site-progress photographs, unique highway construction video clips, and redacted highway record examples.

The published record photos obscure personal and project identifiers, signatures, dates, chainages, survey coordinates and selected concrete-mix values. Formal contractor approval paperwork is not included.

Update personal details in `index.html`. Replace images in `assets/` while keeping the filenames in the gallery and portrait markup, or update those image paths when adding new files.
