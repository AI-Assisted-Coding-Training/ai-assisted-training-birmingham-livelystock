# Planning Poker

A web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

## Overview

- **Frontend** — this repository. A static web application, deployed to GitHub Pages.
- **Backend** — an existing service, maintained separately. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md).
- **Scope** — features, UI and behaviour are defined in the project backlog. Epics, stories and acceptance criteria are the source of truth for what the application does.

## Prerequisites

- Latest [VS Code](https://code.visualstudio.com/)
- GitHub Copilot licence and the GitHub Copilot Chat extension installed in VS Code
- Any modern web browser

Preflight check: Copilot Chat must reply to `Hello`.

## Getting started

1. Clone the repository.
2. Open it in VS Code.
3. Open Copilot Chat and start working with the agent.

## Running locally and testing

1. From the repository root, run `python3 -m http.server 8000`.
2. Open <http://localhost:8000/> for the app.
3. Open <http://localhost:8000/tests/core-tests.html> to run the unit tests. The page loads the core logic from `index.html` and shows pass or fail for each test.

To try a reveal, create a room and open its share link in another browser tab. After voting, select **Reveal votes** as the session leader. Both tabs show the same sorted values without voter names; the separate roster marks anyone who did not vote. Anonymity is display-only: the backend sends the associated voter IDs after reveal.

After discussion, select **Reveal names** in one tab. That tab shows each name next to its vote; the other tab stays anonymous until you select **Reveal names** there too.

Once someone has voted or the results are showing, the session leader can select **Start new round**. Both tabs should clear their votes and return to card picking. The next set of results starts anonymous in both tabs.

## Project structure

| Path | Contents |
|---|---|
| `docs/` | Project documentation, including the [API contract](docs/api-contract.md) |
| `tests/` | Browser-based unit tests for the app's core logic |
| `.agents/skills/` | Agent skills |
| `AGENTS.md` | Instructions for AI agents working in this repository |

## Deployment

The application is built as a static site and deployed to GitHub Pages by [`deploy-pages.yml`](.github/workflows/deploy-pages.yml).

- Every push to `main` (or a manual **Run workflow**) publishes the root `index.html`.
- One-off setup: in **Settings → Pages**, set **Source** to **GitHub Actions**.
- Each run ends with a summary containing the live site URL.

## How we work

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
