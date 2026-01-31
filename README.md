# Privacy Policy Page (static)

This repository contains a single `PRIVACY_POLICY.md` file plus a small static site so you can host the policy easily (for example on GitHub Pages).

Files added:
- `index.html` — static HTML page that fetches and renders `PRIVACY_POLICY.md` using `marked`.
- `styles.css` — basic styling for readability.

How to host on GitHub Pages

1. Create a new Git repository (if you haven't):

```bash
git init
git add .
git commit -m "Add privacy policy site"
```

2. Create a GitHub repo and push:

```bash
git remote add origin https://github.com/<your-user>/<your-repo>.git
git branch -M main
git push -u origin main
```

3. Enable GitHub Pages:
- Go to your repository on GitHub → Settings → Pages.
- Under "Source" choose `main` branch and `/ (root)` folder, then Save.
- After a minute your site will be available at `https://<your-user>.github.io/<your-repo>/`.

Alternative: use the `gh-pages` branch or the `docs/` folder if you prefer.

Local preview

You can preview locally with a simple static server, for example using Python:

```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

That's it — let me know if you want a custom domain setup or an automated GitHub Action to publish to `gh-pages` branch.
