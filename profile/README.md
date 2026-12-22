<div align="center">
  <img src="https://raw.githubusercontent.com/kramahq/krama/main/.github/assets/logo.svg" alt="Krama" width="72">

  <h1>Claude plans. Codex builds. You decide.</h1>

  <p>Krama is an open-source control plane that runs the coding agents you already use as one team.</p>

  <p>
    <a href="https://github.com/kramahq/krama#quick-start"><strong>Quick start</strong></a> ·
    <a href="https://github.com/kramahq/krama-docs/blob/main/docs/guides/getting-started.md">Docs</a> ·
    <a href="https://github.com/kramahq/krama-packs">Packs</a> ·
    <a href="https://github.com/kramahq/krama/discussions">Discussions</a>
  </p>

  <img src="https://raw.githubusercontent.com/kramahq/krama/main/.github/assets/live.webp" alt="The Live view of a run: the lead hands work to the developer while you watch" width="880">
</div>

Krama runs a team of coding agents (Claude Code, Codex, GitHub Copilot, OpenCode, Antigravity) on one piece of work. A team is a pack, a folder installed from git and pinned to a commit. Krama asks you when the team needs a decision, and keeps a record of what each agent did and what it cost.

The same team does work that is not code: the `deck` pack turns a spreadsheet and a brief into a board presentation, and asks you to approve the outline before the deck is built. The screen shows sample data.

> **Status: early alpha.** Krama runs from a checkout and the packs have not been run end to end against live agents yet. Licensed under Apache-2.0.

## Quick start

You need Node.js 24 or newer and pnpm, and the coding agent your pack uses, installed and signed in.

```
git clone https://github.com/kramahq/krama.git
git clone https://github.com/kramahq/krama-packs.git
cd krama
pnpm install && pnpm build
node apps/cli/dist/main.js serve --pack ../krama-packs/deck
```

Open the link it prints, then start a run from the web app or with `node apps/cli/dist/main.js run pack_deck --input "..." --watch`.

<!-- NPM-PLACEHOLDER: not published yet; remove this note at first release -->
Not on npm yet. Until the first release, run from a checkout. After the first release the server starts with `npx kramahq serve`.

## Repositories

| Repository | What it is for |
|---|---|
| [krama](https://github.com/kramahq/krama) | The platform: server, web app and command line |
| [krama-docs](https://github.com/kramahq/krama-docs) | Guides, reference and architecture decision records |
| [krama-packs](https://github.com/kramahq/krama-packs) | First-party packs and the reviewed agents |
| [.github](https://github.com/kramahq/.github) | This page, the contributing guide and the community files |

## Where to go next

- Read the [getting started guide](https://github.com/kramahq/krama-docs/blob/main/docs/guides/getting-started.md).
- Browse the [packs](https://github.com/kramahq/krama-packs#the-packs).
- Ask questions in [Discussions](https://github.com/kramahq/krama/discussions).
- Read the [contributing guide](https://github.com/kramahq/.github/blob/main/CONTRIBUTING.md) and pick a `good first issue`.
- Propose big changes through the [RFC process](https://github.com/kramahq/.github/blob/main/GOVERNANCE.md).
- Report vulnerabilities privately: [SECURITY.md](https://github.com/kramahq/.github/blob/main/SECURITY.md).
