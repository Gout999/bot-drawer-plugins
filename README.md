# Bot Drawer for Codex and Claude Code

Install one of 19 focused plugins for shops, events, interviews and creative work. Each adds four English skills, with a short example and an expected result. Select only the packs you need.

[Use on ChatGPT](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs) · [Try the browser tools](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/) · [Read individual skills](https://github.com/Gout999/bot-drawer/tree/main/skills)

## In Codex

Add this GitHub repository as a marketplace in a client that supports repo marketplaces. For the command line, review the pack you want and then run these commands in your own environment.

    codex plugin marketplace add Gout999/bot-drawer-plugins
    codex plugin list --marketplace bot-drawer --available --json
    codex plugin add catalog-import-desk@bot-drawer

## In Claude Code

Use the plugin manager or these commands. The second command installs just the catalog pack.

    claude plugin marketplace add Gout999/bot-drawer-plugins
    claude plugin install catalog-import-desk@bot-drawer

## Choose a pack

Follow the pack name for an example with a checkable answer. To install a different pack, replace the last command's selector with one of the following.

| Pack | Use it to | Selector |
| --- | --- | --- |
| [Catalog Import Desk](plugins/catalog-import-desk/) | Catch product import mistakes | `catalog-import-desk@bot-drawer` |
| [Classroom Activity Desk](plugins/classroom-activity-desk/) | Check practice materials | `classroom-activity-desk@bot-drawer` |
| [Client Revision Desk](plugins/client-revision-desk/) | Manage creative handoffs | `client-revision-desk@bot-drawer` |
| [Club Tournament Desk](plugins/club-tournament-desk/) | Plan fixtures and audit scores | `club-tournament-desk@bot-drawer` |
| [Craft Fair Desk](plugins/craft-fair-desk/) | Plan and count market stock | `craft-fair-desk@bot-drawer` |
| [Creator Campaign Desk](plugins/creator-campaign-desk/) | Check briefs, links and posts | `creator-campaign-desk@bot-drawer` |
| [Exam Practice Desk](plugins/exam-practice-desk/) | Review mistakes and rehearse | `exam-practice-desk@bot-drawer` |
| [Guest List Desk](plugins/guest-list-desk/) | Plan people, rooms and shifts | `guest-list-desk@bot-drawer` |
| [Interview Practice Desk](plugins/interview-practice-desk/) | Prepare credible examples | `interview-practice-desk@bot-drawer` |
| [Maker Order Desk](plugins/maker-order-desk/) | Check orders, stock and quotes | `maker-order-desk@bot-drawer` |
| [Order Dispatch Desk](plugins/order-dispatch-desk/) | Check a shipment before pickup | `order-dispatch-desk@bot-drawer` |
| [Photo Delivery Desk](plugins/photo-delivery-desk/) | Match selects to final files | `photo-delivery-desk@bot-drawer` |
| [Print Batch Desk](plugins/print-batch-desk/) | Cost and plan 3D print jobs | `print-batch-desk@bot-drawer` |
| [Rental Turnover Desk](plugins/rental-turnover-desk/) | Plan a short-stay changeover | `rental-turnover-desk@bot-drawer` |
| [Speaker Cue Desk](plugins/speaker-cue-desk/) | Time talks and podcast edits | `speaker-cue-desk@bot-drawer` |
| [Story Continuity Desk](plugins/story-continuity-desk/) | Find fiction continuity slips | `story-continuity-desk@bot-drawer` |
| [Subtitle Review Desk](plugins/subtitle-review-desk/) | Check captions and timing | `subtitle-review-desk@bot-drawer` |
| [Support Queue Desk](plugins/support-queue-desk/) | Check support logs and replies | `support-queue-desk@bot-drawer` |
| [Team Operations Desk](plugins/team-operations-desk/) | Trace actions and blockers | `team-operations-desk@bot-drawer` |

## What this repository contains

This is the installable marketplace edition of [Bot Drawer](https://github.com/Gout999/bot-drawer). Both client manifests point to the same readable instructions. The skill text comes from the corresponding public ChatGPT download. Trailing spaces are normalized for Git. They contain no MCP server, shell hooks, account integrations or executable tools. Your host controls model access and may apply its own fees.

Use sample data first. Review each plugin and your client's permission prompts before installing. Keep private information out of examples. A model-generated result needs a human check. Installation does not authorize sending messages or changing live records.

You may use and adapt the instructions for your own personal or business tasks. These files are provided as is with AI assistance. This is a publisher-maintained marketplace, independent of OpenAI and Anthropic.

[Checksums](SHA256SUMS) · [Support](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support) · [Terms](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/terms)
