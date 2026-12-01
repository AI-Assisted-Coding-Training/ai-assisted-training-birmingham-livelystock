# AGENTS.md

## Project

Planning Poker — a web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

- **Frontend** — this repository. A static web application, deployed to GitHub Pages.
- **Backend** — an existing service, maintained separately. Do not change it. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md), which is the source of truth for the integration.
- **Scope** — features, UI and behaviour are defined in the project backlog. Epics, stories and acceptance criteria are the source of truth for what the application does.

## Project structure

| Path | Contents |
|---|---|
| `docs/` | Project documentation, including the [API contract](docs/api-contract.md) |
| `.agents/skills/` | Agent skills |
| `AGENTS.md` | Instructions for AI agents working in this repository |

## Deployment

The application is built as a static site and deployed to GitHub Pages.

## How we work

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
