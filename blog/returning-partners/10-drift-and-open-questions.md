---
layout: post
title: "Three experiments I still want to run"
permalink: /blog/returning-partners/drift-and-open-questions/
# password: "partners"  # uncomment to turn the password box back on
published: false  # Section 3: delete this line to make the page public
---

Our original intuition about drifting habits still makes sense to me: people really do change while you’re apart.

So why did we pause the grand drift experiment? Because when we actually built teammates that changed, the signal turned out to be *too* loud.

We took three successive training checkpoints from our continual-learning runs and treated them as versions of the same teammate: first after learning one job, then another, then the first again. Staying with the old response after a switch was brutal, costing **244–329 points** in a single game. Yet across all six training runs, you could tell an unchanged teammate from a changed one after a single game’s score with just **0–0.5% error**. And after a common opening, a controller told which style was active came within **3.7 points** of picking the best response. A bad shift was expensive, but it was far too easy to diagnose. The real drift question needs cases where a careful teammate genuinely has to decide under uncertainty.

That leaves three experiments I still want to run. Each one targets a specific place where our cooks could get the team score right while leaving the deeper question about the partnership unanswered.

---

## 1. Does a cooperating agent remember what worked with *whom*?

Our single-decision replay proved we could flip a choice by changing whose opening went with a past success, and our look-alike test showed that a stranger’s notes could supply **82%** of that value. Next, I’d like to test a setting where two agents actually *work out an agreement* together, and then see which parts transfer to someone else.

* **The setup:** Let a cook work out two small routines with partner `A`, spend shifts with `B` and `C`, and then return to the same job. Tell the cook truthfully who just walked in: sometimes it’s `A`, and sometimes it’s a replacement who learned both routines, only one, or neither.
* **The test:** Give the cook the option to ask a clarifying question at a small cost. Does it act immediately on the part that transfers and double-check only the part in doubt? Score what the team accomplishes *before* the first reply and over the rest of the shift.

Human reference games give a great blueprint for this: [Wilkes-Gibbs & Clark (1992)](https://web.stanford.edu/~clark/1990s/Wilkes-Gibbs.Clark.92.pdf) showed that telling a replacement what the original pair agreed, letting them overhear, and letting them participate all produce very different handoffs. That distinction is worth carrying directly into multi-agent AI.

---

## 2. Can we predict which partnership rehearsal will actually save?

Our 30M-step continual-learning runs gave us a clean way to measure forgetting in network weights, but they left a practical decision untouched.

Suppose you only have enough rehearsal budget to protect one partnership. One is about to lose 100 points, and rehearsal will save 2. Another is about to lose 25 points, and rehearsal will save 20. You should spend your budget on the second.

* **The setup:** Start two copies of the same competent cook *before* the first update with partner `B`. Rehearse the old partnership with `A` in one copy, and give the control a matched interaction and compute budget. Measure both what rehearsal saved on `A` and what it cost on `B`.
* **The test:** Train a forecaster on unseen partner pairs to allocate a fixed rehearsal budget, and see if it beats spreading rehearsal uniformly. [Jin & Ren (2024)](https://arxiv.org/abs/2402.01865) explored forecasting which examples a language model is about to forget; for cooperative teams, I want that forecast denominated in **preventable points of cooperation**, with the current partner’s score right on the bill.

---

## 3. When is a future reunion worth spending something on today?

In our menu-of-10 experiments, an ordinary record grew more valuable with every reunion, yet every deliberate exploration rule we tried tied ordinary play or lost points. That points to a clean distinction: wanting yesterday’s information once it’s free is easy. **Would a cook give up a dish *today* just to learn something for next Friday?**

* **The setup:** Hold the cost of trying an unfamiliar division of labor and the number of future shifts fixed. Vary only *whom* those future shifts are with: the same teammate, a stranger known to share that teammate’s convention, or a completely independent stranger. Tell the cook its prospects before it makes its first choice.
* **The test:** Count the points sacrificed on the trial shift against the points gained on every later shift. If the trial pays equally with a look-alike, the cook learned something about a *group*. If knowing you’ll see *this specific person* again changes whether the trial is worth its price, we’ve finally measured a reason to invest in an individual partnership: a multi-agent counterpart to horizon-sensitive exploration in humans ([Wilson et al., 2014](https://pmc.ncbi.nlm.nih.gov/articles/PMC5635655/)).

---

When I picture those two people back in the kitchen on Friday now, I don’t see one problem anymore. I see three distinct moments:
1. **The reunion:** the handoff they can still pull off together.
2. **The absence:** the shifts spent with someone else that might have quietly eroded that skill.
3. **The first shift:** the moment an awkward experiment might have been worth trying, simply because they knew they’d get another Friday.

I want to know what a good teammate does at each of those moments, and now we have a separate, clean experiment for every single one.

### Sources and experiment records

For the handoff, see [Wilkes-Gibbs & Clark (1992), Table 1](https://web.stanford.edu/~clark/1990s/Wilkes-Gibbs.Clark.92.pdf). For predicting forgetting, see [Jin & Ren (2024)](https://arxiv.org/abs/2402.01865). For horizon-dependent exploration, see [Wilson et al. (2014)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5635655/). Our changing-teammate and reunion comparisons are in [Notebook training recipes and results by seed](/blog/returning-partners/record-and-retrieval-tables/).

---

[← What does remembering a regular cost a stranger?](/blog/returning-partners/when-to-trust-the-notes/) &middot; [Series outline](/blog/returning-partners/)