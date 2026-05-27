# AI Model Metaobject — Shopify Admin Setup

This is the admin work required to activate the dedicated per-model showroom pages (Phase 2, [Trello card](https://trello.com/c/qmAIBisB)).

The code side is already in the theme — `templates/metaobject.ai_model.json` + `sections/main-ai-model.liquid`. Until the metaobject definition and entries exist in admin, the homepage roster keeps linking to the legacy `/products/ai-model-photo?model=...` URL (auto fallback in `snippets/model-roster.liquid`). As soon as a model has a metaobject entry, the roster link for that model switches to `/models/<handle>` automatically.

This means you can migrate models **one at a time** — no big-bang cutover, no broken URLs.

---

## Part 1 — Define the metaobject (one-time, ~5 min)

1. Shopify admin → **Settings → Custom data → Metaobjects → Add definition**
2. **Name:** `AI Model`
3. **Type handle:** Shopify will suggest `ai-model`. **Change it to `ai_model`** (underscore — the theme template file is named `metaobject.ai_model.json` and Shopify is strict about matching).
4. **Storefront access:** turn this **on** (otherwise the pages won't be public).
5. **Plural URL handle:** set to `models`. This is what makes the URL `/models/<entry>` instead of `/ai_models/<entry>`.
6. **Add fields** (in this exact order — order is what shows in the admin entry form, doesn't affect URLs):

| Field name in admin | Key (auto) | Type | Required | Notes |
|---|---|---|---|---|
| Name | `name` | Single line text | ✅ | The model's display name — "Maya", "Sofia", "Marcus R." |
| Category | `category` | Single line text | ✅ | Use one of: `women`, `men`, `boys`, `girls` (lowercase, plural) |
| Styles | `styles` | List of single line text | ❌ | e.g. `editorial`, `luxury`, `streetwear`. Add each as a separate item |
| Badge | `badge` | Single line text | ❌ | One of: `top`, `hot`, `new`, or leave blank |
| Portraits | `portraits` | List of files | ✅ | One or more images. Show what exists — no need to fill to a specific count |
| Video | `video` | File | ❌ | Optional MP4 clip |
| Tagline | `tagline` | Single line text | ❌ | One short line, e.g. "Mediterranean · Editorial" |
| Featured | `featured` | True/False | ❌ | Mark `true` to bump in homepage roster (future) |

7. Click **Save**.

---

## Part 2 — Create the 38 entries (~2 hours, one-time)

Each model on the current homepage becomes one metaobject entry.

### Where the current data lives

Each model is currently a media item on the **AI Model Photo** product. The alt text on each image is either:
- **Enriched** (most): `Name | category | styles | badge` — e.g. `Maya | women | streetwear,urban |`
- **Legacy** (some): `Woman Model #N` — only first word is meaningful

Open the AI Model Photo product → Media tab → hover each image to see its alt text.

### Steps per model

1. Custom data → Metaobjects → **AI Model** → **Add entry**.
2. **Entry handle** (top of the page): set to `<name>-<category>` — lowercase, hyphens. Examples:
   - "Maya" + women → `maya-women`
   - "Maya" + girls → `maya-girls` (two Mayas exist — different categories)
   - "Marcus" + men → `marcus-men`
   - "Maya R." + women → `maya-r-women` (drop the period)
3. Fill each field from the alt text + add the photo as a portrait:
   - **Name:** the first piece of the alt text ("Maya", "Sofia", etc.)
   - **Category:** lowercase plural ("women", "men", "boys", "girls")
   - **Styles:** each style on its own line
   - **Badge:** `top`, `hot`, `new`, or leave blank
   - **Portraits:** **Add → Select existing** → pick the matching photo from the Files library (no need to re-upload; the existing 38 photos are already there)
   - Other fields: optional, can be filled later
4. **Save**.
5. Click the entry's **URL preview** to confirm `/models/maya-women` (or whichever handle) loads the showroom page.

### Tips

- You can do this in any order. The homepage roster auto-switches each link as soon as that model's metaobject exists.
- The portraits field is a list — start with the one existing photo. Adding more photos later just adds thumbnails to the page; nothing else changes.
- The `featured` boolean isn't used yet — safe to leave false on all entries. We'll wire it up later if needed.

---

## Part 3 — Verify (~5 min, after creating ~3 test entries)

1. Open the homepage in an incognito window. The model cards for the entries you created should now link to `/models/<handle>`. Entries you haven't created yet still link to the old `?model=...` URL.
2. Click into one showroom page. Confirm:
   - The photo shows up.
   - The name + category + styles render correctly.
   - The Photo / Video toggle works and shows correct prices.
   - "Add to Cart" adds the AI Model Photo (or Video) product with the model name attached as a line item property — visible in the cart drawer.

Once 3 test entries work, fill in the rest at your pace.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| URL `/models/maya-women` shows 404 | Plural URL handle isn't `models`, OR storefront access is off | Settings → Custom data → AI Model → edit definition |
| Page loads but no photos | `portraits` field is empty on the entry | Edit the entry, add at least one file |
| Add to Cart adds a different product | `all_products['ai-model-photo']` resolves to something unexpected | The product `ai-model-photo` must exist with that exact handle |
| Model on homepage still links to old URL after creating its entry | The entry's handle doesn't match the slug formula (`<name>-<category>` lowercase) | Edit the entry's handle to match exactly |

For any other issue: ping Adir.

---

## What happens automatically once entries exist

- Homepage roster (`snippets/model-roster.liquid`) checks `shop.metaobjects.ai_model[<slug>]` for each card. Match → link to `/models/<handle>`. No match → keep the legacy link.
- Showroom page (`/models/<handle>`) renders from the metaobject fields — no per-model code.
- Add to Cart attaches `properties[Model]` (the name field) and `properties[Model handle]` (e.g. `maya-women`) to the line item. Both visible in:
  - Cart drawer
  - Checkout summary
  - Order confirmation email
  - Shopify admin order detail
