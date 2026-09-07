# AI Dev Tools Zoomcamp — my journey

I joined [DataTalksClub](https://datatalks.club/)'s **AI Dev Tools Zoomcamp 2026**, a free,
cohort-based course on using AI coding agents effectively — not prompt tricks, but a real
workflow: turning a vague idea into a precise spec, breaking it into a backlog, building it with
an agent, and testing the result before trusting it. This wiki is where I'm tracking what I
actually learned, module by module, alongside the code in this repo.

## Course links

- **Course repo:** https://github.com/DataTalksClub/ai-dev-tools-zoomcamp
- **Register / course platform:** https://courses.datatalks.club/register/ai-dev-tools/ ·
  https://courses.datatalks.club/ai-dev-tools-2026/
- **Launch article:** https://aishippingblog.com/p/ai-dev-tools-zoomcamp-2026-starts
- **Video playlist:** https://www.youtube.com/playlist?list=PL3MmuxUbc_hLuyafXPyhTdbF4s_uNhc43
- **Community:** https://datatalks.club/slack.html
- **FAQ:** https://datatalks.club/faq/ai-dev-tools-zoomcamp.html

## Homework 1 — AI-Native Developer Workflow

The assignment starts from one deliberately vague sentence — *"a tool for managing shared
household chores"* — with the actual [Module 1 instructions here](https://github.com/DataTalksClub/ai-dev-tools-zoomcamp/blob/main/cohorts/2026/01-ai-native-workflow/homework.md).
The point isn't Django. It's what happens *before* you write a line of code: turning that vague
idea into something precise enough for a coding agent to build correctly, on the first try.

**What I built:** [`cohorts/2026/01-ai-native-workflow/`](https://github.com/MarioLazo/ai-dev-tools-zoomcamp/tree/main/cohorts/2026/01-ai-native-workflow) —
a Django app that tracks real, recurring chores for my 5 cats (nicknames only — real names stay
private): litter, feeding, bowls, water, two separate medications on their own schedules, and
regular vacuuming for the allergies all that cat hair causes. 17 tests, all passing.

## What I learned

**A coding agent will happily build the wrong thing, correctly.** The module opens with exactly
that lesson: given the same vague prompt, an agent built a perfectly working command-line tool
when a web app was actually needed. The code ran, the tests passed, and it solved the wrong
problem entirely — nothing about the code itself would tell you that. The fix isn't a smarter
model or a longer prompt; it's spending real time on the spec *before* the agent starts typing,
because every assumption it has to make on your behalf is a bet it's making with your time.

**Specifying, planning, building, and testing work best as separate steps**, not one long prompt.
Doing them one at a time is what makes each step cheap to get wrong and cheap to fix.

**The sharper lesson, learned by actually redoing my own first draft:** my first pass at this
homework was a generic, buildable, entirely reasonable single-household chore list — and it
never would have surfaced the one design decision that actually mattered. It took a real
constraint (5 cats, two of them on their own medications, a fountain water bowl that doesn't need
daily attention) to force the spec to account for *recurring* chores instead of one-off ones. A
plausible-sounding example and a real one aren't the same exercise — the real one asks more of
you, and that's exactly where the useful design decisions hide.

## More detail

The full spec, backlog, and build notes live in the repo itself:
[`_docs/plan.md`](https://github.com/MarioLazo/ai-dev-tools-zoomcamp/blob/main/cohorts/2026/01-ai-native-workflow/_docs/plan.md) ·
[`backlog.md`](https://github.com/MarioLazo/ai-dev-tools-zoomcamp/blob/main/cohorts/2026/01-ai-native-workflow/backlog.md) ·
[module README](https://github.com/MarioLazo/ai-dev-tools-zoomcamp/blob/main/cohorts/2026/01-ai-native-workflow/README.md).
