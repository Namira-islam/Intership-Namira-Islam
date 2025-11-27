# Intership-Namira-Islam

This workspace contains a simple interactive widget that teaches 6th graders how variables store and change a value.

Files added:
- `assets/src/html/widget.html` — single-file HTML with embedded CSS and JS. Open this file in a browser to try the interactive demo.

How to preview locally:

```bash
# from the repository root
xdg-open assets/src/html/widget.html   # Linux: opens the file in your default browser
# or serve with a simple HTTP server:
python3 -m http.server 8000
# then visit http://localhost:8000/assets/src/html/widget.html
```

How to publish to GitHub (summary):

1. Create a new **public** repository on GitHub.
2. In this local folder run:

```bash
git init
git add index.html README.md
git commit -m "Add variables teaching widget"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

3. (Optional) Enable GitHub Pages in the repository settings and choose the `main` branch to host `index.html`.

When published, share the repository URL or the GitHub Pages URL for review.
