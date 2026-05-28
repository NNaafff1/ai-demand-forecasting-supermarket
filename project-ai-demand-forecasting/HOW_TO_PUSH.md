# How to open and push to GitHub

1. Unzip this folder.
2. Open the folder in VS Code.
3. Check README.md and docs/*.md.
4. Create a new GitHub repository.
5. In VS Code terminal run:

```bash
git init
git add .
git commit -m "Initial ML system design document"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

Replace YOUR_GITHUB_REPOSITORY_URL with the real GitHub repository URL.
