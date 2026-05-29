# Project

This is a YouTube video course tutorial that teaches developers how to build a second-brain system for managing their projects. The system is built with Obsidian and Visual Studio Code, enhanced by AI tools, so developers can capture, organise, and act on project knowledge without leaving their coding environment.

## Tech Stack

| Layer | Tool |
|---|---|
| Note vault | Obsidian (local Markdown files) |
| Editor | Visual Studio Code |
| AI assistant | GitHub Copilot (Claude-powered) |
| Web app (demo) | Next.js |
| Deployment | Runs locally; course output published |

## Current State

> Update this section every time you return after a break. Thirty seconds here saves five minutes of re-orientation.

**Last updated:** 2026-05-14

### Working
- Vault folder structure is in place (inbox, daily, specs, decisions, bugs, retro)
- CLAUDE.md complete — AI context is ready

### Broken / Blocked
- **[BUG]** Partial fill edge case in risk manager — exposure doubles on back-to-back partial fills (`bugs/partial-fill-issue.md`)
- **[BUG]** Order placement times out under high load — `GatewayTimeoutError` fires too early (`bugs/order-timeout-error.md`)

### Focus right now
- Slippage tolerance spec is in-progress (`specs/slippage-tolerance-config.md`) — acceptance criteria drafted, implementation not started

## Key Decisions Made

These are settled. Do not reopen them without a good reason.

- **Language:** TypeScript only — no plain JavaScript files
- **Framework:** Next.js 16 (App Router)
- **Styling:** Tailwind CSS v4
- **Package manager:** pnpm
- **Note vault:** Obsidian with plain Markdown — no proprietary plugins that break portability
- **AI tooling:** GitHub Copilot (Claude) inside VS Code — not a standalone chat tool

## File Map

```
project/
├── .obsidian-vault/          # Obsidian knowledge base (this folder)
│   ├── CLAUDE.md             # ← you are here; AI context file
│   ├── 00-inbox.md           # Unprocessed notes and quick captures
│   ├── daily/                # Daily notes — one file per session
│   ├── specs/                # Feature specs before coding starts
│   ├── decisions/            # Architectural decisions (ADRs)
│   ├── bugs/                 # Bug reports and investigation notes
│   └── retro/                # Retrospectives and lessons learned
└── app/                      # Next.js 16 web app (to be scaffolded)
    ├── app/                  # App Router pages and layouts
    ├── components/           # Shared UI components
    ├── lib/                  # Utilities and helpers
    └── public/               # Static assets
```

## Do Not

**Stop. Read the linked decision record before suggesting any change in these areas.**

- **Do not switch the package manager.** pnpm was chosen deliberately. Read `decisions/` before touching `package.json` scripts or lockfiles.
- **Do not convert to the Pages Router.** App Router is the foundation of the course structure. This is not negotiable.
- **Do not add a CSS-in-JS library.** Tailwind v4 is the only styling layer. No `styled-components`, no `emotion`, no `css modules` alongside Tailwind.
- **Do not add plain `.js` or `.jsx` files.** TypeScript only `.ts` or `.tsx`. If a library ships without types, add a `d.ts` shim — do not downgrade the file.
- **Do not install Obsidian plugins that store data in a proprietary format.** Notes must remain portable plain Markdown.
- **Do not refactor a file just because it looks like it could be cleaner.** Only touch code that is directly related to the current task.
