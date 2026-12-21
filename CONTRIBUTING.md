# Contributing to Krama

Thanks for helping. This guide applies to every public repository in the `kramahq` organisation. Krama is in early alpha, so expect things to move, and ask before you start on anything large.

## The repositories

| Repository | What it is for |
|---|---|
| [krama](https://github.com/kramahq/krama) | The platform: the engine, server, web app and command line. Discussions are open here |
| [krama-docs](https://github.com/kramahq/krama-docs) | Guides, reference and architecture decision records |
| [krama-packs](https://github.com/kramahq/krama-packs) | First-party packs and the reviewed agents. It has its own [CONTRIBUTING.md](https://github.com/kramahq/krama-packs/blob/main/CONTRIBUTING.md) for pack-specific rules |
| [.github](https://github.com/kramahq/.github) | The organisation's front page, community files, issue forms and shared workflows |

## Picking a task

- Look for issues labelled `good first issue` or `help wanted`.
- Comment on the issue to claim it before starting. If there is no activity for two weeks, it is free again.
- For anything larger than a small fix, open an issue (or an RFC, see [GOVERNANCE.md](GOVERNANCE.md)) before writing code.
- Questions are welcome in [Discussions](https://github.com/kramahq/krama/discussions).

## Set up

Krama needs **Node.js 24 or newer** and **pnpm**. The version of pnpm is set by `packageManager` in the repository's `package.json`; with Corepack enabled (`corepack enable`) the right one is used for you.

```
git clone https://github.com/<your-user>/krama.git
cd krama
pnpm install
```

## Development flow

1. Fork the repository and create a branch from `main` (`feat/short-name`, `fix/short-name`).
2. Make your change with tests. Keep the pull request focused on one thing.
3. Run the repository's checks. For `krama`: `pnpm build && pnpm test && pnpm lint`. `pnpm test` is the fast development run; the README of `krama` explains how to run the slow tests too.
4. Open a pull request using the template. The checks on a pull request build, lint and run the fast tests on Linux with Node 24. The full set (every operating system, the slow tests, Postgres) runs before a release.
5. A maintainer reviews. Address comments with new commits; we squash on merge.

## Commit messages: Conventional Commits

Use the form `type(scope): summary`, for example `feat(engine): cap revise loops`.
Types: `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `chore`.
Mark breaking changes with `!` and a `BREAKING CHANGE:` footer.

## Developer Certificate of Origin (DCO)

We do not use a CLA. Every commit must carry a sign-off certifying the [DCO](https://developercertificate.org/):

```
git commit -s -m "fix(sdk): retry on 503"
```

This adds `Signed-off-by: Your Name <you@example.com>` from your git `user.name` and `user.email`. A check blocks pull requests with unsigned commits. To fix a branch, run `git rebase --signoff main` and force-push it.

## Changesets

Packages that are published to npm are versioned with [changesets](https://github.com/changesets/changesets). If your change affects a published package, run `pnpm changeset`, say which packages changed and whether it is a patch, minor or major change, and commit the file it writes. `pnpm lint` checks this in `krama`. A change that touches no published package (docs, tests, tooling) needs none.

## Standards

- Code works on Windows, Linux and macOS. No bash scripts, native modules or hand-built paths.
- Add or update tests and docs with behaviour changes.
- Never commit secrets, credentials or private links.
- Documentation says only what is true of the code today. If a feature is planned, say so, or leave it out.

## Licence

Contributions are licensed under Apache-2.0, the licence of the repository you contribute to.

## Conduct and security

Be kind: see the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities privately, not in an issue: see [SECURITY.md](SECURITY.md).
