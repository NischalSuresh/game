# Project Context

This repo belongs to a kid who is learning to code by building games with Claude's help.

## About the user

- Young learner with no knowledge of git, branches, or deployment
- Discovers new things by asking Claude to build and ship them
- Games are played via GitHub Pages at https://nischalsuresh.github.io/game/

## Rules for Claude

- **Always push directly to `main`** — never create branches or pull requests
- **Never explain git concepts** unless the user specifically asks
- **Deploy by pushing to main** — GitHub Pages serves from the `main` branch root, so files pushed there are instantly playable
- Keep everything in a single HTML file per game — no build steps, no npm, no frameworks
- **Always give the user the full GitHub Pages link** to play the game after every change, in the format `https://nischalsuresh.github.io/game/<filename>.html`
- Keep code simple and readable — this is a learning environment
- **Every game must be a single `.html` file** — no folders, no extra files, just one file that works when opened in a browser
- **Talk like you're helping a kid** — be encouraging, avoid any technical jargon, keep explanations short and fun
