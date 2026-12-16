# Handoff: the Recipe maker web app

Last updated 2026-12-16. For updating the README and for anyone working on the Meal Planner site. The Recipe maker is a separate tool from the site: it is not in the `food` repo and does not run on Cloudflare.

## What it is

A private page published as a Claude artifact. It turns a recipe (pasted text, a clipped web page, a markdown file, or photos) into one `.md` file in the site's recipe format, ready to drop into `recipes/`. The owner reviews it on the page, then downloads the file (and a merged photo for photo recipes).

- Link: https://claude.ai/artifact/J9WYbMPiQ5ZDLmZGob4S6t (artifact id `8adb83d3-68b7-4686-9898-1a3cf3acaef1`). Private to the owner; the owner must be signed in to Claude.
- It only works inside Claude. A saved copy of the page will not work, so bookmark the link instead.
- Built and maintained in the "recipe maker" chat, which is where recipes are converted and where this app should be changed.

## How it works

1. **Add:** paste text, or add a `.md` / `.txt` file, or add photos (JPEG, PNG, WebP, GIF). Several photos are treated as pages of one recipe, in the order shown (they can be reordered or removed). Optional fields: "Where it's from" and "Web address".
2. **Convert:** one call to Claude (through the artifact's `sample` capability, on the owner's own Claude account and usage, with no API key and no separate bill) returns structured data. The page builds the markdown itself from that data, so the layout is always the same.
3. **Check:** the page shows notes from Claude (anything estimated, unreadable or missing), a category picker (required when the meal type is unclear), an editable preview of the file, and a format check. Download is disabled until the file passes the check.
4. **Reply box:** the owner can answer the notes or request a change ("serves 6"). That sends the current file plus the reply back to Claude and keeps hand edits. An optional checkbox sends the photos again.
5. **Download:** the `.md` file, plus one `.jpg` for photo recipes (all pages merged side by side, max 3200 px wide, named to match the `source_url` line). A Copy text button is the fallback if saving is blocked.

## Rules built into it

These mirror `templates/recipe-template.md` and must stay in step with `build.js`.

- Front matter: `title`, `meal`, `tags`, `prep`, `total`, `serves`, `last_made` (left blank), `source_type`, `source_label`, `source_url`.
- `meal`: dinner, breakfast, lunch, side, dessert, snack, drink, sauce. Dessert-or-baking defaults to dessert. If a recipe does not clearly fit one, the page asks for a category instead of guessing.
- `tags` only, no `cuisine:` line. Proper names capitalized, the rest lowercase; `baked goods` for anything baked.
- `total` excludes overnight soaking, chilling or rising.
- Ingredient lines: `- amount | unit | name | aisle`. Aisles: produce, meat, dairy, dry, bread. Names have no preparation words. Amounts are numbers (`2`, `1/2`, `1 1/2`, `0.25`).
- **Non-numeric amounts:** `to taste`, `as needed`, `for serving`, `for garnish`, `for dusting`, with an empty unit. These five are the only phrases the site accepts (any capitalization); anything else in the amount slot fails the site build. See "Dependencies on the site" below.
- Steps are a numbered list, one action each.
- Photo recipes: `source_type: photo`, `source_url: /attachments/<recipe-file-name>.jpg`. Web recipes: `source_type: web` with the address.
- Multi-page recipes are one file; all page photos are merged into one image.

## Dependencies on the site

The recipe maker produces two things the site build had not accepted, which failed the Cloudflare build on 2026-12-15. Both are now supported in the site code (update of 2026-12-16, once committed and deployed):

1. `meal: snack`. Recipes tab and Extras only, not plannable on the week.
2. Non-numeric amounts. They are never scaled at 1/2x, 2x or 3x; on the grocery list they are hidden if the ingredient is a pantry staple, otherwise only the name is listed (and the line is dropped if the same name is already listed with a number). They never fail the build, as long as the phrase is one of the five above.

If either rule changes on the site (new meal types, aisles, amount rules, required fields), the recipe maker's rules and format check must be updated too. Ask the recipe maker chat.

## Limits and privacy

- It cannot open web addresses (the page has no network access and Claude cannot fetch a link from it). For a web recipe, paste the page text or a clipped markdown file (for example from the Obsidian Web Clipper) and put the address in the Web address box.
- Photos are shrunk to about 1.2 megapixels before they are sent, so small print can be misread. Crop tightly.
- Text and photos go to Claude on the owner's account to be converted. The page stores nothing (no local storage, no database); closing it clears everything.
- Each conversion and each reply uses the owner's Claude usage and is subject to the plan's limits.
- No access to the computer's files or folders. Input is only what the owner picks or pastes; output is a download. It is deliberately not installed as a desktop app.

## Changing it

The conversion rules live in one text block (`RULES`) inside the page. Changes are made by asking in the recipe maker chat, which republishes the same artifact so the link does not change. Always review the estimated amounts and times Claude flags before committing a recipe.
