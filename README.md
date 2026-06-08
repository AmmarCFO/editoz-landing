# Editoz Club, Landing Page

Static landing page (HTML/CSS, plus background videos and client photos).

## Files
- `index.html` , the page
- `hero.mp4`, `section-2.mp4`, `showcase-1.mp4`, `showcase-grid.mp4`, `showcase-final.mp4` , background videos
- `client-*.png` , client photos (testimonials + case studies)
- `.nojekyll` , tells GitHub Pages to serve all files as-is

## Deploy with GitHub Pages
1. Create a new GitHub repository (e.g. `editoz-landing`).
2. Upload every file in this folder to the repo root (keep the filenames exactly).
3. In the repo: Settings -> Pages -> Build and deployment -> Source: "Deploy from a branch", Branch: `main` / root, Save.
4. Wait ~1 minute. Your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Notes
- All asset paths are relative and lowercase with no spaces, so videos and images load correctly when hosted.
- Missing client photos still needed: `client-herjavec.png`, `client-robert.png`, `client-daniel.png`, `client-kaushi.png`. Drop them in the repo root (same names) and they appear automatically.
- The booking calendar and form are visual mockups; wire to a real scheduler/form before launch.
