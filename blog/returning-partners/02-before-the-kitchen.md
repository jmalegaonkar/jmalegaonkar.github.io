---
layout: post
title: "How long should a cook trust an old habit?"
permalink: /blog/returning-partners/before-the-kitchen/
# password: "partners"  # uncomment to turn the password box back on
---

In the first version of this project, we took the easiest shortcut we could: **we gave every teammate a name tag.**

If the agent already knows *who* walked in, the problem boils down to something clean and concrete: **how much should you trust your memory of them?** If a teammate has been rock-solid for a month, you should probably act on what you remember. If they change their mind every other shift, blindly trusting yesterday’s habit is a great way to burn dinner.

To put real numbers on that trade-off, we stepped out of the full 2D kitchen and built a few stripped-down games where we could calculate the exact value of a memory.

---

## 1. Two people with the exact same last shift

Imagine a simple game where a partner tends to play left or right, and matching them earns points. When they walk back in, you can either commit immediately or pay a small cost to watch one play first.

Now suppose two familiar teammates return, and their *most recent* shift gave you the exact same evidence. The only difference is their older history: one has been steady for weeks, while the other constantly switches sides.

We held the latest visit fixed and **swapped the preceding 31 visits** between the two partners. With genuine histories, a decision rule using a learned model of the partner’s habits almost always paid to double-check the volatile teammate and trusted the steady one. Swapping their older histories completely flipped those choices, making the genuine history worth about **4 points per return** on those matched pairs.

---

## 2. When stale memory is worse than forgetting

Next, we let habits drift while you were off working with other people. Every time *anyone* finished a shift, everyone else’s preference could take a small random step, so a longer absence meant a staler memory.

In a volatile setting with 32 visits per partner (scoring the first five blind rounds):
* A **drift-blind** model that assumed nobody ever changed scored **0.87 points below** starting fresh.
* A **drift-aware** model scored **1.20 points above** starting fresh.

Stale memory really can be worse than amnesia. But a separate, steadier three-person game gave us a sharp warning about reading too much into headline scores. There, an RL agent with a separate memory per person captured **99.8%** of the exact reference model’s gain over starting fresh. Impressive, until we checked a much simpler reference that assumed *one common drift rate for everyone*, which already captured **98.8%**. From the score alone, it would have been easy to credit the learner with figuring out who was fickle, when simply remembering each person’s last side explained almost everything.

---

## 3. Bringing the trade-off back to a small kitchen

When we put a learned preference model back into a working kitchen (where a partner preferred handing off on one side), the exact same tension showed up in real dishes. Across 64 lifetimes, carrying the record instead of erasing it:
* **Gained +3.5 points** per return when the partner hadn’t changed.
* **Cost −5.6 points** per return when they had.

Then we added one more realistic option and watched the economics flip. In a kitchen where a partner used a private signal to indicate an order, we let the cook spend a little time **asking for clarification**. On a ten-point scale, modeling how the signal’s meaning might drift earned just **+0.08** (95% CI `−0.01` to `+0.16`). Simply letting the cook *ask* earned **+0.98**.

Sometimes the smartest response to an uncertain teammate isn’t a fancier Bayesian filter. It’s just asking what they meant.

---

## Why we paused drift

At this point, we had six different ambitions tangled into one project: **reusing** a past habit, **associating** it with the right person, **accumulating** evidence across visits, **revising** a belief when someone changed, **preserving** everything else, and **transferring** to new crews.

Worse, the rate at which partners drifted was a number *we* were making up. What realistic drift rate could we actually defend?

So we made a clean cut: **freeze the partners’ habits.** Instead of guessing how fast people change, we could test a much simpler moment: suppose `A` usually works with you, `B` covers a single shift, and then `A` walks back in. Even if nobody changes at all, what survives that one interruption?

### Sources and experiment records

For the human volatility result behind our steady and changeable partners, see [Behrens et al. (2007), Learning the Value of Information in an Uncertain World](https://doi.org/10.1038/nn1954). The matched-pair controls, fitted-belief runs, and live-kitchen results are collected in [September methods and tables](/blog/returning-partners/september-october-tables/).

---

[← Before the drift test, could both cooks do the job?](/blog/returning-partners/first-kitchens/) &middot; [Series outline](/blog/returning-partners/) &middot; [What if A just misses one shift? →](/blog/returning-partners/setting-the-kitchen/)