# Subtitle Review Desk

Check reading speed and overlapping captions, calculate a two-point timing correction, compare source and translated cues, and flag terminology differences using a supplied glossary.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/subtitle-review-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/subtitle-review-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> Our brief allows 17 characters per second including spaces. Cue 1 runs from 00:00:02,000 to 00:00:04,000 and has 40 visible characters. Cue 2 starts at 00:00:03,900.

Cue 1 is 20 characters per second. Reduce by six characters for a two-second slot or allow at least 2.353 seconds. The next cue overlaps by 100 ms.

## Skills included

### [Caption Speed Review](skills/caption-speed-review/SKILL.md)

Check supplied captions for overlaps, out-of-order timing, short gaps and reading speed. Use your own delivery limits and see the exact cues that require an editor.

Timing review only. Delivery specifications are user-defined, and an excerpt cannot establish full-program compliance.

### [Subtitle Drift Check](skills/subtitle-drift-check/SKILL.md)

Diagnose a constant offset or gradual drift from two matched points. Test a third point before shifting the entire SRT and flag timing that would fall below zero.

No frame-rate inference or claims of synchronization without independent evidence. No changes to media files.

### [Bilingual Cue Check](skills/bilingual-cue-check/SKILL.md)

Reconcile two subtitle drafts by cue ID, compare time boundaries and list missing, empty, extra or duplicated rows. Keep legitimate splits and merges open for review.

Structural comparisons do not verify the translated meaning or recover absent dialogue. Split and merged cues need human review.

### [Glossary Spot Check](skills/glossary-spot-check/SKILL.md)

Check short bilingual segments against a supplied glossary. Trace missing names, conflicting instructions and possible wording changes to the rows that need a translator.

A term match is a narrow consistency check. Morphology, context and conflicting rules require a translator.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
