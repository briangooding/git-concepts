# Git Field Guide

Learn Git and GitHub on Windows with every command explained piece by piece

## Live
https://briangooding.github.io/git-concepts/

## What it does
- **11 chapters:** how Git thinks, setup, starting a repository, the daily loop, history, branches, push and pull, pull requests, undoing mistakes, merge conflicts, and `.gitignore`
- **Progress:** marking a chapter done opens the next one, confirms it at the top of the page, and ticks it in the chapter list
- **Sandbox:** a simulated terminal in the browser, with live panels for your files, the staging area, your local commits and GitHub, plus a guided exercise
- **Cheat sheet** and a searchable **glossary**
- **Light/dark switch:** light by default, and your choice is remembered
- **Installable and works offline**

Audience: Windows 10 and 11 users only. All instructions assume Git for Windows, with commands typed into Git Bash.

## How to use
Open the Live link. To install it, use "Add to Home Screen" on a phone, or the install icon in the address bar of desktop Chrome or Edge.

## Run locally
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000. Opening `index.html` directly also works, but offline mode only runs when the page is served over http(s).

## How it's built
No build step and no dependencies.

```
index.html             page structure and all lesson content
css/styles.css         styles (light and dark themes)
js/app.js              navigation, glossary popovers, progress tracking
js/sandbox.js          the simulated Git used in the Sandbox chapter
sw.js                  service worker for offline use
manifest.webmanifest   app name and icons for installing
```

## Deploy
GitHub Pages serves the `main` branch (**Settings → Pages → Deploy from a branch → main, / (root)**). Every push to `main` updates the live site within a minute or two.
