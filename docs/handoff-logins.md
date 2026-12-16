# Handoff: how logins for separate families work

Last updated 2026-12-01. Security level is deliberately low: the goal is to keep each family's plan separate, not to protect secrets. The owner is the only person with Cloudflare access.

## The two modes (chosen by which Cloudflare variables exist)

| Mode | Cloudflare variable | Who can view | Who can edit | Plans |
|---|---|---|---|---|
| Single family | `PASSCODE` | Anyone with the link | Anyone who enters the passcode | One shared plan, KV key `plan` |
| Households | `HOUSEHOLDS` | Only signed-in households | Same | One plan per household, KV key `plan:<name>` |

If `HOUSEHOLDS` exists, `PASSCODE` is ignored. One URL for everyone (food.smashdown.org); there are no per-family paths.

## `HOUSEHOLDS` format

A Cloudflare variable of type **Text** (not Secret, so it can be edited later; a Secret shows blank and has to be re-entered in full):

    {"smiths":"corn-bread-42","jones":"another passcode"}

Straight quotes, a comma between households, no trailing comma. Names are trimmed and lowercased when compared, so "Smiths" and "smiths" are the same household. Passcodes are case-sensitive. After editing, **Retry deployment** so it takes effect.

**Known failure:** a typo in this JSON (a missing comma, for example) makes `/api/plan` return HTTP 500, and the app falls back to local-only mode: no login screen, no household name, no user settings. To troubleshoot, open `food.smashdown.org/api/plan` in a browser. `{"error":"The HOUSEHOLDS setting is not valid JSON."}` means fix the JSON; `{"login":true,...}` (401) means it is healthy.

## Server side (`functions/api/`)

- `plan.js`: `who(env, request)` decides the mode and checks credentials. Browser sends headers `x-household` and `x-passcode`. Passcodes are compared with a constant-time `same()` function. Wrong or missing credentials in households mode return 401 `{login:true}`. GET returns the plan document (plus `household` name); PUT saves it.
- `unlock.js`: POST-only check used by the login form so the app can say right away whether the name and passcode are right (204 ok, 401 wrong).
- Storage is Cloudflare KV binding `FOOD`. Saves use optimistic concurrency: the client sends `baseVersion`; if it differs from the stored `version` the server returns 409 with the current doc and the app asks the person to redo their change. KV is eventually consistent (up to about a minute between devices) and the free tier allows about 1000 writes per day.

## Client side (`public/app.js`)

- Credentials live in the browser's `localStorage`: `food-hh` (household) and `food-pass` (passcode). The login is remembered per device until sign out.
- The app asks `/api/plan` first. A 401 with `login:true` sets `gateLogin = true` and shows the household + passcode form; successful `/api/unlock` stores both and reloads.
- When signed in, the header shows the household name (upper right) with a Sign out option; Settings shows a "Signed in" row. Sign out clears both localStorage keys and reloads. Any later 401 signs the person out automatically.
- The app polls every 20 seconds and on tab focus, so two phones in the same household converge.
- Saving is debounced 500 ms. In local-only mode (no KV, or API errors) the plan is saved in `localStorage` key `food-local` instead.

## Per-household preferences

Each household's document also holds `prefs`: `themes` (theme night per weekday, tags) and `pantry` (staples hidden from grocery lists). `null` means "use the site defaults from `settings.txt`" (the **Use the site defaults** button resets it). Prefs are saved with the plan, so they are separate per household.

## Adding, changing or removing a household

1. Cloudflare Pages project, Settings, Variables: edit `HOUSEHOLDS`, keep it valid JSON.
2. Retry the latest deployment.
3. Removing a household just stops it signing in; its KV entry (`plan:<name>`) remains and comes back if the name is re-added. Renaming a household creates a fresh empty plan.

## Limits to remember

Passcodes are stored in plain text in the variable and sent as headers over HTTPS. There is no rate limiting, password reset or per-person account. Everyone in a household shares one passcode. This is fine for friends and family; it is not a place for sensitive data.
