# BaskyCLub docs

Start here. Keep these pages up to date when a feature, role or setup step changes.

| Page | For | What it covers |
|---|---|---|
| [project-overview.md](project-overview.md) | Everyone | What BaskyCLub is, who uses it, roles and what each can do, Phase 1 scope |
| [architecture.md](architecture.md) | Developers | Diagrams of the system, the code layers, and the main flows (login, posting, moderation, clubs, alerts…) |
| [features.md](features.md) | Testers, product, users | Every feature in the app and website today, by user type, plus a tester guide with test accounts and checks |
| [setup.md](setup.md) | Developers, testers | Running the project on a Mac or a Windows PC |
| [phase-d-checklist.md](phase-d-checklist.md) | Owners, developers | What is needed to go live (accounts, decisions, remaining work) |

Code-level details stay in each app's README: [apps/api](../apps/api/README.md), [apps/web](../apps/web/README.md),
[apps/mobile](../apps/mobile/README.md).

## Updating these docs

- New feature or screen → [features.md](features.md) (and the tester checks).
- New role or a change to who can do what → the roles table in [project-overview.md](project-overview.md).
- New flow, service, driver or app → [architecture.md](architecture.md).
- New tool, env variable or setup step → [setup.md](setup.md).
- Diagrams are [Mermaid](https://mermaid.js.org/) blocks; GitHub draws them. Edit the text, no image files to redo.
