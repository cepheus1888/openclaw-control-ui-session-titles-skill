# OpenClaw Control UI Session Titles Skill

A small OpenClaw skill for repairing and verifying human-readable session titles in the Control UI sessions/history sidebar.

The short version: `sessionKey` is a machine barcode. A sidebar title should be a human label.

## Why This Exists

OpenClaw session keys such as `agent:main:dashboard:...` are stable and useful internally, but they are poor primary labels for humans scanning a history sidebar. This skill captures a real repair workflow for making session/history UI more readable without changing backend identity or persisted session data.

It is useful when:

- The left sidebar, Recent list, Sessions table, or chat session picker shows raw keys as primary titles.
- A source build succeeds, but Chrome/OpenClaw still serves an older installed Control UI bundle.
- You need to verify that the running Gateway is returning the read-only fields the UI depends on.
- You want a safe checklist for UI-only title derivation, build, deployment, validation, and rollback.

## Core Principle

Do not mutate identity to improve presentation.

The skill keeps this boundary:

- Do not change the real `sessionKey`.
- Do not rewrite `sessions.json`.
- Do not rewrite transcript `.jsonl` files.
- Do not add persisted backend fields without a design proposal.
- Derive human-readable titles in the UI/request layer from existing metadata or transcript previews.

## Title Priority

The intended display order is:

1. Existing metadata: `title`, then `label`, then `name`.
2. Loaded frontend messages: latest user message, otherwise first user message.
3. Read-only Gateway-derived `derivedTitle` from `sessions.list` with `includeDerivedTitles: true`.
4. Fallback: `未命名会话`.

The raw `sessionKey` remains available as subtitle or tooltip.

## Install

From a local checkout:

```bash
openclaw skills install . --as openclaw-control-ui-session-titles
```

From GitHub:

```bash
openclaw skills install git:https://github.com/cepheus1888/openclaw-control-ui-session-titles-skill --as openclaw-control-ui-session-titles
```

## Use

Ask OpenClaw or an agent:

```text
Use $openclaw-control-ui-session-titles to repair and verify Control UI session history titles.
```

## What The Skill Provides

- A frontend-only implementation checklist.
- A safe verification checklist that distinguishes "source built" from "running UI updated".
- Gateway RPC checks for `includeDerivedTitles`.
- Browser-cache and installed-bundle checks.
- A rollback path.

## Contribution Value

This is a narrow but practical engineering contribution: it turns one real UI repair and deployment failure mode into a reusable operating procedure. Its value is not broad novelty; its value is preventing the same class of "it built but the user still sees the old UI" mistake from recurring.
