# Creator Campaign Desk

Turn a campaign tracker into a list of overdue posts, missing files and tracking labels to review. Recalculate pooled campaign rates from supplied totals.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/creator-campaign-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/creator-campaign-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> Cutoff 2027-05-10. P1 due May 8, P2 due May 9 and P3 due May 12. The log gives P1 posted May 9 with proof E1, and P2 posted May 8 without a reference. No entry for P3.

One documented posting, P1, is one day late. P2 is reported on time but needs proof. P3 is upcoming. No item can be declared a confirmed non-post.

## Skills included

### [Creator Post Ledger](skills/creator-post-ledger/SKILL.md)

Match a campaign plan to its evidence log by deliverable ID. Split late submissions, posted items awaiting proof, unverified claims and work still due.

Evidence references are labels only. No links, posts, accounts or agreements are independently verified.

### [UTM Label Audit](skills/utm-label-audit/SKILL.md)

Review campaign link labels for blank or repeated UTM parameters, naming differences and duplicate combinations that may hide which placement drove a click. No URLs are opened.

Checks supplied query text under a chosen convention. It cannot verify a destination, analytics configuration or actual conversions.

### [Creator Asset Check](skills/creator-asset-check/SKILL.md)

Check a list of video deliverables against received file versions. Separate raw footage, final edits and captions. Hold newer unapproved versions instead of treating them as replacements.

Checks asset labels and version numbers. File contents, rights, approvals and live posts need separate confirmation.

### [Pooled Ad Rates](skills/pooled-ad-rates/SKILL.md)

Calculate combined CPM, click-through rate and cost per click using summed counts. Compare the pooled result with a simple average and flag missing metrics or undefined rates.

Requires comparable, non-overlapping rows. No ad account, attribution or revenue data are verified.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
