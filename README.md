# John Patrick Corcha — Portfolio

A responsive, glassmorphism-style personal portfolio built with plain HTML, CSS, and JavaScript.

## Run locally in VS Code
1. Extract this ZIP.
2. Open the `john-patrick-portfolio` folder in VS Code.
3. Open `index.html` in a browser, or install the **Live Server** extension and choose **Open with Live Server**.

## Personalize
- Replace `assets/profile.jpg` if you want to use a different profile photo.
- Update the LinkedIn URL, email, phone, project details, or skills in `index.html` if any details change.
- The resume PDF is included in the project root and linked from the Download CV button.

## Publish with GitHub Pages
1. Sign in to GitHub and create a new **public** repository, for example `john-patrick-portfolio`.
2. Extract this ZIP. Open the extracted folder in VS Code.
3. In VS Code, open **Terminal → New Terminal** and run:

```bash
git init
git add .
git commit -m "Create personal portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/john-patrick-portfolio.git
git push -u origin main
```

4. Replace `YOUR-USERNAME` with your GitHub username. If Git asks you to sign in, complete the GitHub authentication prompt.
5. On GitHub, open your repository → **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main**, folder **/(root)**, then click **Save**.
8. Wait a minute or two. Your site will be available at:
   `https://YOUR-USERNAME.github.io/john-patrick-portfolio/`

## Notes
- This is a static site; no backend or build step is required.
- The included resume contains personal contact information. Since GitHub Pages is public, only publish it if you're comfortable making that PDF and those details publicly accessible.
