# Start here: Meal Planner project brief for a new chat

Last updated 2026-12-16. Read this first, then the handoff for whatever you are changing.

## What this project is

A lightweight family meal planner at food.smashdown.org: recipes as markdown files, a weekly planner (dinner plus optional breakfast, lunch, sides), a grocery list with scaling (1/2x to 3x), Apple Reminders export, and separate logins per household. Hosted on Cloudflare Pages from a private GitHub repo `food`. Plain JavaScript, no dependencies.

## The owner

Little coding experience. Edits recipes in iA Writer in an iCloud folder and commits with GitHub Desktop. Wants **one zip or a few files to copy into the repo and commit once**, plain-language explanations, and no unrequested extras. Asks clarifying questions first when a change is expensive or ambiguous. Passcodes are deliberately low security (separating families, not guarding secrets).

## Where things are

| Thing | Where |
|---|---|
| How the site is built, recipe format, conventions | `claude/handoff-site.md` |
| Households, passcodes, sign-in, KV storage | `claude/handoff-logins.md` |
| The Recipe maker (separate Claude artifact that writes recipe files) | `claude/handoff-recipe-maker.md` |
| Current source code (build.js, app.js, app.css, index.html, functions, template, README) | `source/` folder in this project |
| The live repo | GitHub `food`, deployed by Cloudflare Pages on every push |

## Current state (2026-12-16)

- Tags are the only grouping (cuisine removed; old `cuisine:` lines convert to tags with a build note).
- Meals: dinner, breakfast, lunch, side are plannable; dessert, drink, sauce, snack appear in the Recipes tab and Extras only.
- Amounts can be a number or `to taste`, `as needed`, `for serving`, `for garnish`, `for dusting` (not scaled; hidden if pantry, else name only).
- The code in `source/` is the 2026-12-16 bundle (`meal-planner-clean-update.zip`). Check that the owner has committed it before assuming the live site matches `source/`.

## Not in the project folder (ask the owner if needed)

- The owner's real `recipes/` and `attachments/` (only a sample recipe exists here).
- The owner's real `settings.txt` (theme nights, genre buttons, pantry list). `source/settings.txt` is the sample.
- Cloudflare settings (KV binding `FOOD`, `PASSCODE` or `HOUSEHOLDS`).
- The iOS Shortcut named **Add Groceries** (setup steps are in the README).

## How to work on it

1. Ask for the owner's current file if an edit depends on something not in `source/`.
2. Edit the files, run `node --check public/app.js` and `node build.js`, and test in a browser (serve `dist/`, Playwright is available).
3. Deliver changed files as a zip laid out like the repo so it can be unzipped over it. List the files that changed and anything that needs a Cloudflare redeploy.
4. Update the matching handoff doc and `source/` copies in this project when behavior changes.
5. If recipe rules change (meal types, aisles, amount phrases, required fields), also update `templates/recipe-template.md`, the README, and tell the recipe maker chat.

## Ideas mentioned but not built

- Planning snacks by day (snack is Extras-only for now).
