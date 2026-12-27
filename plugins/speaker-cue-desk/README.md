# Speaker Cue Desk

Fit a presentation to a hard stop, chair a panel, turn timestamped transcripts into chapter notes and check how inserted or removed audio affects chapter markers.

[Browser tools and ChatGPT ZIP](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/packs/speaker-cue-desk) · [Four example answers](https://github.com/Gout999/bot-drawer/blob/main/examples/speaker-cue-desk.md) · [Help](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/support)

## Use a fictional case first

> Five minutes including a 30-second clip. My script is 610 words and I speak at 120 wpm. No other holds. How much must I cut?

270 seconds and 540 words available. Current duration 335 seconds. Cut at least 70 words or 35 seconds.

## Skills included

### [Talk Time Trimmer](skills/talk-time-trimmer/SKILL.md)

Turn your rehearsal time, slides and fixed pauses into a speaking budget. Get a timed outline, the shortest cuts that preserve your main point and a fallback ending if the room runs late.

Fixed items exceed the slot by 60 seconds before any narration. Do not invent a positive word budget.

### [Transcript Chapters](skills/transcript-chapters/SKILL.md)

Turn a timecoded podcast transcript into a clean chapter list and short episode notes. Each start traces to a supplied cue. Untimed text gets an outline with clearly marked gaps.

No invented timecodes. Return an ordered outline and request the timed source.

### [Podcast Ad Clock](skills/podcast-ad-clock/SKILL.md)

Map clean-master chapter times to an ad-supported episode. Separate fixed breaks from dynamic ad slots, calculate earliest and latest starts when possible, and show where player timestamps stop being reliable.

02:10 is inside replaced audio. 06:00 becomes 05:45. Never add 30 to an already ad-supported time.

### [Panel Chair Notes](skills/panel-chair-notes/SKILL.md)

Build a panel moderator’s cue card. Protect audience questions, rotate who speaks first, prepare natural interruptions and get a recovery plan when one answer runs over.

Name the 4-minute conflict, ask for organizer choice or new time rather than claiming all promises fit.

## Inputs and permissions

Use invented records or remove names, addresses and confidential details. The plugin supplies text instructions with no bundled scripts, hooks or account connections. Your host client, model and enabled tools still have their own permissions and data policies. Use a text-only chat for the example. No separate account or API key is needed by the pack.

If a field is missing, keep it open for human review. A prompt cannot establish that a real task was completed. Check important outputs against the source before acting.

You may use and adapt these instructions for your own personal or business work. Provided as is by GOUT99 with AI assistance.
