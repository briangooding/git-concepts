# CLAUDE.md

## Owner preferences

- **Don't use Claude-hosted resources when the work can live somewhere else.** Don't publish Claude Artifacts, Claude Docs or other claude.ai-hosted pages for this project. Host web apps on GitHub Pages and keep files in this repository.
- Keep each project in its own repository. Don't put unrelated work in another project's repo.

## Project

Git Field Guide: a static web app for learning Git and GitHub, with step-by-step lessons, a clickable glossary and a simulated Git terminal (the "Sandbox").

- **Audience: Windows users only.** Explain everything for Windows 10/11 with Git for Windows, and use Git Bash as the terminal so commands like `ls`, `pwd` and `echo "text" > file` work as shown. Don't add Mac or Linux instructions. Use Windows paths and UI (File Explorer, Credential Manager, winget in PowerShell).
- Live site: https://briangooding.github.io/git-concepts/
- Hosting: GitHub Pages, deployed from a branch (`main`, `/ (root)`). Every push to `main` goes live in a minute or two. No Actions workflow is needed. Don't add one, because it would compete with the branch deploy.
- No build step and no dependencies. Plain HTML, CSS and JS.

### Files

- `index.html`: page structure and all lesson content. Each chapter is a `<section class="ch" id="ch-<name>">`. Glossary terms in the text are `<button class="t" data-t="<key>">`.
- `css/styles.css`: styles. Colors are tokens on `:root`, redefined for dark mode under `:root[data-theme="dark"]`. Light is the default; the switch saves the choice in localStorage.
- `js/app.js`: navigation (hash routing), glossary data (`G`), cheat sheet data (`CHEAT`), popovers, progress tracking (localStorage), service-worker registration.
- `js/sandbox.js`: the simulated Git (state object `st`, one function per git subcommand), the panel rendering and the guided exercise (`TASKS`).
- `sw.js`: offline cache. **Bump `VERSION` whenever you change cached files.**
- `manifest.webmanifest`, `icons/`: what the browser needs to install it as an app.

### Testing

Serve the site locally (`python3 -m http.server 8000`) and check it in a browser. A service worker only runs when the page is served over http(s), not from `file://`.

## Repo blurb (all repos)

Every repo gets a one-line GitHub description (the "About" text) in the style of quiet-water-finder:
*"Find public land beside ponds, streams and springs in the US, ranked for photographing aquatic insects"*.

- Start with a verb (Find, Track, Build, Turn...), then say what it does, then for whom or for what.
- One sentence, plain words, under about 120 characters, no trailing period, no repo name, no marketing fluff.
- The README's one-sentence line under the title is the same text, so the two never drift apart.
- When creating or changing a repo or app, write the blurb first, put it in the README, and tell the user
  the exact text to paste into the repo's About box (Claude's GitHub access cannot edit repo settings).

## README standard (all repos)

Every README in every repo uses these headings, in this order. A section that doesn't apply says `N/A`
(with a short reason if useful); never delete a heading. Use "Live" (not "Open") for any label that
links to a published page.

```
# <Name>
<One-sentence blurb, same text as the GitHub description (see "Repo blurb"): verb first, what it does, who or what it's for.>
## Live            <- the published URL, or "N/A: <why>"
## What it does    <- short bullets; for multi-project repos a table: Project | What it is | Live | Folder
## How to use
## Run locally     <- exact command, or "N/A"
## How it's built
## Deploy          <- e.g. GitHub Pages from `main`, or the Actions build
```

Every app folder gets its own README in this format. Put this same rule in each repo's `CLAUDE.md`.
