# Support Queue Desk

Reconcile ticket counts, count staffed minutes to first reply, check template placeholders and compare issue rates across periods. Work from anonymized exports.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/support-queue-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/support-queue-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> Opening queue A and B. In order, event 1 resolves A, 2 creates C and 3 reopens A. The final export lists A, C and D.

The expected set is A, B and C. Both totals are three, but B is absent from the export and D is unexpected. Check queue filters and missing transitions.

## Skills included

### [Ticket Flow Check](skills/ticket-flow-check/SKILL.md)

Replay opened, resolved and reopened ticket IDs in order. Compare the expected open set with the final export, even if opposing errors cancel in the headline count.

Only reconciles the supplied snapshots. Merged, transferred or historically resolved tickets may need more history.

### [Staffed Reply Clock](skills/staffed-reply-clock/SKILL.md)

Count staffed minutes between opening and the first human reply. Use explicit shifts for lunch breaks, overnight coverage and holidays. Separate waiting requests from completed replies.

Requires complete coverage, clear reply definitions and a common time system. This is an operational calculation only.

### [Reply Template Check](skills/reply-template-check/SKILL.md)

Compare double-brace placeholders in reply drafts with an allowed field list. Flag misspellings, empty fields, broken braces and required values absent from a template.

Checks plain double-brace identifiers only. Conditional expressions and platform-specific rendering need a preview in the original system.

### [Issue Share Shift](skills/issue-share-shift/SKILL.md)

Compare two periods of support tickets by issue. See how an issue can grow in number while becoming a smaller fraction of all requests. Includes a remainder check.

Disjoint issue counts are required. A change of mix cannot by itself identify a cause.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
