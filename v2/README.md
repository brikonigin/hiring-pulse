# Hiring Pulse 2.0

**[Try the 2.0 demo](https://brikonigin.github.io/hiring-pulse/v2/)** · [Version 1.0 demo](https://brikonigin.github.io/hiring-pulse/) · [1.0 write-up](../README.md)

Runs on invented data with no setup. Source: [`index.html`](index.html).

## Why 2.0

Version 1.0 put everything in one place for the person running hiring, usually the recruiter or Head of People. It answered "What needs to happen this week across all roles?"

In practice, most of the delays it found sat with hiring managers and interviewers. Those people opened a team-wide dashboard, had to filter it down to themselves, and still had to work out what they personally owed. 2.0 starts from their side. Each hiring manager gets a short list of what is waiting on them, and their roles appear in the steps they actually run.

## Who it's for

- **Hiring managers and interviewers**, especially people without ATS seats. They choose their name once and the page opens on their own to-dos.
- **Teams where every role has its own interview loop.** An engineering loop with a take-home and a sales loop with a mock call can still be compared.
- **Companies with always-open roles** (support, sales development), which 1.0 reported as late.
- **The recruiter or People lead still gets every 1.0 view.** 2.0 adds to it and takes nothing away.

If one person runs every role and the roles share a single interview process, 1.0 is simpler and fits fine.

## What's new

| | 1.0 | 2.0 |
|---|---|---|
| Where it opens | Team-wide overview | **My hiring** for a remembered hiring manager, overview for everyone else |
| Hiring manager to-dos | Filter the team view to yourself | Four lists: waiting on feedback, ready for a decision, to schedule, booked. Days turn amber at 3 and red at 7 |
| Hiring managers with several roles | One long page per role | **All your roles at a glance**: one row per role, most urgent first, with time to target, a mini chart of the interview steps and what's waiting on you. Select a role, or its button at the top, to zoom in on its full interview steps and see who is at each one and for how long |
| Interview stages | Every role forced into 7 standard stages | Each role keeps its own steps and names. A stage map rolls them up to the 7 standard stages, so cross-role reports still add up |
| How a step is placed | By round number | By what the step is. A take-home and a system design both count as an exercise round, whatever round they are |
| Always-open roles | Shown as past target | **Evergreen**: no target date, never shown as late |
| Ask box | Keyword questions across the current focus | Can name a role, a hiring manager or a candidate, for example "What is Hiring Manager C waiting on?". Every answer says what it covers and how fresh the data is |

Everything else in 1.0 is unchanged: Needs action, targets and projected fill, drop-off, the fairness views (counts only, groups under 5 suppressed, rejected kept separate from withdrew) and the no-cost ATS data feed.

## Why the changes matter

- **Faster feedback.** Most waiting happens between an interview and a scorecard. Showing hiring managers their own list, oldest first, puts the fix in front of the person who can act on it.
- **Fairer to candidates.** The sooner hiring managers see a waiting candidate, the sooner that candidate hears back.
- **Accurate status.** Evergreen roles no longer drag down on-time numbers. Placing steps by what they are, not by round, stops a 4-round loop and a 6-round loop from being counted differently.
- **Scales without rework.** A new role brings its own loop. Someone adds its rows to the stage map and nothing else changes.

## Measuring it

These are the measures to watch after rollout, against the 1.0 baseline:

- days from interview to submitted feedback (goal: 2 business days)
- share of candidates waiting past the limits
- share of hiring managers who open My hiring each week

Sample files for the new data are in [`sample-data/`](sample-data/).
