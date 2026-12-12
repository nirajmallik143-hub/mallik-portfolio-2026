# Repository Setup Guide

1. Verify GitHub CLI authentication:
   `gh auth status`
2. Ensure `README.md`, `SETUP.md`, `LICENSE`, and `index.html` exist in `~/mallik-portfolio-2026`.
3. Stage and commit files:
   `git add README.md SETUP.md LICENSE index.html`
   `git commit -m "feat: add 2026 portfolio, MIT license, and setup guide"`
4. Create and push the GitHub repository:
   `gh repo create mallik-portfolio-2026 --public --source=. --remote=origin --push`
