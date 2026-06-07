---
name: "openclaw-control-ui-session-titles"
description: "Improve, repair, or verify OpenClaw Control UI sessions/history sidebar display titles without changing sessionKey or backend storage. Use when the left sidebar, Recent list, Sessions table, or chat session picker shows raw keys like agent:main:dashboard:..., when source changes appear built but Chrome/OpenClaw still shows the old UI, or when validating that the installed Gateway is serving the new Control UI bundle."
---

# OpenClaw Control UI Session Titles

## Preserve Identity

Treat `sessionKey` as an internal barcode: stable, exact, and storage-safe, but not suitable as the main thing humans scan in a sidebar. Treat the UI title as the book-spine label: short enough to recognize, derived from existing metadata or messages, and disposable because it never becomes the stored identity.

Keep these boundaries firm:

- Do not change the real `sessionKey`.
- Do not rewrite `sessions.json` or transcript `.jsonl` files for title display.
- Do not add persisted backend fields without first proposing a design.
- Keep title derivation in the frontend/UI request layer whenever possible.
- Keep the raw `sessionKey` visible as a subtitle or tooltip, not as the primary title.

## Desired UI Behavior

Use this priority for the primary session title:

1. Existing session metadata: `title`, then `label`, then `name`.
2. Loaded frontend messages: recent user message first, otherwise first user message.
3. Gateway-derived, read-only transcript title from `sessions.list` with `includeDerivedTitles: true`.
4. Fallback: `未命名会话`.

Apply title limits:

- Chinese/CJK title: first 20 characters.
- English/non-CJK title: first 40 characters.
- Normalize whitespace before truncating.

Sort session lists by `lastActivity` when present, otherwise `updatedAt`, descending.

Search should match:

- Human-readable title.
- Raw `sessionKey`.
- Model provider/model name.
- Date/time text.
- Existing metadata labels and read-only derived title fields.

## Implementation Checklist

Start by finding the active OpenClaw source tree and checking local modifications:

```bash
git status --short
rg -n "sessions.list|sessionKey|displayName|derivedTitle|lastActivity|updatedAt" ui/src src/gateway packages
```

Recommended frontend touch points:

- `ui/src/ui/session-display.ts`: central title, search text, and last-activity helpers.
- `ui/src/ui/controllers/sessions.ts`: request `includeDerivedTitles: true` for `sessions.list`.
- `ui/src/ui/chat/session-controls.ts`: use the same title resolver in the session picker.
- `ui/src/ui/app-render.ts`: use title resolver for the left Recent/sidebar list.
- `ui/src/ui/views/sessions.ts`: use the title as the main Sessions table label and key as secondary text.
- `ui/src/ui/types.ts`: type optional read-only fields already returned by Gateway, such as `derivedTitle` and `lastMessagePreview`.

When implementing:

- Prefer one shared helper such as `resolveHumanReadableSessionTitle`.
- Ignore `displayName` as a primary metadata title if it is merely key-derived.
- Skip synthetic `derivedTitle` values that are just the first 8 characters of `sessionId` plus a date.
- Cache loaded chat messages in frontend state so the active/current session can use the latest user message.
- Do not let parsed key fragments such as `dashboard:<uuid>` become fallback titles.

## Verification Checklist

Build the UI:

```bash
pnpm ui:build
```

Confirm the running OpenClaw is not serving some other copy:

```bash
openclaw gateway status
```

For Homebrew or npm installs, the served Control UI is commonly under an installed package directory such as:

```text
<openclaw-install-root>/dist/control-ui/
```

If the source build succeeded but Chrome still shows old titles, deploy the built UI to the installed static directory and restart Gateway:

```bash
OPENCLAW_SOURCE_DIR=/path/to/openclaw
OPENCLAW_INSTALL_CONTROL_UI=/path/to/installed/openclaw/dist/control-ui
BACKUP_DIR=work/control-ui-backup-before-sidebar-title

mkdir -p "$BACKUP_DIR"
cp -R "$OPENCLAW_INSTALL_CONTROL_UI/." "$BACKUP_DIR/."
cp -R "$OPENCLAW_SOURCE_DIR/dist/control-ui/." "$OPENCLAW_INSTALL_CONTROL_UI/."
openclaw gateway restart
```

Confirm the installed bundle contains the new logic:

```bash
rg -n "includeDerivedTitles|未命名会话|derivedTitle|sessionTitleMessagesByKey" \
  "$OPENCLAW_INSTALL_CONTROL_UI/assets"
rg -n "assets/index-" "$OPENCLAW_INSTALL_CONTROL_UI/index.html"
```

Confirm Gateway can return read-only derived titles:

```bash
openclaw gateway call sessions.list --json --params \
  '{"includeGlobal":true,"includeUnknown":true,"configuredAgentsOnly":true,"includeDerivedTitles":true,"limit":10}'
```

Look for `derivedTitle` values that contain actual user-message text. If this works, a refreshed Control UI has enough data to display human-readable titles.

If direct Chrome automation is unavailable, say so plainly. Do not claim browser-level visual verification unless Chrome was actually opened and inspected. If the installed bundle and Gateway RPC are correct but the browser still looks stale, ask for a hard reload:

```text
Cmd+Shift+R
```

## Rollback

Rollback is replacing the installed Control UI with the backup and restarting Gateway:

```bash
cp -R "$BACKUP_DIR/." "$OPENCLAW_INSTALL_CONTROL_UI/."
openclaw gateway restart
```

Never roll back unrelated user changes in the source tree.

## Report Back

Summarize in this shape:

- What changed: frontend-only display title logic, no backend storage mutation.
- Why it matters: users can scan conversations by meaning instead of internal IDs.
- Verification: `pnpm ui:build`, installed bundle check, Gateway restart/status, `sessions.list` with `includeDerivedTitles`.
- Files touched: list the UI files.
- Rollback: identify the backup path and restart step.

## Function Note

This skill packages the lesson from the OpenClaw sidebar-title repair: a UI fix is not done when the source builds; it is done when the running Gateway serves the new bundle and the data path returns the fields the UI depends on.

