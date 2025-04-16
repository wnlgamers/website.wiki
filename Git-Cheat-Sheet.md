# Git Cheat Sheet for WNL Gamers

## 🔁 Keeping your main branch up to date
```bash
git checkout main
git pull origin main
```

## 🌿 Creating a new feature branch from main
```bash
git checkout main
git pull origin main
git checkout -b feature/your-branch-name
```

## 💾 Saving your work
```bash
git add .
git commit -m "Descriptive message about your change"
git push -u origin feature/your-branch-name
```

## 📤 Creating a pull request
- Push your branch as above.
- Go to GitHub, and open a pull request into `main`.

## 🔄 Syncing your branch with latest main
```bash
git checkout main
git pull origin main
git checkout feature/your-branch-name
git rebase main
```

If there are conflicts, resolve them, then:
```bash
git add .
git rebase --continue
```

## 🧼 Deleting finished branches
```bash
git branch -d feature/your-branch-name
git push origin --delete feature/your-branch-name
```