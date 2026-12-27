# Rental Turnover Desk

Test a cleaner’s route against arrival deadlines, count linen still in the wash, reconcile room checks and make a restock list for several properties. Use anonymous unit codes.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/rental-turnover-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/rental-turnover-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> The team starts at 11:00. Unit A opens then, needs 90 minutes and is due by 13:00. Unit B opens at noon, is 20 minutes from A and needs 75 minutes before 14:00. No other buffers.

A ends at 12:30 with 30 minutes spare. B starts at 12:50 and finishes at 14:05, five minutes late. Starting the day sooner cannot help if A releases at 11:00.

## Skills included

### [Turnover Route Check](skills/turnover-route-check/SKILL.md)

Check one cleaner’s sequence of short-stay changeovers for access gaps, travel, preparation time and missed arrival deadlines. See the first bottleneck and which changes would actually help.

A proposed schedule cannot verify access, travel conditions or completion. Keep location and guest details private.

### [Linen Return Clock](skills/linen-return-clock/SKILL.md)

Find the first linen shortfall by item and time. Separate usable stock from loads still in transit, then calculate how much extra stock covers the tightest moment.

Availability planning only. Confirm cleanliness and readiness separately. No silent substitution across items.

### [Room Check Handoff](skills/room-check-handoff/SKILL.md)

Compare a turnover checklist with the records that came back. Find missing evidence, reused references and conflicting reports without publishing guest details or property photos.

Reviews completeness of the supplied records only. The operator retains inspection and release decisions.

### [Restock by Property](skills/restock-by-property/SKILL.md)

Calculate a restock list from usable counts, expected uses, confirmed deliveries and reserve targets. Round to whole packs and show where separate orders create leftovers.

Only includes confirmed pieces available by the cutoff. Sharing new purchases requires an explicit distribution plan.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
