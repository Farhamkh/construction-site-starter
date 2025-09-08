# Construction Site Starter (Static)

A clean, general-purpose template for small construction companies. No build tools. Tailwind via CDN. Works on **GitHub Pages** or **Netlify**. Includes Formspree-ready form and commented Netlify form.

## Quick Start
1. Open `index.html` in your browser.
2. Edit `site.config.json` to rebrand (name, email, phone, service area).
3. Replace images in `assets/` (keep file names or update paths).
4. Set up the quote form:
   - **GitHub Pages:** Use Formspree → replace `action="https://formspree.io/f/YOUR_ID"`.
   - **Netlify:** Uncomment the Netlify form block and deploy on Netlify.

## Deploy Options
### GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit: construction template"
git branch -M main
git remote add origin https://github.com/<you>/construction-site-starter.git
git push -u origin main
```
Then: GitHub → Settings → Pages → Deploy from `main` (root).

### Netlify (no repo required)
- Go to app.netlify.com → **Sites** → drag this folder to deploy.
- Or connect your GitHub repo for automatic deploys.

## Notes
- The top-bar email/phone and footer license line come from `site.config.json`.
- The hero/project images are placeholders—replace with real photos.
- Keep the `mailto:` link as a fallback for users without JS or when the form service is down.
