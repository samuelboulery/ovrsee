<div align="center">
  <img src="./build/icon.svg" alt="" width="88" height="88">

  # Ovrsee

  **A desktop app to pick a Claude Code project back up where you left it.**

  English · [Français](./README.fr.md)
</div>

![Overview tab: project counters, repository health, branches and the integrated terminal](./docs/screenshots/apercu.webp)

> **Status: finished experiment.** I built Ovrsee between August and October 2026 and
> used it on my own projects. I no longer use it day to day, so it is not maintained.
> The code stays here as a record of the idea.

## The problem

When you build with an AI agent, the reasoning lives in a conversation that disappears.
Come back three weeks later and nothing tells you how the app works, what was left to do,
or why a choice was made.

Ovrsee records that context while the work happens, then shows it in one place.

## How it works

1. **You approve a plan in Claude Code.** A hook saves it as a markdown file.
2. **You commit.** A git hook links the commit to its plan, then a crawler opens the app
   and takes a dated screenshot of each page.
3. **You come back later.** The app shows the pages, the history and the open tickets.
   Claude Code reads the same data through an MCP server.

Everything is stored in the observed repository, under `ovrsee/`, as markdown, JSON and
images. The app is only a view: delete it and nothing is lost.

## What it looks like

| | |
|---|---|
| ![Product tab](./docs/screenshots/produit.webp) **Product.** A map of the app's pages, with their screenshots over time. | ![History tab](./docs/screenshots/historique.webp) **History.** Each plan, with the commits and tickets behind it. |
| ![Board tab](./docs/screenshots/tableau.webp) **Board.** One markdown file per ticket, readable by the agent too. | ![Navigator tab](./docs/screenshots/navigateur.webp) **Navigator.** Pick an element in the running app and send a comment to Claude. |
| ![Data tab](./docs/screenshots/donnees.webp) **Data.** Tables and where they are used, read from Graphify. | ![Stack tab](./docs/screenshots/stack.webp) **Stack.** Each dependency, and why it is there. |

## Design choices

- **Read first.** Ovrsee does not run the observed project's code on its own. Starting its
  dev server requires an explicit approval, stored outside the repository.
- **Files, not a database.** The data stays readable and versioned without the app.
- **Dated screenshots, not live documentation.** An old picture with a date is honest.
  An outdated description is not.
- **Few dependencies.** Five in production, and tests run on Node's built-in runner.

The original design document, in French, covers the alternatives I ruled out:
[`docs/cadrage.md`](./docs/cadrage.md).

## Stack

Electron, React, TypeScript and Vite for the app. Plain Node for the hooks, the crawler
(Playwright) and the MCP server. xterm.js and node-pty for the terminal.

| Folder | Role |
|---|---|
| `app/` | React interface |
| `electron/` | Main process, menu bar, terminal |
| `server/` | Data routes shared by the browser, Electron and the MCP server |
| `hooks/` | Plan capture, commit linking, tickets, command line |
| `crawl/` | Page discovery and screenshots |
| `mcp/` | MCP server for Claude Code |
| `skills/` | The two Claude Code skills the app can install |
| `site/` | Landing page, [ovrsee.app](https://ovrsee.app/) |

## Run it

Requires Node 22 or later, pnpm, and Google Chrome for the crawler. Developed on macOS.

```bash
pnpm install
pnpm electron
```

The app opens empty and asks you to pick a repository. Equipping one adds an `ovrsee/`
folder and git hooks to it, and registers hooks in `~/.claude/settings.json`.

```bash
pnpm test
```

## License

[MIT](./LICENSE)
