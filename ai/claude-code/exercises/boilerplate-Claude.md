# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file HTML sandbox (`asset-managemant.html` — note the filename typo, don't "fix" it) prototyping the client-side logic for a ServiceNow **UI Page** that assigns assets to a user against a request (RITM). The GlideAjax server calls are mocked in-browser so the client script can be developed and validated without a ServiceNow instance. The page banner states: *"Same client logic as your UI Page; GlideAjax is mocked. Reload to reset."*

The deliverable is the client script section (see below), which gets pasted into ServiceNow where the mocked `GlideAjax`/`call` and `makeRef` helpers wire to real server-side code.

## Running it

No build, install, lint, or test steps exist. Open `asset-managemant.html` in a browser. Reload the page to reset the mock database (all state is in-memory). The **Print** button renders an acknowledgement preview on-page before calling `window.print()`, because popups are blocked in the sandbox.

## Structure (three sections in one file)

1. **Mock server** (lines ~58–100): `DB` (fake users, RITMs, assets), `SERVER` (the endpoint implementations), and a `GlideAjax` stub that dispatches `sysparm_name` → `SERVER[name](params)` with a 150 ms delay.
2. **Reference picker setup** (`makeRef`, lines ~102–118): mimics ServiceNow's `g:ui_reference` widget — a hidden input holds the sys_id, `sys_display.<name>` holds visible text, and a type-ahead dropdown populates results. The user, request, and asset fields are all pickers; the dropdown only appears after the user types (no list on focus), and only shows rows matching the typed letters.
3. **The client script** (lines ~121–203, headed "pasted as-is"): the actual business logic to be ported into ServiceNow. Everything outside this section is sandbox scaffolding.

## Server contract (must be mirrored by the real GlideAjax processor `AssetAssignAjax`)

All calls pass `sysparm_*` params and receive JSON via the `getXMLAnswer` callback. Methods the mock supports:

| Method in sysparm_name | Params | Response |
|---|---|---|
| `searchUsers` | `sysparm_q` | `[{id, display, label}]` |
| `searchAssets` | `sysparm_q` | `[{id, display, label, disabled}]` — `disabled` set when the asset is already assigned to anyone |
| `searchRequests` | `sysparm_q` | `[{id, display, label}]` — RITM numbers matching the typed prefix (`id` == the number) |
| `getAssets` | `sysparm_user` | `[{sys_id, number, name, serial}]` already assigned to that user |
| `getAsset` | `sysparm_asset` | `{error: msg}` (not found / already assigned to someone) **or** `{sys_id, number, name, serial}` |
| `submit` | `sysparm_user`, `sysparm_request`, `sysparm_adds` (JSON array of sys_ids), `sysparm_removes` (JSON array) | `{ok: bool, msg: string}` |

Asset search matches against number, name, and serial; the type-ahead label already flags "assigned to <user>". `submit` validates the request number and only assigns assets that aren't currently assigned.

## Client logic conventions

- **Deliberately ES5** (`var`, function expressions, no arrow functions/template literals) to stay compatible with ServiceNow UI Pages.
- `items[]` holds per-row state in a 3-state machine: `new` (to be added on submit, removable from list), `existing` (already assigned to the selected user), `removed` (struck through with a "Removed" status, **undoable** — toggles back to `existing`). Only `new` and `removed` rows are submitted.
- Flow: pick a user → `getAssets` loads their current assets → search + **Add** calls `getAsset` (server rejects already-assigned assets) → type-ahead the request number → **Submit changes** returns `{ok, msg}` and reloads the list on success.
- **Print gates Submit**: the **Submit changes** button starts `disabled`. Clicking **Print** enables it and makes it bounce up and down continuously (CSS `bounce` keyframe animation, infinite) to draw attention; clicking Submit stops the bounce, and only a *successful* submit re-disables the button (re-print to re-enable).
- UI theming uses CSS custom properties with a `prefers-color-scheme: dark` override and safe-area-inset padding; a `@media print` rule hides everything except `#preview`.