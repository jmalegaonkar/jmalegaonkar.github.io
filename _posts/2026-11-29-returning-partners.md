---
layout: post
title: "Returning Partners: How Do You Know an AI Teammate Actually Remembers You?"
permalink: /blog/returning-partners/
# password: "partners"  # uncomment to turn the password box back on
---

We’re constantly building small models of the people we work with. Meet someone new, and within minutes you’re noticing what they prioritize, how quickly they move, and where they tend to get stuck. You adjust your own approach accordingly. That understanding can carry from one shift to the next. If we cook together every Friday and you always take the pots, I’ll head for the chopping board without asking. But if we spend a month apart and you reach for the chopping board when we meet again, I need to notice, adapt, and decide whether to update what I expect from you next Friday.

Multi-agent reinforcement learning has become good at studying *first meetings*, through work on zero-shot coordination, ad hoc teamwork, and meta-RL. But most episodes start from a clean slate, as if every teammate were someone you’d never see again. Real collaboration is different. A household robot may cook with the same family, warehouse robots may work alongside familiar machines, and an AI coding assistant may return to the same team. Partners come back.

That gap is what got this project started. Around the same time, [Mon-Williams et al. (2025)](https://papers.nips.cc/paper_files/paper/2025/file/0b8e8bfc40184226888e821620b216c9-Paper-Conference.pdf) showed that a recurrent Overcooked agent could learn a partner’s task speeds implicitly and adapt when those speeds changed mid-game. They also suggested saving the agent’s hidden state and restoring it when that partner returned, leaving the idea for future work. I kept coming back to what happens *in between*: after twenty shifts with other people, how does an agent know which memory still applies, and when should it stop trusting that memory?

We set out to study partners whose habits change over time. But first we ran into a more basic question: **even if a teammate behaves exactly the same way every time, how can we tell whether an agent remembers what worked with *them*?**

### The short version (what we found)

* **It’s easy to mistake something else for partner memory.** A `431 → 31 → 429` reunion curve can come from a brittle specialist that performs one fixed job. And when a network loses points after its memory is wiped, the cause may simply be the loss of a "warm" hidden state.
* **Strong performance does not necessarily mean an agent is using linked memories.** In a single-decision counterfactual test, RL-trained agents beat a memory-equipped baseline over a full lifetime. Yet they made almost no use of *which* past opening led to *which* outcome, even though their notebooks contained exactly the evidence another reader needed.
* **Even when memory helps, a similar partner’s notes may do most of the work.** With a new set of partners, borrowing a look-alike stranger’s notebook recovered **82%** of the benefit of using that partner’s own record.

---

## Why human partnerships are a useful lens

Cognitive scientists have spent decades studying what people carry from one encounter into the next. Their work gave us useful controls for testing memory in AI agents:

* **Shared shorthand:** [Brennan & Clark (1996)](https://web.stanford.edu/~clark/1990s/Brennan.Clark.96.pdf) found that people keep using descriptions they developed with a particular partner, even when simpler words are available.
* **Surviving an interruption:** [Galati & Brennan (2010)](https://zenodo.org/records/1034355/files/Galati%26Brennan_2010_JML.pdf) asked speakers to retell a cartoon first to an informed listener, then to an uninformed listener, and then back to the first. Their results showed that knowledge specific to a partner can survive an intervening conversation.
* **Weighing old and new evidence:** [Behrens et al. (2007)](https://doi.org/10.1038/nn1954) showed that people adjust how much they trust past experience based on how much the environment changes.

[Wilkes-Gibbs & Clark (1992)](https://web.stanford.edu/~clark/1990s/Wilkes-Gibbs.Clark.92.pdf) offer a useful warning about how easy it is to misread a reunion. After one pair agreed on names for abstract shapes, the researchers introduced replacement listeners with different levels of prior information:

| What the replacement had experienced | Mean time on first trial together |
|---|---:|
| Sat beside the director as a silent participant | **70 s** |
| Watched and listened on a monitor | **128 s** |
| Heard the conversation without seeing the figures | **217 s** |
| Came in fresh | **196 s** |

Every row shows a *replacement*, yet even a silent observer came close to matching the original partner. That result captures the question running through this series: what comes from a *specific partnership*, and what could any well-informed observer pick up?

---

## How to read this series

You can follow the series from the first kitchen experiments through the open questions, or jump to whichever section interests you most.

### Section 1: Why Partner Memory Is Easy to Fake
1. [**Before the drift test, could both cooks do the job?**](/blog/returning-partners/first-kitchens/): Why you can’t test memory until the team can actually deliver a dish, and how wiping memory can fool you.
2. [**How long should a cook trust an old habit?**](/blog/returning-partners/before-the-kitchen/): Stripping the problem down to toy games where names are given and stale memories have an exact price.
3. [**What if A just misses one shift?**](/blog/returning-partners/setting-the-kitchen/): Moving to OvercookedV2 and springing the `431 → 31 → 429` specialist illusion.
4. [**One partner, four kitchens, eleven visitors**](/blog/returning-partners/one-partner-four-kitchens/): How training distribution and kitchen geometry dictate generalization across the full cast.

### Section 2: Weights vs. Notebooks (and the Single-Decision Test)
5. [**Thirty million steps with someone else**](/blog/returning-partners/two-ways-to-remember/): Testing memory in *weights* (`A → B → A` continual learning) with PPO, V-trace, CLEAR, and online EWC.
6. [**Who usually works Fridays?**](/blog/returning-partners/who-works-fridays/): Pivoting to a 10-policy menu and separating "knowing the roster" from remembering a specific shift.
{% comment %} Chapter 7 hidden until ready: delete this line and the endcomment line below to show it
7. [**One shift, two choices**](/blog/returning-partners/single-decision-test/): **The centerpiece:** re-pairing a single notebook entry (`200 vs. 60`), the leaderboard paradox, and the writer–reader swap.
{% endcomment %}

{% comment %} Section 3 hidden until ready: delete this line and the endcomment line below to show it
### Section 3: Style, Identity, and What’s Next
8. [**Would a look-alike’s notebook do?**](/blog/returning-partners/is-it-you/): Borrowing a stranger’s notes recovers 82% of the gain, forcing a split between *style*, *identity*, and *relationship*.
9. [**What does remembering a regular cost a stranger?**](/blog/returning-partners/when-to-trust-the-notes/): Why relative gains over a weak baseline can hide falling absolute scores with newcomers.
10. [**Three experiments I still want to run**](/blog/returning-partners/drift-and-open-questions/): Why we paused drift, and the three concrete questions I’d pursue next.
{% endcomment %}

### Appendix: Full Experimental Records & CSVs
[September methods & tables](/blog/returning-partners/september-october-tables/) &middot; [October training runs & tables](/blog/returning-partners/october-training-tables/) &middot; [Continual-learning tables](/blog/returning-partners/continual-training-tables/) &middot; [Notebook training & retrieval tables](/blog/returning-partners/record-and-retrieval-tables/)

---

[Start with Part 1: Before the drift test, could both cooks do the job? →](/blog/returning-partners/first-kitchens/)