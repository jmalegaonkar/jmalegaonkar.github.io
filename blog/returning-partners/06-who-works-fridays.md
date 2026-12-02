---
layout: post
title: "Who usually works Fridays?"
permalink: /blog/returning-partners/who-works-fridays/
# password: "partners"  # uncomment to turn the password box back on
---

There are two very different things you can learn from a month of Friday shifts.

One is **the roster**: *who* tends to show up on Fridays. The other is **a personal record**: *the last time you and I worked together, things went much better when I handled deliveries.*

The tricky part is that simply knowing the roster can boost a cook’s score without it remembering a single useful detail about what actually happened on your last shift.

---

## 1. Knowing the roster is a huge shortcut

We saw how much the roster matters as soon as we scaled up our learned partners. On the simple layout, we trained 40 independent IPPO self-play pairs (39 qualified). A classifier reading the cook’s observations could name the partner out of all 39 only **35%** of the time by step 100. Narrow the candidate pool to just the **three regulars** in that lifetime, and it identified them in a median of **52 steps**.

Knowing who *might* walk through the door completely changes how much you can infer from the exact same kitchen. That is why type-based policy selection, like `PLASTIC-Policy` ([Barrett et al., 2017](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/AIJ16-Barrett.pdf)), is such a serious alternative explanation for apparent partner memory.

When we tested this directly by mixing a small circle of regulars with one-off strangers:
* **Being told the roster** bought **+20.3 points per game** over treating all candidates as equally likely.
* **Learning the roster from play** bought **+10.5 points** (and three newly fitted models gained **+15.5 to +18.8 points** on returns after an intervening partner).

Still, none of those roster models cleared our bar across the *entire* schedule, because a strong prior about regulars can easily misfire when a stranger walks in.

---

## 2. The pivot: freezing skills into a menu of 10

To give the cook something genuinely personal to remember (beyond just who usually works Fridays), we changed the task.

We froze **10 pre-trained cooking policies** into a fixed menu. Now every shift followed a clean rhythm:
1. A fixed policy plays the first **50 steps**, giving every candidate response the exact same opening.
2. The cook picks **one of the 10 menu policies** to finish the remaining 350 steps.
3. The cook logs `(opening, chosen response, whole-game score)` in its notebook.

The cook only ever sees the score of the response it actually picked. We, as evaluators, can play out *all ten* endings from that exact same opening.

*(One honest constraint upfront: the menu itself wasn't magic. Played from step zero, it only contained a policy that cleared our competence bar for **3 of 10** fresh partners, one by just 1.7 points. A cook can pick the best option on its menu and still be a mediocre teammate.)*

---

## 3. What is one ordinary shift actually worth?

Before asking a cook to recognize anyone on its own, we priced what an ordinary shift leaves behind when the evaluator *hands* the cook the right link:
* **After a single ordinary shift:** The cook played one game with each of three partners, then one regular returned on shift 4. Just pointing out which earlier note belonged to that regular earned **+12.0 points** over reading today’s opening alone. Even one ordinary shift left something worth finding.
* **Over repeated reunions:** Playing a simpler schedule of repeated meetings with one partner (no interruptions, evaluator supplying the link) showed how fast that ordinary record compounds:

| What the cook could consult | 1st meeting | 5th | 10th | 20th |
|---|---:|---:|---:|---:|
| **This partner’s ordinary past games** | 11.7 | **51.0** | **81.5** | **93.5** |
| Today’s opening alone | 11.7 | 11.9 | 14.2 | 13.1 |
| Another partner’s games | 11.7 | 5.3 | 1.1 | −2.7 |

*(We also wondered if knowing you’d see someone again would make it worth sacrificing points early to explore an unfamiliar response. Every exploration rule we tested (bonuses, noise) tied or lost to ordinary play, dropping 4–5 points per game on a fresh cast. A bad shift already gave the cook plenty of reason to try something else next time.)*

---

## 4. Taking the name tags away

Finally, we took the evaluator’s help away. Three regulars returned ten times each, strangers came once, and nobody wore a name tag.

On a fresh group of nine qualified partners, a hand-built rule that weighted past outcomes by **opening similarity** scored **+16.4 points above pooled history** on late returns.

We now had a clean setup where matching past openings to past outcomes genuinely paid off. The next question was the big one: **when we train an actual RL or supervised agent in this exact setup, does it use those connections, or does it cheat?**

### Sources and experiment records

For type-based policy reuse, see [Barrett et al., Making friends on the fly](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/AIJ16-Barrett.pdf). Full reunion curves and training details are in [all reunion curves (CSV)](/assets/returning-partners/tables/all-reunion-curves.csv) and [Notebook training recipes and results by seed](/blog/returning-partners/record-and-retrieval-tables/).

---

[← Thirty million steps with someone else](/blog/returning-partners/two-ways-to-remember/) &middot; [Series outline](/blog/returning-partners/) &middot; [One shift, two choices →](/blog/returning-partners/single-decision-test/)