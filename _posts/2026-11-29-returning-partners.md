---
layout: post
title: "Returning Partners: How Do You Know an AI Teammate Actually Remembers You?"
permalink: /blog/returning-partners/
# password: "partners"  # uncomment to turn the password box back on
---

Think about how effortlessly humans keep track of the people we work with. Meet someone new, and within minutes you are gauging how they operate—what they prioritize, how fast they move, where they tend to get stuck—and adjusting your own behavior to match. More importantly, that model doesn’t vanish when the shift ends. If we cook together every Friday and you always take the pots, I’ll head straight for the chopping board without asking. And if we spend a month apart and you suddenly reach for the chopping board on our first shift back, I have to notice, adapt on the fly, and decide whether to update my model of you for next Friday.

Most of multi-agent reinforcement learning—zero-shot coordination, ad hoc teamwork, meta-RL—has gotten very good at studying *first meetings*. Every episode starts with a clean slate, as if every teammate is a stranger you will never see again. Real-world collaboration isn’t like that. Whether it’s a household robot cooking with a family, a warehouse fleet, or an AI coding assistant, partners come back.

That gap is what kicked off this project. Around the same time, [Mon-Williams et al. (2025)](https://papers.nips.cc/paper_files/paper/2025/file/0b8e8bfc40184226888e821620b216c9-Paper-Conference.pdf) showed that a recurrent Overcooked agent can implicitly learn a partner’s task speeds and adapt if those speeds switch mid-game—and in their discussion, they proposed saving and restoring that hidden state when the same partner returned. They left it as future work. I kept thinking about everything that has to happen *between* saving and restoring: after twenty shifts with other people, how does an agent know which memory still applies, and when to stop trusting it?

We set out to study returning partners whose habits drift over time. We quickly ran into a much more basic wall: **even if a teammate plays the exact same way every single time, how do you actually prove an agent remembers what worked with *them*?**

### The short version (what we found)

* **Partner memory is surprisingly easy to fake.** A `431 → 31 → 429` reunion curve can be a brittle specialist doing one fixed job, and losing points when you wipe a network’s memory can just be the cost of losing a "warm" hidden state.
* **High scores and linked memory come apart.** In a single-decision counterfactual test, RL-trained agents beat a memory-equipped baseline across a full lifetime while making almost zero use of *which* past opening went with *which* outcome—even though their own notebooks contained the exact evidence another reader needed.
* **Even when memory works, a look-alike’s notes do most of the job.** On a fresh cast of partners, borrowing a similar-looking stranger’s notebook recovered **82%** of the benefit of a partner’s own record.

---

## Why human partnerships are a useful lens

Cognitive science has spent decades teasing apart what people actually bring back to a reunion—and it gave us the exact controls we needed for AI agents:

* **Shared shorthand:** [Brennan & Clark (1996)](https://web.stanford.edu/~clark/1990s/Brennan.Clark.96.pdf) showed that people stick to descriptions they worked out with a specific partner, even when simpler words would do.
* **Surviving an interruption:** [Galati & Brennan (2010)](https://zenodo.org/records/1034355/files/Galati%26Brennan_2010_JML.pdf) had speakers retell a cartoon to an informed listener, an uninformed listener, and back again—showing that partner-specific knowledge can survive an intervening conversation.
* **Weighing old vs. new evidence:** [Behrens et al. (2007)](https://doi.org/10.1038/nn1954) showed that humans dynamically adjust how much they trust past experience depending on how volatile the environment is.

And [Wilkes-Gibbs & Clark (1992)](https://web.stanford.edu/~clark/1990s/Wilkes-Gibbs.Clark.92.pdf) gave us our favorite warning about misreading a reunion. After a pair worked out names for abstract shapes, they swapped in a replacement whose prior access varied:

| What the replacement had experienced | Mean time on first trial together |
|---|---:|
| Sat beside the director as a silent participant | **70 s** |
| Watched and listened on a monitor | **128 s** |
| Heard the conversation without seeing the figures | **217 s** |
| Came in fresh | **196 s** |

All four rows are *replacements*, yet a silent observer nearly matched an original partner. Separating what belongs to a *specific partnership* from what any well-informed bystander could pick up is the thread running through this entire series.

---

## How to read this series

You can read straight through from the first kitchens to the open questions, or jump straight to the section you care about most.

### Section 1: Why Partner Memory Is Easy to Fake
1. [**Before the drift test, could both cooks do the job?**](/blog/returning-partners/first-kitchens/) — Why you can’t test memory until the team can actually deliver a dish, and how wiping memory can fool you.
2. [**How long should a cook trust an old habit?**](/blog/returning-partners/before-the-kitchen/) — Stripping the problem down to toy games where names are given and stale memories have an exact price.
3. [**What if A just misses one shift?**](/blog/returning-partners/setting-the-kitchen/) — Moving to OvercookedV2 and springing the `431 → 31 → 429` specialist illusion.
4. [**One partner, four kitchens, eleven visitors**](/blog/returning-partners/one-partner-four-kitchens/) — How training distribution and kitchen geometry dictate generalization across the full cast.

### Section 2: Weights vs. Notebooks (and the Single-Decision Test)
5. [**Thirty million steps with someone else**](/blog/returning-partners/two-ways-to-remember/) — Testing memory in *weights* (`A → B → A` continual learning) with PPO, V-trace, CLEAR, and online EWC.
6. [**Who usually works Fridays?**](/blog/returning-partners/who-works-fridays/) — Pivoting to a 10-policy menu and separating "knowing the roster" from remembering a specific shift.
7. [**One shift, two choices**](/blog/returning-partners/single-decision-test/) — **The centerpiece:** re-pairing a single notebook entry (`200 vs. 60`), the leaderboard paradox, and the writer–reader swap.

{% comment %} Section 3 hidden until ready: delete this line and the endcomment line below to show it
### Section 3: Style, Identity, and What’s Next
8. [**Would a look-alike’s notebook do?**](/blog/returning-partners/is-it-you/) — Borrowing a stranger’s notes recovers 82% of the gain, forcing a split between *style*, *identity*, and *relationship*.
9. [**What does remembering a regular cost a stranger?**](/blog/returning-partners/when-to-trust-the-notes/) — Why relative gains over a weak baseline can hide falling absolute scores with newcomers.
10. [**Three experiments I still want to run**](/blog/returning-partners/drift-and-open-questions/) — Why we paused drift, and the three concrete questions I’d pursue next.
{% endcomment %}

### Appendix: Full Experimental Records & CSVs
[September methods & tables](/blog/returning-partners/september-october-tables/) &middot; [October training runs & tables](/blog/returning-partners/october-training-tables/) &middot; [Continual-learning tables](/blog/returning-partners/continual-training-tables/) &middot; [Notebook training & retrieval tables](/blog/returning-partners/record-and-retrieval-tables/)

---

[Start with Part 1: Before the drift test, could both cooks do the job? →](/blog/returning-partners/first-kitchens/)