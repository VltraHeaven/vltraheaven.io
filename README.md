# vltraheaven.io

Website https://vltraheaven.io

[![Netlify Status](https://api.netlify.com/api/v1/badges/750f726c-47e5-43c0-a345-c431b0ebc92f/deploy-status)](https://app.netlify.com/sites/lucid-kirch-577ff5/deploys)

## What this is

**vltraheaven.io** is a personal portfolio and technical blog for **Julio A. Hawthorne**, a *Cloud Native Application Engineer and Open-Source Software Enthusiast*. Most of the content is about DevOps, Linux and Kubernetes: CKA/CKAD/CKS exam notes, container runtimes, Kata Containers, deploying with Rancher/RKE2, plus gaming on Linux. The site is fully static, with no backend, database or application server. The one dynamic feature, the contact form, is handled by **Netlify Forms**.

## Tech stack

**1. Hugo (static site generator)**
- Written in **Go**. Netlify builds with Hugo **0.109.0** (`HUGO_VERSION` in `netlify.toml`).
- You need the **extended** edition of Hugo, because the theme compiles Sass with Hugo's `toCSS`.
- Content is written in **Markdown** with **TOML front matter** (`+++` blocks) under `content/en/`.
- The theme comes in through **Hugo Modules**: `config.toml` has a `[module]` import for `github.com/negrel/hugo-theme-pico`, and the module is **vendored into `_vendor/`** by `hugo mod vendor`, pinned at commit `94d6b5cd2308` (Dec 25, 2022) in `go.mod` and `_vendor/modules.txt`.
- `config.toml` also still sets `theme = ['pico']`, and `.gitmodules` maps `themes/pico` to a git submodule pinned to the same commit. Locally the submodule is **not initialized** (`git submodule status` shows a `-` prefix and `themes/pico` is an empty folder). The module import in `_vendor/` is what actually supplies the theme. See [Known leftovers](#known-leftovers) before removing the submodule.

**2. Theme: [`hugo-theme-pico`](https://github.com/negrel/hugo-theme-pico) (by Alexandre Negrel, MIT)**
- Described by its author as "an elegant theme inspired by Medium & The New York Times", and styled with **Tailwind CSS**. It is not related to the Pico.css framework.
- Layouts: `baseof.html`, `index.html`, `_default/single.html` and `list.html`, `blog/single.html` and `list.html`, `taxonomy/list.html` and `404.html`. Partials cover head metadata, Open Graph, Twitter cards, the header, the footer, cards and contact icons.
- **Widget-based homepage**: `layouts/index.html` loops over the pages in `content/en/home/` and renders each one with `partials/widgets/<widget>.html`. Available widgets are `hero`, `bars`, `timeline`, `pages`, `contact_form` and `blank`.
- **CSS pipeline** (`partials/head/css.html`): `assets/sass/styles.sass` → Hugo `toCSS` (Sass) → `postCSS`, using the theme's `assets/config/postcss.config.js` (`postcss-import`, `tailwindcss`, `autoprefixer`). Production builds also minify, fingerprint and add SRI hashes.
- **Syntax highlighting** uses Hugo's built-in highlighter, **Chroma**, configured under `[markup.highlight]`. Because `noClasses = false`, Chroma outputs CSS classes, and the theme's `assets/css/syntax.css` styles them on `blog`-type pages. Prism.js is not used.
- **Dark mode**: `darkMode` isn't set in `config.toml`, so the theme's `assets/js/dark-mode.js` follows the visitor's OS preference (`prefers-color-scheme`), or `localStorage.theme` if that's set. The theme has no toggle button. Setting `darkMode = 'always'` would force dark mode on.
- i18n strings ship for en/es/fr/it. The site itself is configured for **English only**.
- The favicon is the theme's `static/favicon.ico`, because `params.favicon` isn't set.

**3. Node.js tooling**
- Hugo runs the `postcss` CLI as an external tool, so Node.js is needed at build time (Netlify uses `NODE_VERSION = 18`).
- The root `package.json` lists `postcss`, `postcss-cli`, `postcss-import` and `yarn`. It does **not** list `tailwindcss` or `autoprefixer`. Those are loaded by the theme's PostCSS config, which resolves them from the theme's own `_vendor/github.com/negrel/hugo-theme-pico/node_modules/`.
- **Both `node_modules/` folders (root and theme) are committed to the repo.** `package-lock.json` (npm) and `yarn.lock` are both present too.
- This layer exists only to process stylesheets. There is no JavaScript application.

**4. Go**
- `go.mod` (`module github.com/vltraheaven/vltraheaven.io`, `go 1.18`) and `go.sum` exist because Hugo Modules uses Go modules to resolve the theme. There is no Go source code in the repo. Because the module is vendored, Go is only needed to run `hugo mod` commands (Netlify sets `GO_VERSION = 1.18`).

**5. Hosting: Netlify**
- `netlify.toml` sets the build command `hugo --gc --minify` and publishes `public/`.
- Build contexts:

| Context | Command / settings |
|---|---|
| `production` | `hugo --gc --minify`, `HUGO_ENV=production`, `HUGO_ENABLEGITINFO=true` |
| `deploy-preview` (pull requests) | `hugo --gc --minify --buildFuture -b $DEPLOY_PRIME_URL`, so future-dated posts appear in previews |
| `branch-deploy` | `hugo --gc --minify -b $DEPLOY_PRIME_URL` |
| `split1` | `hugo --gc --minify --enableGitInfo`, `HUGO_ENV=production` (split-testing branch) |
| `next` | sets `HUGO_ENABLEGITINFO=true` only |

- Every context pins `HUGO_VERSION=0.109.0`, `GO_VERSION=1.18` and `NODE_VERSION=18`, except `next`, which only sets `HUGO_ENABLEGITINFO`.
- **Netlify Forms**: `content/en/home/contact.md` sets `netlify = true`, so the contact form is rendered with `data-netlify="true"` and Netlify collects the submissions. There are no serverless functions.
- The custom domain is configured in Netlify, not in this repo.

## Repository layout

| Path | Purpose |
|---|---|
| `content/en/home/` | Homepage sections, one widget per file, ordered by `weight`: `hero.md` (name, tagline, headshot, "Know more" / "Contact me" buttons), `skills.md` (`bars`), `experience.md` (`timeline`), `posts.md` (`pages`, latest 3 blog posts) and `contact.md` (`contact_form`, Netlify Forms plus an email button). `index.md` makes the bundle headless. |
| `content/en/blog/` | Blog posts: CKS exam notes, Kubernetes (CKA/CKAD) exam notes, "Cloud Supremacy, Pt. 1" (Hugo on Kubernetes with RKE2/Rancher), Kata Containers, Game of Pods (KodeKloud's gamified Kubernetes challenges), AppImage/Flatpak/Snap, PC gaming on Linux, Awesome DevOps, and a "What a year..." 2020 retrospective. `_index.md` sets the blog list title. |
| `content/en/about/` | About page (`/about`, the hero's "Know more" link). |
| `static/` | Files copied to the site as-is: `img/` (post banners, Kubernetes diagrams, headshot, a CIS benchmark PDF) and `icons/` (skill-bar icons). Also contains unused leftovers from the old theme; see below. |
| `resources/_gen/` | Hugo's generated-resource cache (compiled Sass). Generated by the build, but committed. |
| `_vendor/` | Vendored `hugo-theme-pico` module (layouts, assets, i18n, its `node_modules/`). Don't edit by hand. |
| `node_modules/` | Committed Node dependencies for the PostCSS CLI. |
| `themes/pico` | Uninitialized git submodule (empty folder locally). |
| `archetypes/` | `default.md` (YAML front matter: title/date/draft) is what `hugo new blog/<name>.md` uses. `posts.md` is a leftover from the old theme. |
| `config.toml` | Main Hugo config: base URL, theme module import, `goldmark` `unsafe = true` (raw HTML allowed in Markdown), contact email, menu (Home / Blog / Contact → `/#contact`), Chroma highlighting, taxonomies (categories/tags), English language settings. |
| `config.toml.bak` | Config from the **previous `terminal` theme**. Not a backup of the current config. |
| `netlify.toml` | Netlify build and deploy config. |
| `go.mod`, `go.sum` | Hugo Modules dependency pin for the theme. |
| `package.json`, `package-lock.json`, `yarn.lock` | Node dependencies for PostCSS. |

## How it all fits together

```
Markdown + TOML front matter (content/en/)
        │
        ▼
   HUGO extended (v0.109.0) ◄── theme layouts/assets via Hugo Modules
        │                       (hugo-theme-pico, vendored in _vendor/)
        ├── Sass (toCSS) → PostCSS (postcss-import, Tailwind, autoprefixer) → minified, fingerprinted CSS
        ├── Chroma                                                          → highlighted code blocks
        ├── dark-mode.js                                                    → follows the OS colour scheme
        ▼
   public/  (static HTML/CSS/JS/images)
        │
        ▼
   Netlify (hugo --gc --minify) → https://vltraheaven.io
        └── Netlify Forms handles contact form submissions
```

## Local development

Requirements: **Hugo extended 0.109.0** (to match Netlify), **Node.js 18**, and **Go 1.18+** only if you want to update the theme module.

```sh
# Node dependencies are committed. Reinstall only if needed:
npm install

# Dev server with drafts, at http://localhost:1313
hugo server -D

# Production build into public/ (same command Netlify runs)
hugo --gc --minify

# New blog post (uses archetypes/default.md; switch the front matter to TOML to match the other posts)
hugo new blog/my-post.md
```

To update the theme: `hugo mod get -u github.com/negrel/hugo-theme-pico`, then `hugo mod vendor` to refresh `_vendor/`.

Blog posts use these front matter fields: `title`, `date`, `author`, `banner` (card/cover image under `static/`), `description`, `tags`, `keywords`, and optionally `subtitle`.

## Known leftovers

The site moved from `hello-friend` to `terminal` and then to `pico`. These files are left over from earlier themes and nothing in the current build references them:

- `static/assets/` (`prism.js`, `main.js`, `blue/green/pink/red.css`, two `.woff` fonts), `static/style.css` (CRT-effect overrides) and `static/fonts/topazplus500.ttf`.
- `static/img/favicon.ico` and `static/img/favicon/*.png`. The live favicon is the theme's.
- `config.toml.bak` and `archetypes/posts.md` (`terminal` theme settings and front matter).
- `.gitignore` entries for `themes/terminal/` and `content/posts/...`.
- The `themes/pico` submodule. If you remove it, also delete the `theme = ['pico']` line in `config.toml` (keep the `[module]` import). If that line stays, Hugo looks for `themes/pico`, can't find it and the build fails. Netlify clones submodules by default, so on Netlify the theme may currently be loaded twice (same commit).

## In short

A **static, Git-based, Hugo-powered personal site** for a cloud-native/DevOps engineer. Content is Markdown, the Pico theme (pulled in through Hugo Modules and vendored) provides the layouts and widget homepage, Sass + PostCSS + Tailwind build the styles, and Netlify handles continuous deployment, PR previews and contact form submissions. There's no application code, backend or runtime service. The site compiles to plain HTML/CSS/JS.
