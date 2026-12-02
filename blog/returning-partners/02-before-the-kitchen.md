---
layout: post
title: "How long should a cook trust an old habit?"
permalink: /blog/returning-partners/before-the-kitchen/
# password: "partners"  # uncomment to turn the password box back on
---

In the first version of this project, we made one simplifying assumption: **the agent always knew which teammate had walked in.**

If the agent knows *who* has walked in, we can ask a focused question: **how much should it trust what it remembers about them?** If a teammate has been consistent for a month, acting on that history makes sense. If their habits change from shift to shift, relying on yesterday’s behavior could leave dinner unfinished.

To measure that trade-off, we stepped away from the full 2D kitchen and built simpler games where we could calculate the value of memory directly.

---

## 1. Two people with the exact same last shift

Imagine a simple game in which a partner tends to choose left or right, and you earn points for matching them. When they return, you can commit to a choice right away or pay a small cost to watch them play once first.

Now suppose two familiar teammates return, and their *most recent* shift gave you the exact same evidence. The only difference is their older history: one has been steady for weeks, while the other constantly switches sides.

We kept the latest visit the same and **swapped the preceding 31 visits** between the partners. Given their actual histories, a decision rule based on a learned model of each partner’s habits usually paid to double-check the volatile teammate and trusted the steady one. When we swapped the older histories, those choices flipped. On these matched pairs, using the genuine history was worth about **4 points per return**.

---

## 2. When stale memory is worse than forgetting

Next, we let partners’ habits drift while the agent worked with other people. Each time *someone* finished a shift, everyone else’s preferences could shift slightly at random. The longer a partner was away, the staler the agent’s memory could become.

In a volatile setting, each partner appeared 32 times. We scored the first five rounds after each return, before the agent could observe the partner’s choices:

* A model that **assumed habits never changed** scored **0.87 points less** than an agent starting fresh.
* A model that **accounted for drift** scored **1.20 points more** than an agent starting fresh.

Stale memory really can be worse than starting fresh. But a separate, more stable three-person game warned us not to read too much into headline scores. An RL agent with a separate memory for each person captured **99.8%** of the exact reference model’s gain over starting fresh. That sounds impressive, until you compare it with a much simpler reference model. It assumed *the same drift rate for everyone* and still captured **98.8%** of the gain. The score alone might suggest that the agent had learned who was fickle. In fact, simply remembering each person’s last choice explained almost all of the improvement.

---

## 3. Bringing the trade-off back to a small kitchen

We then put a learned preference model back into a working kitchen, where a partner preferred handoffs on one side. The same trade-off showed up in the scores. Across 64 lifetimes, keeping the partner record rather than erasing it:

* **Gained +3.5 points** per return when the partner hadn’t changed.
* **Cost −5.6 points** per return when they had.

Then we added a more realistic option: **asking for clarification**. In this kitchen, a partner used a private signal to indicate an order, and the cook could spend a little time checking what it meant. On a ten-point scale, modeling possible changes in the signal’s meaning earned **+0.08** (95% CI `−0.01` to `+0.16`). Letting the cook *ask* earned **+0.98**.

Sometimes the best response to uncertainty is not a more sophisticated Bayesian filter. It is simply asking what your teammate meant.

---

## Why we paused drift

By this point, we had six goals tangled together: **reuse** a past habit, **connect** it to the right person, **gather** evidence across visits, **update** beliefs when someone changed, **preserve** what stayed the same, and **transfer** what we learned to new teams.

There was another problem: we had chosen the rate of partner drift *ourselves*. What rate of change could we realistically justify?

So we narrowed the question and **held partners’ habits fixed.** Rather than guess how quickly people change, we could study a simpler case: `A` usually works with you, `B` covers one shift, and then `A` returns. If nobody’s habits changed, what would the agent still remember after that interruption?

### Sources and experiment records

The human volatility result that informed our steady and changeable partners comes from [Behrens et al. (2007), "Learning the Value of Information in an Uncertain World"](https://doi.org/10.1038/nn1954). The matched-pair controls, fitted-belief runs, and live-kitchen results are documented in the [September methods and tables](/blog/returning-partners/september-october-tables/).

---

[← Before the drift test, could both cooks do the job?](/blog/returning-partners/first-kitchens/) &middot; [Series outline](/blog/returning-partners/) &middot; [What if A just misses one shift? →](/blog/returning-partners/setting-the-kitchen/)
