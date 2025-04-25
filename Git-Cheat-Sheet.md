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
## 🍃 Branch Naming Conventions

To keep our repository organised and easy to navigate, we follow a standard naming convention for all branches. Please use the prefixes below when creating a new branch.

| Prefix       | Purpose                                                              | Example                        |
|--------------|----------------------------------------------------------------------|--------------------------------|
| `feature/`   | New features, content additions, or layout changes                   | `feature/host-bios`            |
| `bugfix/`    | Fixing bugs, layout issues, or broken behaviour                      | `bugfix/footer-wrap`           |
| `hotfix/`    | Urgent fix to production (usually merged directly to `main`)        | `hotfix/email-link`            |
| `chore/`     | Routine maintenance like dependency upgrades or config changes      | `chore/dependency-updates`     |
| `docs/`      | Documentation updates (README, wiki, contributing guides)           | `docs/contributing-update`     |
| `test/`      | Experimental or spike work not yet approved for release             | `test/calendar-feed`           |

### Notes
- Branch names should be lowercase and use hyphens (`-`) to separate words.
- Keep names short but descriptive.
- You can always refer to this file when naming your branches.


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