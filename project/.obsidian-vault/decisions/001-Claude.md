---
title: Adopt CLAUDE.md as the AI context file for the project
date: 2026-05-29
status: accepted
---

# ADR 001: Adopt CLAUDE.md as the AI context file for the project

## Context

When GitHub Copilot (Claude) is invoked inside VS Code it has no automatic knowledge of project conventions, settled decisions, or off-limits areas. Without a machine-readable briefing file every new conversation starts cold, forcing the developer to re-explain context or risk the AI suggesting changes that contradict already-settled choices (e.g. switching from pnpm to npm, or adding CSS-in-JS on top of Tailwind).

The project is also a tutorial course, so the AI's behaviour needs to be predictable and demonstrable on camera.

## Decision

A single file, `.obsidian-vault/CLAUDE.md`, is maintained as the canonical AI context document. It contains:

- **Current state block** — updated every session, covering what is working, what is broken/blocked, and the current focus.
- **Tech stack table** — the definitive record of tools in use.
- **Key decisions** — settled choices that must not be reopened without cause.
- **File map** — a snapshot of the expected project layout.
- **"Do not" rules** — explicit prohibitions with pointers to decision records, so the AI can cite the reason rather than just refusing.

The file lives inside the Obsidian vault so it is version-controlled alongside notes and is visible in both Obsidian (for the developer) and VS Code (for the AI).

## Consequences

- **Positive:** The AI assistant is oriented immediately; no warm-up explanation is needed at the start of each session.
- **Positive:** Hard constraints (TypeScript only, App Router, Tailwind v4, pnpm) are enforced in one place rather than scattered across comments.
- **Positive:** The "current state" block creates a lightweight session journal that doubles as a handoff note between work sessions.
- **Trade-off:** `CLAUDE.md` must be kept up to date manually; a stale file is worse than no file because it can mislead the AI.
- **Follow-up:** Update the "Last updated" date and the Working/Broken/Focus fields in `CLAUDE.md` at the start of every session before asking the AI to do any work.
