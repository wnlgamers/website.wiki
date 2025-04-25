# Advanced Contributor Setup

This page provides details for contributors who want to run the WNL Gamers website locally or customise its layout and structure.

---

## 🧰 Tools You’ll Need

- **Git** – [Download](https://git-scm.com/)
- **Ruby** – Used by Jekyll
  - [Windows](https://rubyinstaller.org/)
  - macOS: `brew install ruby`
  - Linux: `sudo apt install ruby-full`
- **Bundler** – Dependency manager: `gem install bundler`
- **Jekyll** – Static site generator: `gem install jekyll`

---

## 🖥️ Running the Site Locally

### Option 1 – Terminal Setup

```bash
git clone https://github.com/wnlgamers/website.git
cd website
bundle install
bundle exec jekyll serve
```

Visit [http://localhost:4000](http://localhost:4000) to preview.

### Option 2 – Using Visual Studio Code

1. Clone the repo inside VS Code
2. Install extensions:
   - Ruby
   - Markdown All in One
3. Open Terminal in VS Code and run:
```bash
bundle exec jekyll serve
```
---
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

---

## 🧪 Configuration Tips

- You can use multiple config files:
```bash
bundle exec jekyll serve --config _config.yml,_config_dev.yml
```

- Styles and layouts are controlled in:
  - `_layouts`, `_includes`, and `_sass`
  - Custom styles in `assets/css/style.scss`

---

## 📤 Deployment & Preview

- The site is deployed via **Cloudflare Pages**.
- Every branch automatically generates a **preview** site at:
```
https://[branch-name].website-a8e.pages.dev/
```

Production lives at [https://wnlgamers.uk](https://wnlgamers.uk)

---

## 🔐 Notes

- Never commit the `_site/` folder.
- Avoid accidental changes to `.gitignore`, GitHub workflows, or key files like _config.yml

---

Thanks for helping keep things tidy!
