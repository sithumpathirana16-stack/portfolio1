# Sithum Pathirana — Personal Portfolio

A personal portfolio website built with HTML, CSS, and vanilla JavaScript, showcasing personal information,
education, skills, and projects. Deployed automatically to GitHub Pages via a GitHub Actions CI/CD pipeline.

## 🔗 Live Site
https://YOUR-USERNAME.github.io/REPO-NAME/

## 🛠️ Built With
- HTML5
- CSS3
- Vanilla JavaScript
- GitHub Actions (CI/CD)
- GitHub Pages (hosting)

## 🚀 CI/CD Pipeline
Every push to the `main` branch triggers `.github/workflows/deploy.yml`, which:
1. Checks out the repository
2. Configures GitHub Pages
3. Uploads the site as a build artifact
4. Deploys it automatically to GitHub Pages

No manual deployment steps are needed — push to `main` and the live site updates within ~1 minute.

## 📁 Project Structure
```
.
├── index.html
├── style.css
├── script.js
├── .github/
│   └── workflows/
│       └── deploy.yml
└── README.md
```

## ✏️ Customization
Update personal details, projects, and contact links in `index.html`. Replace the placeholder project cards
in the `#projects` section with your own real projects and repository links.
