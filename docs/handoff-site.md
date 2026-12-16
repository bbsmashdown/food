# Handoff: how the Meal Planner site is built

Last updated 2026-12-16. Live at food.smashdown.org. The owner has little coding experience, edits recipe text in iA Writer in an iCloud folder, and commits with GitHub Desktop. Keep changes simple and deliver them as files or a zip to copy into the repo, to be committed once. See also `handoff-logins.md` (households and sign-in) and `handoff-recipe-maker.md` (the separate tool that writes recipe files).

## Architecture

- **Static site + tiny API on Cloudflare Pages**, connected to a private GitHub repo `food`. Every push to GitHub triggers a build (about a minute).
- Build command `node build.js`, output directory `dist`, no framework and no npm dependencies.
- **Pages Functions** (`functions/api/plan.js`, `unlock.js`) store the shared plan in a **KV namespace** bound as `FOOD`. See `handoff-logins.md`.
- Cloudflare settings: KV binding `FOOD`; variable `PASSCODE` (single family, Secret) or `HOUSEHOLDS` (many, Text). Bindings and variables only apply after a new deployment.

## Repo layout

| Path | Purpose |
|---|---|
| `recipes/*.md` | One recipe per file (the content the owner edits) |
| `settings.txt` | Theme nights, planner "By style" groups, pantry staples (plain text) |
| `attachments/` | Photos and PDFs of original recipes, served at `/attachments/...` |
| `templates/recipe-template.md` | Reference template, not published |
| `docs/` | These handoffs, not published |
| `build.js` | Parses recipes and settings, writes `dist/data.json`, copies `public/` and `attachments/` into `dist/` |
| `public/` | The whole front end: `index.html`, `app.js` (about 730 lines, vanilla JS, no libraries), `app.css`, icons |
| `functions/api/` | Server code |
| `dist/` | Generated, never edit |

## Recipe format

Frontmatter lines `key: value`: required `title`, `meal`, `prep`, `total` (minutes, excluding overnight soaking/chilling), `serves`; optional `tags` (comma-separated), `last_made`, `source_type` (none, photo, pdf, web), `source_label`, `source_url`. Body has `## Ingredients` with lines `- amount | unit | name | aisle` (aisles: produce, meat, dairy, dry, bread) and `## Steps` numbered.

- `meal`: dinner, breakfast, lunch, side (plannable on the week) and dessert, drink, sauce, snack (Recipes tab and Extras only). Old `baking`/`other` build as `dessert` with a note.
- **Amounts** are numbers (`2`, `1/2`, `1 1/2`, `0.25`) or one of five phrases: `to taste`, `as needed`, `for serving`, `for garnish`, `for dusting` (any capitalization, unit left blank). Phrases are stored as strings in `data.json` (`["to taste","","salt","dry"]`), are never scaled, show in italics after the name in the recipe, and on the grocery list are hidden when the name is a pantry staple, otherwise listed by name only (dropped if the same name is already listed with a number). Any other non-number fails the build with the file and line.
- **Tags are the only grouping system.** `cuisine:` was removed; a leftover `cuisine:` line is converted to a tag with a build note. Tags keep their typed capitalization, matching is case-insensitive.
- A recipe mistake fails the build with file and line, and the previous site stays live.

## settings.txt

`theme: tue = Mexican` (default theme night, a tag), `genre: Button name = tag, tag` (planner "By style" buttons; if none exist the app uses the 8 most common tags), `pantry: salt, pepper, ...` (hidden from grocery lists). Households can override themes and pantry in Settings. The owner's real `settings.txt` lives in the repo; the copy in this project's `source/` folder is the sample.

## Front end behavior (`public/app.js`)

- Loads `data.json` (recipes and settings) and the plan from `/api/plan`. State is a plan document: `{version, meals:{b,l,d,s}, weeks:{weekKey:{days[], checked{}, extras[{id,scale}]}}, prefs:{themes,pantry}}`.
- Tabs: Plan (per-night Cook / Leftovers / Take-out with suggestions sorted by longest since made, random, by style, or show all; optional breakfast, lunch and side slots), Week, Groceries, Recipes (search, meal chips, tag chips: top 10 plus "More tags"), Settings.
- Scales: 1/2x, 1x, 2x, 3x on every recipe use. Extras (dessert, drink, sauce, snack, anything) join the week's grocery list.
- Groceries combine like ingredients by name and unit, hide pantry staples, support check-offs, and export as text. On Apple devices "Send to Reminders" opens a Shortcut named **Add Groceries** (one reminder per line; setup steps are in the README).
- Light/dark theme saved in `localStorage` and a cookie `sw-theme` shared with the owner's main site.
- Runs as a home-screen web app on iPhone; layout is phone-first with a sidebar on desktop.

## Working on it

- Local build: `node build.js` (creates `dist/`). Browser tests used Playwright against `dist/` served locally (`python3 -m http.server` works, the app falls back to local-only mode); a fake KV server was used for login tests and is not kept.
- Typical code edits: recipe parsing in `build.js` (`parseQty`, `MEALS`); everything visible in `public/app.js` (search for the function name, for example `renderRecipes`, `extrasHtml`, `collect`, `ingLi`, `hasStyle`); styling in `public/app.css`.
- Conventions: no new dependencies, plain language error messages, tolerate old recipe files rather than rewriting them, and always run `node --check public/app.js` and a build after edits.
- When the recipe rules change (meal types, aisles, amount phrases, required fields), the Recipe maker must change too: update `templates/recipe-template.md`, the README, and tell the recipe maker chat.

## History in brief

Started as a recipes and weekly dinner planner; added breakfast/lunch/sides, extras, grocery list with scaling, Apple Reminders export, per-household logins with their own themes and pantry, a signed-in name in the header, the 1/2x scale, the move from cuisine to tags with the `sauce` and `snack` meal types, and (2026-12-16) non-numeric amount phrases.
