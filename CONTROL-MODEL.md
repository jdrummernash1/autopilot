# The control model

## Principles

- **The person steers, the assistant obeys, between items.** Settings are re-read before every item and every build.
  A change takes effect within minutes, never mid-step.
- **Stop at a clean point.** At a stop line the assistant finishes what it started (built, checked, deployed, saved),
  records where it is, and schedules itself to resume after the usage window resets.
- **Nothing personal in the status.** The status is readable by anyone who can open the page: states, numbers and
  short work descriptions only.
- **Only the owner can write settings.** The store rejects settings writes from anyone else.
- **Defaults are safe.** A missing or unreadable settings document means the defaults below, never "run harder".

## `control/settings` (written by the person, through the panel)

| Key | Type | Default | Meaning |
|---|---|---|---|
| `auto` | boolean | true | Keep working through the backlog without asking. |
| `pauseUntil` | local date-time text, or empty | empty | Do not start new work before this time; resume automatically. |
| `weeklyStop` | number 10 to 100 (step 5) | 50 | Clean stop at this share of the weekly usage limit. |
| `credits` | boolean | true | Allow continuing on paid credits past plan limits (checkpoints at 50% and 80%, stop at 95%). |
| `creditStop` | number text, or empty | empty | Dollars of credits to spend this month; empty means 95% of the monthly limit. |
| `ctxSwitch` | number 0 to 90 (step 5) | 50 | Hand off to a fresh chat when the current one is this full; 0 turns it off. |
| `order` | `easiest`, `bugs`, `home`, `oldest` | `easiest` | Work order through the backlog. |
| `next` | text | empty | A backlog item to start right after the current step. |
| `notes` | text | empty | Free notes the assistant keeps in mind. |
| `requests` | map of request name to time | empty | One-tap jobs asked for (`importIdeas`, `backup`, `publishDocs` in the template). The assistant clears each when done. |
| `updatedAt` | milliseconds | set on save | When the person last saved. |

Fixed rule: the 5-hour usage window always stops at 95%, unless credits mode covers it.

## `control/status` (written by the assistant)

| Key | Type | Meaning |
|---|---|---|
| `at` | milliseconds | When the report was written (the page shows "reported N min ago"). |
| `build` | text | Current build or version. |
| `h5`, `weekly` | percent | Usage of the 5-hour window and the weekly limit. |
| `creditsLeft`, `creditsSpent`, `creditsPct` | numbers | Credits remaining, spent this month, and percent used. |
| `apiTotal`, `retailTotal` | numbers | Optional cost views. |
| `open`, `bugs` | numbers | Open backlog items and bugs left. |
| `agents`, `agentList` | number, list of text | Helpers running now, and their short names. |
| `doing`, `nextRun` | text | What it is doing and when the next scheduled run starts. |
| `shipped` | list of text | What shipped today. |
| `ai` | list of `{name, model, jobs, tokens, pct5h, free, cost}` | Per-helper usage today. |

## The assistant's loop

1. Read `control/settings`. If `auto` is off or `pauseUntil` is in the future, report and wait.
2. Pick the next item: `next` if set, otherwise by `order`.
3. Before starting, check the usage meters against the stop lines. At a stop line, finish cleanly, report, schedule the
   resume, and stop.
4. Do the item. Run the quality checks. Deploy or save.
5. Write `control/status`. Handle any `requests`, then clear them.
6. Go to step 1.

## Adapting it

Any assistant that can read and write one small document store can use this model. Keep the settings document tiny,
keep every key optional with a default, and keep the status free of personal details.
