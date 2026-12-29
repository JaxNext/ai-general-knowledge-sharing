# AI & LLM Sharing Series

Slide decks for a serial sharing talk about AI and LLM, built with [Slidev](https://sli.dev).

The series has at least three talks. Each talk is a standalone deck, so they can be presented, exported, and deployed independently.

## Talks

| # | Deck | Topic |
| --- | --- | --- |
| 1 | `slides-01.md` | TBD — currently the Slidev starter demo in `slides.md` |

Add a row as each talk is written.

## Getting started

Requires pnpm.

```bash
pnpm install
pnpm dev
```

Then open <http://localhost:3030>. Edit the deck and the slides reload instantly.

## Commands

```bash
pnpm dev                          # dev the default deck (slides.md)
pnpm dev slides-02.md             # dev one talk
pnpm build slides-01.md slides-02.md   # build all talks + index into dist/
pnpm build slides-02.md           # build one talk
pnpm export slides-02.md          # export to PDF / PNG / PPTX
```

Extra arguments go straight to the `slidev` CLI, so pass entry files without `--`.

A multi-entry build writes each deck to `dist/<name>/` (`dist/slides/`, `dist/slides-02/`) plus a `dist/index.html` that links to all of them.

## Adding a new talk

1. Create the next numbered entry at the repo root: `slides-02.md`, `slides-03.md`, …
2. Give it its own frontmatter — `title`, `info`, and keep `theme: seriph` so the series stays visually consistent.
3. Write the slides in Chinese; keep code, API names, and model names in English.
4. Add it to the table above and to the `build` command used for deployment.

Shared Vue components live in `components/` and are auto-available in every deck. Reusable code blocks live in `snippets/` and are pulled in with `<<< @/snippets/external.ts#snippet`.

## Deployment

The slides are published to GitHub Pages by [.github/workflows/deploy.yml](./.github/workflows/deploy.yml):

**<https://jaxnext.github.io/ai-general-knowledge-sharing/>**

Every push to `main` rebuilds all decks, so a talk is live as soon as its commit lands. You can also trigger a deploy manually from the Actions tab.

First-time setup, once in the repo settings:

1. Settings → Pages → **Source: GitHub Actions**.
2. Make sure `pnpm-lock.yaml` is committed — CI installs with `--frozen-lockfile`.

The workflow builds with `--base /ai-general-knowledge-sharing/` and `--router-mode hash`. The base path has to match the repository name, and the hash router is what keeps slide URLs working on Pages, which has no server-side routing.

`netlify.toml` and `vercel.json` are left in place as alternative hosts.

## Project conventions

See [AGENTS.md](./AGENTS.md) for the full set of repo conventions and gotchas.
