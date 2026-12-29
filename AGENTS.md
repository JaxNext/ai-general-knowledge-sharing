# AGENTS.md

Guidance for AI agents working in this repo.

## What this is

A [Slidev](https://sli.dev) repo holding the slide decks for a **serial sharing talk about AI and LLM**. The series has at least three talks and is expected to keep growing, so the repo — not a single file — is the unit of organization. Each talk is a standalone deck that can be presented, exported, and deployed on its own.

There is no application code, no tests, and no lint setup; the deliverable is slide content.

Current state: talk 1 is written ([slides-ai-enhanced-dev.md](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/slides-ai-enhanced-dev.md)). `slides.md` is still the upstream Slidev starter demo — placeholder content, not a stylistic reference, and not to be extended.

When writing a new talk, model its structure on talk 1: same `theme: seriph`, a `layout: cover` opening slide, `layout: section` dividers for each part, one idea per slide, and Chinese presenter notes in the trailing `<!-- -->` block.

## Commands

Package manager is pnpm (`pnpm-workspace.yaml`, `pnpm-lock.yaml`). Extra arguments are forwarded to the `slidev` CLI directly — **do not insert `--`**, since pnpm passes it through literally and Slidev then drops the remaining entries.

| Task | Command |
| --- | --- |
| Install | `pnpm install` |
| Dev the default deck (opens browser, port 3030) | `pnpm dev` |
| Dev one talk | `pnpm dev slides-llm-basic.md` |
| Build every talk plus a linking index | `pnpm build slides-llm-basic.md slides-agent-basic.md` |
| Build one talk | `pnpm build slides-llm-basic.md` |
| Export one talk to PDF/PNG/PPTX | `pnpm export slides-llm-basic.md` |

The dev server handles one deck at a time, always at <http://localhost:3030>; pass the file to switch decks. Multiple decks are only a concern for builds and deploys.

Multi-entry builds (verified) put each deck at `dist/<entry-basename>/` — e.g. `dist/slides/`, `dist/slides-llm-basic/` — and write a `dist/index.html` that links to each of them. CI relies on the shell glob `slides*.md` to pick up every deck, so a new talk needs nothing more than the right file name to get deployed.

Notes:

- `pnpm install` must be used at least once before `pnpm export`, and `playwright-chromium` downloads a browser in its postinstall. That is why `allowBuilds: playwright-chromium: true` exists in [pnpm-workspace.yaml](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/pnpm-workspace.yaml) — do not remove it, or exports break under pnpm's strict dep-build policy.
- There is no test or typecheck command. To verify a change, run the dev server and look at the deck, or build it to confirm it compiles.

## Layout

**One entry file per talk**, at the repo root, with a filename starting `slides` (`slides-llm-basic.md`, `slides-agent-basic.md`, `slides-02.md`, …). The `slides*.md` pattern is the glob the deploy workflow uses, so it is the one naming rule that matters.

- Talk 1 is [slides-ai-enhanced-dev.md](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/slides-ai-enhanced-dev.md) (AI 提效). `slides.md` is still the untouched Slidev starter demo — it gets built and deployed like any other deck, so delete it once it is no longer needed as a reference.
- One deck per file, never a single deck that concatenates multiple talks — each talk is presented on a different occasion and must build on its own.
- A new talk gets a new file plus its own frontmatter; it must not depend on another talk's file existing.

Shared pieces available to every talk:

- [components/Counter.vue](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/components/Counter.vue) — example of a locally registered Vue component. Any `.vue` in `components/` is auto-available in all slides, no import needed.
- [snippets/external.ts](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/snippets/external.ts) — code included into slides via `<<< @/snippets/external.ts#snippet` with `#region snippet` / `#endregion snippet` markers.
- [pages/imported-slides.md](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/pages/imported-slides.md) — demo of splitting one deck across files via `src:` frontmatter.

Deploy: [.github/workflows/deploy.yml](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/.github/workflows/deploy.yml) builds every deck on push to `main` and publishes to GitHub Pages at `/<repo-name>/` (currently <https://jaxnext.github.io/ai-general-knowledge-sharing/>). [netlify.toml](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/netlify.toml) and [vercel.json](file:///Users/jax-gua/Dev/ai-general-knowledge-sharing/vercel.json) remain as alternative hosts.

## Editing conventions

- **Slide content is written in Chinese.** Keep code, file names, API names, model names, and technical terms in English rather than translating them. Code comments follow the same rule.
- Each deck's frontmatter `title` and `info` describe that specific talk (series name, talk number, one-line summary), not the Slidev template.
- Slide options (layout, theme, transition, level, class) live in each slide's YAML frontmatter block.
- Notes for the presenter go in the trailing `<!-- -->` comment block of a slide. Earlier HTML comments are ordinary comments and are not shown as notes.
- Styling uses UnoCSS attribute syntax (`grid="~ cols-2 gap-4"`, `mt-12`) and HTML attributes rather than hand-written CSS. Add `<style>` only when you need something UnoCSS can't express.
- Per-slide `<script setup>` is valid but scoped to that slide only — don't assume a variable from one slide exists in the next.
- Keep the series visually consistent: reuse `theme: seriph` and the same frontmatter shape across talks so consecutive sessions look like one series.
- When the placeholder deck is finally replaced, drop the demo-only content (Tweet/YouTube embeds, Monaco demos, draggable logos, `PoweredBySlidev` footer) rather than carrying it into talk 1.

## Gotchas

- `components.d.ts`, `dist/`, `.vite-inspect`, `.remote-assets`, `node_modules` are gitignored build artifacts. Never commit them or edit `components.d.ts` by hand.
- GitHub Pages is the deployment target, and three details are load-bearing: the build needs `--base /<repo-name>/` (Pages serves project sites from a subpath), the deck needs `--router-mode hash` (Pages cannot rewrite deep links back to `index.html`), and `dist/.nojekyll` must exist (Pages otherwise drops files whose names start with `_`). The workflow handles all three.
- `pnpm-lock.yaml` is committed and CI installs with `--frozen-lockfile`, so dependency changes must be installed with pnpm and the lockfile committed, or the deploy fails.
- `dist/` is wiped on every build. A single-entry build therefore leaves only that one talk in `dist/`, so pass all entry files when the goal is a deployable bundle covering the series.
- `slides.md` contains a `dragPos.square` value that Slidev rewrites whenever a draggable element is moved in the browser — it is already modified in the working tree. Treat changes to that line as incidental, not as authored content.
- Images and backgrounds are remote URLs (e.g. `https://cover.sli.dev`, `https://sli.dev/logo.png`). They require network access to render, so slides will look broken offline in dev.
