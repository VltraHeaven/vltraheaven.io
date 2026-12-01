# vltraheaven.io

Personal blog of **Julio A. Hawthorne**, built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme.

## Stack

- **Hugo** (any recent version; PaperMod requires ≥ 0.158.0 — Netlify is pinned to 0.171.0 in `netlify.toml`)
- **PaperMod** — installed as a git submodule in `themes/PaperMod`
- No build tooling: PaperMod ships pre-built assets, so there is no Node.js, Sass, or Go-modules pipeline

## Layout

| Path | Purpose |
| --- | --- |
| `config.toml` | Site config: PaperMod params, navigation, taxonomies, English language settings |
| `content/en/` | All content (English) |
| `content/en/blog/` | Blog posts |
| `content/en/about.md` | About page (background, experience, skills, contact) |
| `static/img/`, `static/icons/` | Images referenced from posts and the About page |
| `archetypes/default.md` | Template used by `hugo new` |
| `themes/PaperMod` | The theme (git submodule — do not edit) |

## Local development

```bash
hugo server -D -E
```

View at <http://localhost:1313>.

Production build (what Netlify runs):

```bash
hugo --gc --minify
```

## Content notes

- Cover images are declared in frontmatter with PaperMod's `cover` table, e.g.:

  ```toml
  [cover]
  image = "/img/cks.jpg"
  ```

- Image paths in Markdown bodies are site-root absolute (`/img/...`) so they resolve from any post URL.
- `markup.goldmark.renderer.unsafe = true` is required: existing posts contain raw HTML.

## Updating the theme

```bash
git submodule update --remote themes/PaperMod
```

## Deployment

[Netlify](https://www.netlify.com/) builds from `netlify.toml` and publishes the `public/` directory.
