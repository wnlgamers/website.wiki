# WNL Gamers Website - Configuration Notes

This wiki contains key information about how the website is structured and configured. It's intended for contributors or maintainers who want to understand how the site works under the hood.

---

## Contents
- [Overview](#overview)
- [Navigation Management](#navigation-management)
- [Host Profile Configuration](#host-profile-configuration)
- [Styling and Custom CSS](#styling-and-custom-css)
- [Future considerations](#future-considerations)
- [Preview and Deployment](#preview-and-deployment)

---

## Overview
The WNL Gamers website is built using **Jekyll** and hosted on **Cloudflare Pages**. Content is written in Markdown, with layouts and includes rendered via Liquid templating.

Key features:
- Custom navigation powered by a YAML data file.
- Host profiles dynamically generated from a central data file.
- Game lists loaded from BoardGameGeek via client-side JavaScript.
- Responsive CSS and custom theme tweaks.

---

## Navigation Management
The navigation bar at the top of the site is controlled via a YAML file at:

```
_data/navigation.yml
```

Each entry in the file represents a page tab:
```yaml
- name: Home
  url: /
- name: Games
  url: /games
- name: Hosts
  url: /hosts
- name: About
  url: /about
```

To change the order or add a new page to the navigation:
1. Update the `navigation.yml` file.
2. Ensure the corresponding `.md` page exists in the root or appropriate folder.

---

## Host Profile Configuration
Host information and geeklist IDs are stored in the data file:

```
_data/hosts.yml
```

Example structure:
```yaml
- name: Phil
  geeklist_id: 355850
  bio: "I love quirky, clever games and sharing them with new people."
  image: phil.jpg
```

This is dynamically rendered in the `/hosts` page, using JavaScript to load geeklists and bio content based on the data file. If you want to:
- Add a new host: create a new entry in the YAML file and add a matching image in `assets/images/hosts/`
- Change a geeklist: update the `geeklist_id` in the file
- Update bio: edit the `bio` field

---

## Styling and Custom CSS
The theme uses the [Midnight GitHub Pages theme](https://github.com/pages-themes/midnight), with custom styles added via:

```
assets/css/style.scss
```

This file starts with:
```scss
---
---
@import "{{ site.theme }}";
```

Additional CSS is written below the import to override theme defaults. Responsive tweaks, layout changes, and host styling are all handled here.

---

## Future Considerations

### Cookie Consent and Google Analytics

Currently, the site does **not** use any cookies or tracking scripts, so a cookie banner is **not required** under UK and EU regulations (GDPR, PECR).

If we ever add Google Analytics or other third-party tools that set cookies:
- We **must** introduce a cookie consent mechanism that prevents those scripts from loading until the user agrees.
- A simple tool like [Osano CookieConsent](https://www.osano.com/cookieconsent) can be used to block scripts conditionally.
- Implementation is lightweight and can be done via JavaScript.

We’ve parked an [open GitHub issue](https://github.com/wnlgamers/website/issues) to track this idea.

---

## Preview and Deployment
Live hosting is managed via **Cloudflare Pages**. The `main` branch is deployed to the production site - [wnlgamers.uk](https://wnlgamers.uk)

### Development Flow:
- Use feature branches (e.g. `feature/content-update`) for changes - [See branch naming conventions](https://github.com/wnlgamers/website/wiki/Git-Cheat-Sheet#-branch-naming-conventions)
- Test the branch locally or through the relevant Cloudflare site e.g. bugfix-removespaceinfooter.website-a8e.pages.dev
- Once ready, submit a PR from the feature branch into `main`
- A link to the Cloudflare test site will be included in the PR under Checks > Cloudflare workers and pages

### Preview Site:
![image](https://github.com/user-attachments/assets/b0609bfd-4b5d-45a1-9b86-6ec149cdb46d)

---

For more on contributing, check the [CONTRIBUTING.md](https://github.com/wnlgamers/website/blob/main/.github/CONTRIBUTING.md) file in the repo.

---

Let us know if you'd like anything added to this page!
