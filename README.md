# My GitHub Pages Site

This repository contains a minimal static site ready to be published on GitHub Pages.

Quick publish steps

1. Initialize git (if needed), commit and set `main` branch:

```
git init
git add .
git commit -m "Initial site"
git branch -M main
```

2a. Create a GitHub repository on GitHub.com and add it as `origin` (replace values):

```
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

2b. Or use GitHub CLI to create and push in one step (optional):

```
gh repo create <your-username>/<your-repo> --public --source=. --remote=origin --push
```

3. Enable GitHub Pages

- Go to your repository on GitHub → Settings → Pages
- Under "Build and deployment", choose "Source" → `main` branch and directory `/ (root)`
- Save; your site will be available at `https://<your-username>.github.io/<your-repo>/`

Alternative: Use a `gh-pages` branch or GitHub Actions for automated deployments.

Notes
- If this is a user/organization site (username.github.io) the repo must be named exactly `username.github.io` and Pages will publish from the `main` branch root.
- For custom domains, add a `CNAME` file with the domain name.
