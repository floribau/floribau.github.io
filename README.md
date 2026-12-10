# Florian Bauer — Personal Portfolio

Source code for my personal portfolio website, live at **[floribau.github.io](https://floribau.github.io/)**.

[![Bio page preview](assets/media/bio-page-sample.png)](https://floribau.github.io/)

Built with [Hugo](https://gohugo.io/) and the [HugoBlox Academic CV](https://github.com/HugoBlox/kit) template, styled with Tailwind CSS, and deployed automatically to GitHub Pages via GitHub Actions.

## Structure

- `data/authors/me.yaml` — Profile bio, education, work experience, teaching, skills, languages, and awards
- `content/` — Site pages (`_index.md`, `experience.md`, `skills-awards.md`, and `projects/`)
- `config/_default/` — Hugo, menu, module, and HugoBlox theme/SEO settings
- `layouts/_partials/hbx/blocks/` — Custom and overridden HugoBlox blocks (`resume-teaching`, `resume-experience`)
- `assets/media/` — Site favicon (`icon.png`) and profile avatar (`authors/me.png`)
- `static/uploads/` — Downloadable PDFs (`resume.pdf`, `bachelor-thesis.pdf`)

## Local Development

Requires **Hugo Extended `0.162.1`** (matching `hugoblox.yaml`), **Go**, and **Node.js 22 / pnpm**:

```bash
pnpm install
pnpm dev
```

## Deployment

Pushing to `main` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds the site with Hugo + Pagefind and deploys it to GitHub Pages.

## Credits & License

Based on the [HugoBlox Academic CV](https://github.com/HugoBlox/kit) template (MIT License — see [LICENSE.md](LICENSE.md)).
