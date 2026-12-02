---
layout: post
title: "One shift, two choices"
permalink: /blog/returning-partners/single-decision-test/
published: false  # delete this line to make the page public
# password: "partners"  # uncomment to turn the password box back on
---

Imagine keeping an index card for every shift. At the top, you jot down what your teammate did during the 50-step opening. Below that, you record the response you chose and the score you earned together.

Now suppose response 4 has worked well all week. Even if you forget *who* you played with, trying it again is a reasonable bet. You don’t need to look at the top half of the card at all.

That is the shortcut we wanted to test. Using our menu of 10 policies, we built a simple retrieval rule that combined a trained opening reader with similarity-weighted history. We evaluated it on late returns with a new cast of 10 partners. A late return meant the cook had met that regular at least five times before, then worked with someone else:

| What the controller had on late returns | Points per game |
|---|---:|
| Current opening alone | 56.7 |
| Opening + pooled history (no links) | 74.7 |
| **Opening + similarity-weighted history** | **83.5** |
| Same retrieval rule, earlier choices/scores re-paired with other openings | 64.7 |

Look at those two gaps:

* **Pooling vs. intact retrieval (`+8.8` points):** Pooling lets the cook track which responses tend to earn high scores. Preserving the links between openings and outcomes adds another **8.8 points**.
* **Intact vs. re-paired (`−18.8` points):** Pairing outcomes with the *wrong* openings hurts even more because it misleads the retrieval rule.

---

## 1. The single-decision fork: 200 vs. 60

There’s a catch when comparing whole lifetimes: a different choice on shift 5 changes what ends up in the notebook on shift 6.

To isolate the value of those links, we **replayed the same decision twice**. At each late return, we paused the game and held the 50-step opening and the genuine notebook fixed. Then we made a second copy of the notebook, re-pairing earlier responses and scores with different openings. We scored both choices on the same shift, but only the choice from the genuine notebook was added to the cook’s future history.

The first disagreement in the saved replay makes the comparison concrete. It came on the cook’s **seventh meeting with partner 61**:

* With its **genuine cards**, the retrieval rule picked **response 3** and earned **200 points**.
* With the **same cards re-paired**, it picked **response 8** and earned **60 points**, on the exact same game.

Across **13,125 late returns** from 1,200 lifetimes, preserving the links changed **39.9%** of the retrieval rule’s choices. It increased the score by **19.19 points per return** (95% CI `17.69–20.64`).

---

## 2. The leaderboard paradox

The bigger question was **whether a trained RL or supervised cook could use the links in its own notebook.**

We trained 24 recurrent (GRU) and attention-based selectors using PPO or score regression. During training, some regression models also saw the scores *all 10* responses would have earned.

By the standard memory-erasure test, the 12 regression learners seemed to rely on their records: **erasing them cost 35–49 points** on late returns.

But when we re-paired the records, the picture changed. For every learner, scrambling which opening went with which outcome changed late-return scores by **less than half a point**. The learners were not using the opening-to-outcome links. They were using their history to track which responses tended to score well overall.

Perhaps the learners had simply collected poor notebooks. To test that, we swapped the notebook **writer** and **reader** at the exact same decision. We ran this test for the 23 of 24 frozen learners that passed our CPU replay check:

| Who made the choice? | Whose notebook? | Points from intact links |
|---|---|---:|
| Retrieval rule | Its own | **+19.19** |
| Learned selector | Its own | **−0.38 to +0.66** |
| Learned selector | Retrieval rule’s | **−0.35 to +0.73** |
| Retrieval rule | Learner’s | **+14.16 to +16.71** |

For all 23 learners, the retrieval rule gained **14 to 17 points** when it read the learner’s notebook. But giving the learners the retrieval rule’s notebook had almost no effect on their scores.

**Across the full lifetime, including shifts with strangers and regular partners, the plain PPO selectors still scored 75.8–79.2 points per game, compared with 71.6 for the retrieval rule.**

So a high overall score, or a drop after memory erasure, does not by itself show that an agent uses partner-specific experience. Here, scrambling the links barely changed performance.

---

## 3. It’s not an architecture limit

Could an attention network learn to use the links? We trained attention-based students to **imitate** the retrieval rule’s choices:

* With **plain imitation**, students gained **19–20 points** from intact links on validation. Adding explicitly re-paired training examples changed the gain by only `0.63` points (95% CI `−0.01 to 1.27`).
* In a follow-up, students also received the opening reader’s predictions. On a new cast of partners, intact links improved their scores by **20–25 points**.

The architecture was capable of using the links. Why PPO and score regression instead learned to track generally successful responses remains an open question.

*(Similar gaps have been reported in language agents. [Min et al. (2022)](https://aclanthology.org/2022.emnlp-main.759/) found that in-context demonstrations still helped when labels were randomized. [Gao et al.](https://arxiv.org/abs/2609.05279) studied transferring a teammate’s notebook from one team to a replacement agent, with different effects depending on the seat.)*

This left us with a central question: **if another partner behaves the same way and their notes lead to the same score, what has the agent learned about *this particular* partner?**

### Sources and experiment records

Full training recipes, response readers, and per-seed results are available in ["Notebook Training Recipes and Results by Seed."](/blog/returning-partners/record-and-retrieval-tables/) The single-decision replay by partner is available as a [CSV](/assets/returning-partners/tables/same-decision-partners-114.csv). The student own-history imitation stage follows [Ross, Gordon, and Bagnell (2011), DAgger](https://proceedings.mlr.press/v15/ross11a.html).

---

[← Who usually works Fridays?](/blog/returning-partners/who-works-fridays/) &middot; [Series outline](/blog/returning-partners/){% comment %} &middot; [Would a look-alike’s notebook do? →](/blog/returning-partners/is-it-you/){% endcomment %}
