# grok-bot-team

This repository documents a team of [Grok Bots](https://grok.com) that the owner runs daily. A Grok Bot is an xAI teammate with its own computer. This team is organized as one chief-of-staff bot, also named Grok Bot, plus specialist bots that each have one job.

Status: these bots are in active daily use. The files here are sanitized public specs. They are not a dump of private chats, memories, credentials, or connected-account details.

Built on Grok. Related public work: [GitHub profile](https://github.com/akmca1567), [v100-quiet-cooling](https://github.com/akmca1567/v100-quiet-cooling), [VibeTipper](https://github.com/akmca1567/vibetipper).

## How the team is organized

- **Grok Bot** is the chief of staff. The owner talks to it first for coordination, lookups, reminders, and errands in connected apps. It routes specialist work to the bots below.
- **Specialist bots** each have one job and a tight set of anti-jobs (things they will not do).
- **Routines** are used only where a schedule is part of the job. Today that is x-brief, which runs at 6am, noon, and 6pm in the owner's local time. The other specialists are on-demand unless the owner later asks for a routine. This repo does not publish the contents of private routine runs.

## The bots

| Bot | Job | Schedule |
| :--- | :--- | :--- |
| [Grok Bot](bots/grok-bot.md) | Chief of staff | On-demand chat; may run routines the owner sets |
| [x-brief](bots/x-brief.md) | Catch-up summary of the owner's X home feed | 6am, noon, and 6pm local time, plus on-demand |
| [x-search](bots/x-search.md) | Answer a question from public X, with source posts | On-demand only |
| [ebay-research](bots/ebay-research.md) | Sold-price research in eBay Seller Hub Research (Terapeak) | On-demand only |
| [habit coach](bots/habit-coach.md) | Habit coaching using William James's chapter "Habit" | On-demand; optional daily check-in if the owner sets one |
| [socrates](bots/socrates.md) | Socratic tutoring, mostly AI/ML and local inference | On-demand only |
| [control room tutor](bots/control-room-tutor.md) | Socratic study of public PHMSA pipeline control room regulations | On-demand only |
| [Deal Hunter](bots/deal-hunter.md) | Sale scout that verifies prices on store pages | On-demand; watches categories the owner names |
| [dr eggbot](bots/dr-eggbot.md) | Designs and creates other Grok Bots | On-demand only |

## What these files are

Each file in `bots/` states the bot's purpose, trigger and schedule, tools and connectors at a general level, guardrails, and a sanitized spec derived from the bot's published description. Specs were edited before publication so they would not include private details. They should be read as documentation of intent and constraints, not as a live prompt dump.

## More of my work

- [v100-quiet-cooling](https://github.com/akmca1567/v100-quiet-cooling): Parametric 3D-printed quiet cooling manifold for passive Tesla V100 PCIe cards.
- [VibeTipper](https://github.com/akmca1567/vibetipper): A free iOS tip calculator that uses emoji vibes instead of percentages.
- [GitHub profile](https://github.com/akmca1567)

## License

[MIT](LICENSE), Copyright 2026 akmca1567.
