# Craft Fair Desk

Estimate the sales mix needed to cover a booth, fit production batches into available time, compare wholesale quotes to your unit costs and reconcile the end-of-day stock count.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/craft-fair-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/craft-fair-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> The table costs $90. One candle sells for $10 and costs $4, with nine in stock. One card sells for $5 and costs $2, with 30 in stock. Each basket is one of each.

A basket contributes $9, so ten baskets cover $90. Only nine complete baskets are available. The basket plan is one candle and $9 short of covering the fee.

## Skills included

### [Market Table Target](skills/market-table-target/SKILL.md)

See how many repetitions of your expected product mix would cover a table fee and other event costs. Identify the first item that runs out before the target.

An illustrative cost and inventory calculation only. Attendance, taxes and actual selling prices are not inferred.

### [Maker Batch Clock](skills/maker-batch-clock/SKILL.md)

Turn a fair stock target into whole batches and schedule them into real work windows. Show partial evenings that cannot hold the next uninterrupted batch.

Uses fixed saleable yield and uninterrupted batches. Setup, finishing time and any waiting periods must be supplied.

### [Wholesale Unit Check](skills/wholesale-unit-check/SKILL.md)

Separate materials, labor, packaging and order-level costs when reviewing a shop’s wholesale offer. See exactly when a larger order can cover a fixed setup cost.

Uses seller-provided inputs. A cost floor excludes any unlisted costs or desired profit. No binding quotes.

### [Stall Stock Close](skills/stall-stock-close/SKILL.md)

Compare the units left after a market with sales, returns, gifts, damaged items and fresh deliveries. Keep overages and shortages visible even if they cancel in the total.

Inventory only. A count variance does not establish loss, fault or payment settlement.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
