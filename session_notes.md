# Session notes (read this FIRST before editing anything)

Working notes for Claude on this repo. Read this file before every edit, and update it at the end of every change (add to "Done", adjust "Next", keep it short).

## Project
- Repo `stepkwork/aircon-compare`. Branch: `main` (push straight to `main`).
- Main app: `public/aircon.html` (single file, React + htm, no build step). Backend: `cloudflare/worker.js` (Worker + D1 `DB` + Workers AI `AI`). Config: `wrangler.jsonc`. Schema: `cloudflare/schema.sql`.
- Deploy is automatic: after a push to `main` the site updates itself. Do NOT tell the user to run `npx wrangler deploy` (user confirmed). A hard-refresh (Ctrl+Shift+R) may still help if they see the old page.

## Rules for editing
- Read this file first. Then read the code you are about to change; do not edit from memory.
- Direct, plain answers. No embellishment. Say what changed in a few lines.
- Test every UI change in the Playwright harness before committing (desktop ~1328px and phone ~390px; light and dark when colours change).
- Commit with the required trailers (`Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` and the `Claude-Session:` line), then `git push origin main`.
- htm `style` props must be objects (`style=${{width:"50%"}}`), never strings (React error #62).
- Many CSS override blocks use `!important` and high specificity; theming is `:root[data-theme="light|dark"]` plus `@media(prefers-color-scheme:dark)` duplicates. New colour rules need all three.
- Components defined inside `App` remount on every App re-render. Do not build UI that needs `brandsData` or other later `var`s before they are assigned (use a function called at render time).
- `.model-picker-portal` has `z-index:220`; any overlay that hosts pickers must be below 220 (price overlay is 210).
- Test harness has the welcome page in the way: set `sessionStorage['ac-entered']='1'` in `addInitScript`.

## Don't touch
- `.vercel/output/static/aircon.html` (stale tracked copy, intentionally unchanged).
- Existing `site_data` rows in D1.
- Auto-fill / translation model names unless a deployed test shows a problem (Qwen3 name taken from memory, unverified).
- Usage-bar allowance and neuron rates are estimates from memory.

## Done (latest last)
- Admin: Auto-fill (link, image/PDF, pasted text) with Clear button; Read link button matches textbox height; AI usage bar (`ai_usage` table, `/api/admin/autofill-usage`); Progress Tracker tab; "-" allowed for star rating/CSPF.
- Translation EN to Chinese: Qwen3, then Llama 3.3, then `m2m100` fallback.
- Copy details dropdown: opens at top, resets after Save/Delete and when model/series/brand changes.
- Main page: "Go to bottom" button above "Back to top".
- Welcome hero: red glow theme, badge "Comfortable Air Matters", headline "Find The Right / Air Conditioner", Enter button (also Enter key), then PIN screen. PIN is `1048`, remembered per tab session (`sessionStorage ac-entered`). Client-side only, not real security.
- Chrome password prompts fixed: PIN box is a plain text field; admin login is a proper form with hidden username.
- Prices feature: "Add market price" button (now beside Options, red chip style, see below); price panel with admin-style pickers; `/api/prices` GET/POST (`model_prices` table, auto-created, anyone can edit by user's choice); card line "From RM ... · n prices" opens a read-only "Listed prices" window (the line is now inside `.model-select-wrap.price-wrap` and uses `class="model-select price-line"`, so size, border, radius and dark mode match the model boxes; user did not want it stretching wider). No "+ Add price" line on cards.
- Moved the "Add market price" button from the bottom bar (removed, with its `.btn-market` CSS) to sit beside "Options" in `.options-actions` (inside `.options-bar`). Desktop: Options + Add market price at the right of the search box. Phone (max-width 600px): Options moved out of the narrow header column (old `.mobile-options-button` removed) into a row under the search box, side by side with Add market price. The market button uses `class="chip on market-btn"` (same red pill as the Models/Selling chips, theme rules come free); user disliked the black style. On phone both buttons are narrow (auto width) and right-aligned (`align-self:flex-end`). Not rendered in a browser (no network for CDN React in the sandbox), so check phone and desktop, light and dark, after it goes live.

- Price panel: removed the currency picker (RM/SGD/USD/CNY); every price is saved as `cur:"RM"` and the price box shows an "RM" prefix then the number. Source field text is now "Dealer or Online" (placeholder, label, help text, error text). Layout: `.pr-amt-wrap` holds the RM prefix + number input. Not rendered in a browser here, so check the panel on phone and desktop.

- Added 3.5 HP everywhere HP is listed: `HP_VALUES`, the HP cycle button / filter labels (`t.hp` EN and CN), the new-model HP picker, and the editor Horsepower picker (both simple and detailed modes). `specSelect` now maps a stored value like "4" to the "4.0" option, and the editor no longer adds a duplicate "4" option for values that numerically match a standard one. Tested the Horsepower picker in the harness (options 1.0 to 4.0 incl. 3.5).

## Next / open
- Price editing API is still public. If wrong prices appear, make it admin-only.
- Optional: clearer "admin login expired" message instead of "Unauthorized".
- Optional: pasted-text reader for the one-item-per-line (label line, value line) format.
- Optional: check phone view in dark mode for the Prices features (only light was tested).

## Last commit when this file was written
- `39fc595` Tapping a model's price line now shows a read-only list of the listed prices.
