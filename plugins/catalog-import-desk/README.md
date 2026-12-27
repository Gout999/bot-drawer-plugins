# Catalog Import Desk

Check a product file before a bulk change. Find duplicate variants, match image names to exact SKUs, compare two price lists and map a supplier sheet to a sample export.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/catalog-import-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/catalog-import-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> All rows are variants of Tee. Columns are SKU, color, size. 007, Blue, S. 008, Blue, S. 009, Blue, M. 7, blue, M.

Hold 007 and 008 for an exact option collision. Flag blue versus Blue for review. Preserve 007 and 7 as distinct IDs.

## Skills included

### [Variant Collision Check](skills/variant-collision-check/SKILL.md)

Check SKUs, option values and product groups before a bulk upload. See which color and size rows collide, which rows simply look similar and what needs checking in a fresh export.

No writes, automatic merging, platform-specific guarantees or de-duplication of ambiguous variants.

### [SKU Image Matcher](skills/sku-image-matcher/SKILL.md)

Compare a list of product codes to a folder listing. Separate clear matches from missing photos, ambiguous suffixes, duplicate slots and files with no matching product. Preserve zero-padded codes.

No external access or file edits. Names alone cannot verify the product in a photo.

### [Price Change Queue](skills/price-change-queue/SKILL.md)

Compare two price snapshots without risking a bulk overwrite. Review new, missing, conflicting and unusually large changes, with clear treatment of unknown prices, zero and leading zeros.

Price comparison only. No selling-price decisions, files uploaded to a store, or automatic tax handling.

### [Import Column Map](skills/import-column-map/SKILL.md)

Line up a supplier’s columns with your target template. Find exact matches, uncertain aliases, unused fields, duplicated headers and unfilled required columns before testing a small sample.

Never guess a destination schema or populate unresolved price, identity and inventory fields.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
