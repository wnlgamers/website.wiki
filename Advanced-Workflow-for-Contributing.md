# Advanced Workflow for Contributing

This guide is for contributors working locally with Git to make larger changes to the WNL Gamers site.

---

## 1. Set Up Your Local Environment

- Clone the repository from GitHub.
- Install Ruby, Bundler, and Jekyll (see the Wiki for full setup instructions).
- From the root of the project, run:
  ```bash
  bundle install
  bundle exec jekyll serve
  ```
- Visit `http://localhost:4000` in your browser to preview the site.

---

## 2. Create a Feature Branch

Start by making sure your `main` branch is up to date:

```bash
git checkout main
git pull origin main
```

Then create a new branch for your work:

```bash
git checkout -b feature/your-branch-name
```

---

## 3. Make and Commit Your Changes

After editing or adding files:

```bash
git add .
git commit -m "Descriptive commit message"
```

---

## 4. Keep Your Branch in Sync

Before submitting a pull request, rebase your branch to make sure it's up to date with `main`:

```bash
git fetch origin
git rebase origin/main
```

If there are merge conflicts, Git will prompt you to resolve them.

---

## 5. Push Your Branch

```bash
git push -u origin feature/your-branch-name
```

---

## 6. Open a Pull Request

Go to the GitHub repository and click "Compare & Pull Request" for your branch.

- Add a clear title and description.
- Link to any relevant issues (e.g., `Closes #12`).
- Wait for review and approval before merging.

---

## 7. Preview Deployment

Once your PR is open, Cloudflare Pages will automatically create a preview site for the branch.

You can view the link in the PR comments section from the Cloudflare bot.

---

## Notes

- Avoid committing `_site/` or any build artifacts.
- Avoid changing configuration or workflow files unless required.
- Keep PRs focused and scoped to a single change or feature.
