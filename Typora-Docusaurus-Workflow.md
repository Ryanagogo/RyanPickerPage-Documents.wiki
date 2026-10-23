# Typora ⇄ Docusaurus Workflow

The docs are written in **Typora** but built by **Docusaurus**, and the two read Markdown
differently. A converter in this repo flips a doc between the two formats. This page is the
"I forgot how this works" refresher.

## TL;DR — the editing loop

1. **Convert to Typora** before opening the doc: `/ctt <doc>` (e.g. `/ctt editor basics`).
2. **Edit in Typora.** Pasting an image? Move the image file into
   `static/img/quick-start/<page-slug>/` and let Typora update the path.
3. **Convert back to Docusaurus** when done: `/ctd <doc>`.
4. **Fix anything reported as `needs-review`.** Those lines were left alone on purpose (see
   [Gotchas](#gotchas)).
5. **Check it:** `/view-local-docs` to preview at `http://localhost:3000`, and/or
   `npm run build`, which is the check that really counts.
6. **Publish:** press **Shift+Tab** to enter Plan Mode, then run `/publish-docs`.

Doing several docs, or don't remember which ones you touched? Use `all`: `/ctt all` …
`/ctd all`.

## Skills cheat-sheet

| Skill | What it does | Arguments | When |
|---|---|---|---|
| `/convert-to-typora` · **`/ctt`** | Docusaurus MDX → Typora Markdown | doc name(s), loose names (`editor basics`), or `all` / nothing | Before editing in Typora |
| `/convert-to-docusaurus` · **`/ctd`** | Typora Markdown → Docusaurus MDX | same | After editing in Typora |
| `/view-local-docs` | Starts the dev server (or finds the one already running) | — | Previewing while you edit |
| `/publish-docs` | Pre-flight checks → fix/convert → commit `docs/` + `sidebars.js` + `static/img/` to `main` → push → watch the Pages deploy | — | Shipping. **Plan Mode required** (a hook blocks it otherwise) |

The convert skills never commit. They show a `git diff --stat` and list anything that
needs review.

### The scripts underneath (if you want to run them directly)

```bash
node .claude/scripts/convert-md.mjs --to typora docs/quick-start-editor-basics.md
node .claude/scripts/convert-md.mjs --to docusaurus --all
node .claude/scripts/convert-md.mjs --to docusaurus --all --check   # report only, no writes
node .claude/scripts/convert-md.mjs --selftest                      # sanity-check the converter
node .claude/scripts/check-docs.mjs                                 # fast pre-publish check
```

`check-docs.mjs` reports sidebar ids with no matching file (breaks the build), docs that
aren't clean Docusaurus MDX, and docs missing from `sidebars.js`.

## What the converter changes

| | Typora form | Docusaurus form |
|---|---|---|
| Import line | *(none)* | `import useBaseUrl from '@docusaurus/useBaseUrl';` |
| Image `src` | `src="../static/img/…"` | `src={useBaseUrl('/img/…')}` |
| Image `style` | `style="margin-left: 0"` | `style={{marginLeft: 0}}` |
| Callouts | `> [!NOTE]` `[!TIP]` `[!IMPORTANT]` `[!WARNING]` `[!CAUTION]` | `:::note` `:::tip` `:::info` `:::warning` `:::danger` |
| `{ }` and stray `<` in prose | plain | escaped for MDX |

Things it **never touches**: YAML frontmatter, fenced code blocks, inline `` `code` ``. A
leading BOM (Typora writes one) stays at the start of the file.

Both directions are **idempotent**, so running `/ctd` on a doc that's already Docusaurus does
nothing. If you're not sure what state a doc is in, just run the conversion again.

## Images from Typora

- When you paste an image, Typora drops it in its own paste-cache folder. **Move the file**
  into `static/img/quick-start/<page-slug>/<name>.png`.
- Typora then writes an **absolute** path (`C:\docusaurus\…\static\img\…`). `/ctd` handles
  that: it rewrites the path to `useBaseUrl('/img/…')` and sets `alt` to the file name.
- If the path still points to Typora's paste cache (not under `static/img/`), `/ctd` reports
  it as `needs-review` and leaves it alone. Move the file and run `/ctd` again.
- Keep each `<img>` on **one line** (the converter joins multi-line tags onto one line anyway).

## Adding a new page

1. Create `docs/<id>.md`.
2. **Add `<id>` to `sidebars.js`.** The sidebar is maintained by hand. A page that isn't
   listed won't show up in the nav, and `check-docs.mjs` warns about it.
3. Internal links are relative with no extension: `[text](./getting-started)`. A broken
   link fails `npm run build`.

## Gotchas

- **`needs-review` = left unchanged, fix by hand.** It comes up for:
  - titled admonitions (`:::note My title`)
  - nested admonitions
  - callouts containing a code block
  - unterminated callouts or `<img>` tags
  - an image `src` the converter can't parse
  - image paths outside `static/img/`
- **Don't `git checkout` to undo a doc** that shows as `A` / `AM` in `git status`. The staged
  copy is empty, so checking it out wipes your real content. Copy the file somewhere first.
- Typora saves files as **UTF-8 with BOM + CRLF**. That's expected, so leave it as is.
- Only `/publish-docs` commits and pushes. Pushing to `main` is what deploys the site.

## Full reference

The repo's `CLAUDE.md` (sections *Typora ⇄ Docusaurus conversion*, *Images*, *Publishing*)
and `.claude/commands/convert-to-*.md`.

See also: [View the Docs Locally](View-the-Docs-Locally).
