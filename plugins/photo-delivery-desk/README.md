# Photo Delivery Desk

Map client favorites to source files, align a second camera with one reference shot, compare required exports to delivered filenames and check the spread count of a photo book.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/photo-delivery-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/photo-delivery-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> Picks are J-04.jpg, J-07.jpg and J-04.jpg again. J-04.jpg maps to A/0007.CR3. J-07.jpg maps to both A/0010.CR3 and B/0010.CR3.

Three requests, two unique proofs. Queue A/0007.CR3 once. Hold J-07.jpg for the shoot identifier and note the repeated J-04.jpg request.

## Skills included

### [Proof to Original](skills/proof-to-original/SKILL.md)

Map a list of proof filenames back to original photos through a supplied rename log. Catch repeated picks, duplicate proof names and several proofs pointing to one source.

Requires explicit mapping. Filenames do not verify file content, edits or physical availability.

### [Camera Clock Match](skills/camera-clock-match/SKILL.md)

Estimate a constant camera offset from a shared event and apply it to a set of photo timestamps. Cross midnight correctly and test a second observation for clock drift.

A preview for one camera at a time. No metadata writes, time zone conversion or automatic daylight-saving correction.

### [Gallery Manifest](skills/gallery-manifest/SKILL.md)

Compare a promised filename list with an actual gallery export. Identify missing files, unexpected extras, repeated entries and similar names that need a closer look.

Path comparison only. No image or backup integrity tests, deletions or file transfers.

### [Album Spread Budget](skills/album-spread-budget/SKILL.md)

Budget images across hero spreads, storytelling spreads and chapter breaks. Show exactly how many picks need moving or how many extra spreads the design would take.

Checks count constraints, not image quality, print economics or visual composition. Confirm the printer’s rules.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
