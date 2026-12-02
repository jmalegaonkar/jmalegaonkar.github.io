---
layout: post
title: "Who usually works Fridays?"
permalink: /blog/returning-partners/who-works-fridays/
# password: "partners"  # uncomment to turn the password box back on
---

A month of Friday shifts can teach you two different things.

First, there’s **the roster**: *who* tends to show up on Fridays. Then there’s **the history between us**: *the last time we worked together, things went better when I handled deliveries.*

The challenge is that knowing the roster can improve a cook’s score even if it remembers nothing about what happened during your last shift together.

---

## 1. Knowing the roster is a huge shortcut

The roster mattered as soon as we scaled up to more learned partners. On the simple layout, we trained 40 independent IPPO self-play pairs, 39 of which qualified. By step 100, a classifier using the cook’s observations identified the correct partner among all 39 pairs only **35%** of the time. But when we limited the candidates to the **three regulars** in that lifetime, it identified the partner in a median of **52 steps**.

Knowing who *might* walk through the door changes what you can infer from the same kitchen. That makes type-based policy selection, such as `PLASTIC-Policy` ([Barrett et al., 2017](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/AIJ16-Barrett.pdf)), an important alternative explanation for apparent partner memory.

To test this directly, we mixed a small group of regular partners with one-time visitors:

* **Knowing the roster in advance** added **20.3 points per game** compared with treating all candidates as equally likely.
* **Learning the roster from play** added **10.5 points**. Three newly fitted models gained **15.5 to 18.8 points** on returns after an intervening partner.

Still, none of the roster models met our threshold across the *full* schedule. A strong prior about regulars can lead the cook astray when a stranger walks in.

---

## 2. A new setup: choosing from 10 fixed policies

To test whether a cook could remember something specific about a partner, rather than just who usually works Fridays, we changed the task.

We fixed a menu of **10 pre-trained cooking policies**. Each shift then followed the same sequence:

1. A fixed policy played the first **50 steps**, giving every candidate response the same opening.
2. The cook chose **one of the 10 policies** to play the remaining 350 steps.
3. The cook recorded `(opening, chosen response, whole-game score)` in a notebook.

The cook saw only the score from the response it chose. As evaluators, we could play out *all 10* possible endings from the same opening.

*(One important limitation: the menu was not enough on its own. Starting from step zero, it included a policy that met our competence threshold for only **3 of 10** new partners. For one of those partners, it cleared the threshold by just 1.7 points. Even the best choice from the menu could still make for a mediocre teammate.)*

---

## 3. What can one ordinary shift teach the cook?

Before testing whether a cook could recognize a partner on its own, we measured what it could learn from an ordinary shift when the evaluator *supplied* the correct link:

* **After one ordinary shift:** The cook played one game with each of three partners, then one regular returned for shift 4. When the evaluator identified which earlier note belonged to that partner, the cook scored **12.0 points more** than it did using only the current opening. Even one shift left useful information behind.
* **Over repeated reunions:** In a simpler schedule, the cook met the same partner repeatedly, with no interruptions and the evaluator supplying the link. This showed how the value of those records grew over time:

| What the cook could consult | 1st meeting | 5th | 10th | 20th |
|---|---:|---:|---:|---:|
| **This partner’s ordinary past games** | 11.7 | **51.0** | **81.5** | **93.5** |
| Today’s opening alone | 11.7 | 11.9 | 14.2 | 13.1 |
| Another partner’s games | 11.7 | 5.3 | 1.1 | −2.7 |

*(We also tested whether expecting to see a partner again made it worthwhile to sacrifice points early while exploring an unfamiliar response. None of the exploration rules we tried, including bonuses and noise, outperformed ordinary play. They lost 4–5 points per game with a new group of partners. A poor result already gave the cook a reason to try a different response next time.)*

---

## 4. Removing the name tags

Finally, we removed the evaluator’s help. Three regular partners returned ten times each, while one-time visitors appeared once. The cook had no name tags to identify anyone.

On a new group of nine qualified partners, a hand-built rule weighted past outcomes by how similar the openings were. On later returns, it scored **16.4 points more** than a model that pooled all past outcomes.

We now had a setup where matching past openings with their outcomes improved performance. The next question was **whether an RL or supervised agent, trained in this setting, would learn those connections or rely on a shortcut.**

### Sources and experiment records

For type-based policy reuse, see [Barrett et al., "Making Friends on the Fly."](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/AIJ16-Barrett.pdf) Full reunion curves and training details are available in ["All Reunion Curves" (CSV)](/assets/returning-partners/tables/all-reunion-curves.csv) and ["Notebook Training Recipes and Results by Seed."](/blog/returning-partners/record-and-retrieval-tables/)

---

[← Thirty million steps with someone else](/blog/returning-partners/two-ways-to-remember/) &middot; [Series outline](/blog/returning-partners/){% comment %} &middot; [One shift, two choices →](/blog/returning-partners/single-decision-test/){% endcomment %}
