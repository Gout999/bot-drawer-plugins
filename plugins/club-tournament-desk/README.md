# Club Tournament Desk

Make a round robin, check a court schedule for clashes, calculate a table from completed scores and size an elimination draw. Use team codes only.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/club-tournament-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/club-tournament-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> Five entrants A through E play each other once. Two courts are available. Games last 12 minutes with three minutes to change over between slots.

There are 10 games in five rounds and five physical slots. Each team plays four games and receives one bye. Duration is 5 × 12 + 4 × 3 = 72 minutes.

## Skills included

### [Club Round Robin](skills/club-round-robin/SKILL.md)

Generate a fixed-team round robin and split each round across available courts. Show byes for odd numbers, court slots and the last finish.

Uses fixed teams, equal-length slots and one fixture per pair. A separate review is needed for availability, rest and court restrictions.

### [Court Clash Review](skills/court-clash-review/SKILL.md)

Check a proposed schedule for a court used twice, a team playing two games at once, short turnaround and repeated matchups. Supports different match lengths.

Checks stated intervals and minimum gaps. Confirm participant availability and all venue constraints before distributing a schedule.

### [League Table Audit](skills/league-table-audit/SKILL.md)

Build a league table from final scores using your win, draw and loss points. Keep unfinished games out of the table and show unresolved ties without inventing rules.

Designed for one round robin and one completed score per pair. Special scoring, tie-break or withdrawal rules need organizer input.

### [Draw Size Planner](skills/draw-size-planner/SKILL.md)

Size a single-elimination draw, show the first-round byes and count court slots for every round. See how much time the tournament needs without predicting winners.

Counts an unseeded structure. It does not choose bye recipients, set recovery policies or forecast results.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
