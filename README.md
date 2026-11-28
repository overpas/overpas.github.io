# Personal website

A small static site (Home, Projects, Blog, CV) built with [Eleventy](https://www.11ty.dev/)
and published to GitHub Pages by a GitHub Actions workflow. Every push to `main` rebuilds
and redeploys the site.

## Add a blog post

Create a markdown file in `src/blog/`, named `YYYY-MM-DD-short-title.md`:

```markdown
---
title: "My post title"
date: 2026-03-14
summary: "One line shown in the post list and the RSS feed."
---

Write the post in Markdown here.
```

Commit and push. The post appears on the Blog page (grouped by year), in "Latest writing"
on the Home page, and in the RSS feed at `/feed.xml`. Its address is `/blog/short-title/`
(the date prefix is dropped). Add `draft: true` to keep a post out of the site.

Images: put them in `src/assets/` and use `![Alt text](/assets/picture.jpg)`.

## Add a project

Create a markdown file in `src/projects/`, for example `src/projects/my-tool.md`:

```markdown
---
title: "My tool"
year: 2026
tagline: "One line shown on the Home page."
tech: ["TypeScript", "SQLite"]
source: "https://github.com/your-handle/my-tool" # optional
live: "https://my-tool.example.com" # optional
featured: true # optional: show on the Home page
order: 1 # optional: order within the same year
---

Two lines on the problem, what you built, and your role.
```

Projects are listed newest year first. The Home page shows up to three `featured` projects
(or the three newest if none are featured).

## Fill in your details

All personal content is in `[square-bracket placeholders]`:

| What                                                         | Where                                                               |
| ------------------------------------------------------------ | ------------------------------------------------------------------- |
| Name, role, intro, "Now" list, social links, email, site URL | `src/_data/site.yaml`                                               |
| CV: summary, experience, education, skills, languages        | `src/_data/cv.yaml`                                                 |
| Placeholder posts and projects                               | delete the `placeholder-*` files in `src/blog/` and `src/projects/` |
| Favicon (the "Y" monogram)                                   | `src/assets/favicon.svg`                                            |

Notes on the data files:

- `url` in `site.yaml` is the full URL of the published site with no trailing slash. The RSS feed
  and link previews use it.
- `now` rows in `site.yaml` can be added, removed or reordered freely.
- `socials` in `site.yaml` are the header icon links. `icon` is one of `linkedin`, `github`,
  `telegram`, `x`, `link`. Delete a row to hide that icon.
- `email` in `site.yaml` shows as the envelope icon. Set it to `""` to hide it.
- `experience` in `cv.yaml` is newest first. Leave `end` out for the current job, which then
  shows "Present".
- Each `experience` entry can list `projects`. A project has `name`, and optional `url`,
  `description`, `dates` (free text), `role`, `tech` and `highlights`.
- `projects` in `cv.yaml` are the personal projects: `name`, optional `url` and `description`.

Colors and type live at the top of `src/css/style.css`.

## CV PDF

The PDF for the "Download PDF" button is not in this repository. It lives as `cv.pdf` at the root
of the private repository `overpas/cv`. The deploy workflow fetches it before the build. The
button shows only when the build finds the PDF.

One-time setup:

1. Create a key pair: `ssh-keygen -t ed25519 -f cv_deploy_key -N ""`.
2. In the private repository, add `cv_deploy_key.pub` as a deploy key (read access only).
3. In this repository, add the content of `cv_deploy_key` as the Actions secret `CV_DEPLOY_KEY`.
4. Delete both key files from your computer.

After you change the PDF, run the deploy workflow again (Actions, "Deploy to GitHub Pages",
"Run workflow").

To see the button locally, put a copy of the PDF at `private/cv.pdf`. Git ignores that folder.

## Preview locally

```bash
npm install
```

This needs Node.js 22 (see `.nvmrc`).

```bash
npm start
```

Then open <http://localhost:8080>. The page reloads when you save a file.
`npm run build` writes the finished site to `_site/`.

## Checks

```bash
npm run check
```

This runs every linter, builds the site, and validates the generated HTML. The same checks run on
every pull request, and a push to `main` deploys only if they pass.

| Script                | What it checks                                                               |
| --------------------- | ---------------------------------------------------------------------------- |
| `npm run lint:js`     | ESLint (every core and unicorn rule) on JavaScript, JSON, and YAML           |
| `npm run lint:css`    | Stylelint: standard config, property order, no `!important` or IDs           |
| `npm run lint:md`     | markdownlint on every Markdown file                                          |
| `npm run lint:format` | Prettier formatting (templates are covered by `lint:html` instead)           |
| `npm run lint:html`   | html-validate, including accessibility rules, on the built pages in `_site/` |
| `npm run fix`         | Fixes everything that can be fixed automatically                             |

CI also checks internal links and `#anchors` in the built site (lychee) and the workflow files
(actionlint).

A pre-commit hook, installed by `npm install`, lints and formats the files you stage. To skip it
once, run `SKIP_SIMPLE_GIT_HOOKS=1 git commit ...`.
