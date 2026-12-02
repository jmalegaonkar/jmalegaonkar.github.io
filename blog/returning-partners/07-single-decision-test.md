---
layout: post
title: "One shift, two choices"
permalink: /blog/returning-partners/single-decision-test/
# password: "partners"  # uncomment to turn the password box back on
---

Imagine keeping an index card for every shift you work. At the top is what your teammate did in the 50-step opening. Underneath is the response you picked and the score you earned together.

Now suppose response 4 has been paying well all week. Even if you completely forget *whom* you played with, trying response 4 again is a perfectly reasonable bet; you don’t even need to look at the top half of the card.

That is the exact trap we wanted to spring. With our 10-policy menu in place, we built a simple hand-crafted retrieval rule (combining a trained opening reader with similarity-weighted history) and scored it on late returns (at least five prior meetings with a regular, right after working with someone else) on a fresh cast of ten partners:

| What the controller had on late returns | Points per game |
|---|---:|
| Current opening alone | 56.7 |
| Opening + pooled history (no links) | 74.7 |
| **Opening + similarity-weighted history** | **83.5** |
| Same retrieval rule, earlier choices/scores re-paired with other openings | 64.7 |

Look at those two gaps:
* **Pooling vs. intact retrieval (`+8.8` points):** Pooling already lets the cook track which responses generally pay. Keeping the right links adds another **8.8 points** on top of that.
* **Intact vs. re-paired (`−18.8` points):** Deliberately attaching outcomes to the *wrong* openings hurts even more, because it actively misleads the retrieval rule.

---

## 1. The single-decision fork: 200 vs. 60

There is a subtle catch with comparing whole lifetimes: a different choice on shift 5 changes what gets written into the notebook on shift 6.

To isolate the link itself, we **replayed the exact same decision twice**. At each late return, we paused the game, froze the current 50-step opening and the genuine notebook, made a second copy with earlier `(response, score)` pairs re-paired to different openings, and scored both choices on the exact same shift. Only the genuine choice ever entered future history.

The very first disagreement in the saved replay makes it concrete: the cook’s **seventh meeting with partner 61**:
* With its **genuine cards**, the retrieval rule picked **response 3** and earned **200 points**.
* With the **same cards re-paired**, it picked **response 8** and earned **60 points**, on the exact same game.

Across **13,125 late returns** (1,200 lifetimes), keeping the links intact changed **39.9%** of choices and earned the retrieval rule **+19.19 extra points per return** (95% CI `17.69–20.64`).

---

## 2. The leaderboard paradox

Now for the real test: **could a trained RL or supervised cook read its own cards?**

We trained 24 recurrent (GRU) and attention-based selectors using either PPO or score regression, including regression models shown what *all ten* responses would have earned during training.

If you only ran the standard memory-erasure test, you’d think they nailed it: **erasing the 12 regression learners’ records cost them 35–49 points** on late returns.

Then we re-paired their records. Across every single learner, scrambling which opening went with which outcome changed late-return scores by **less than half a point**. They weren’t reading the top half of the index cards. They were using their history as a slot-popularity tracker.

Still, maybe the learners had just collected lousy notebooks? To find out, we crossed the **writer** of the notebook with the **reader** at the exact same decision (for the 23 of 24 frozen learners that passed our CPU replay check):

| Who made the choice? | Whose notebook? | Points from intact links |
|---|---|---:|
| Retrieval rule | Its own | **+19.19** |
| Learned selector | Its own | **−0.38 to +0.66** |
| Learned selector | Retrieval rule’s | **−0.35 to +0.73** |
| Retrieval rule | Learner’s | **+14.16 to +16.71** |

Every single one of those 23 learners collected a notebook the retrieval rule could read for **+14 to +17 points**. Yet handing the retrieval rule’s own notebook to the learners did almost nothing.

And here is the twist: **over the whole lifetime (which includes strangers as well as regulars), the plain PPO selectors scored 75.8–79.2 points per game, beating the retrieval rule’s 71.6.**

An agent can win the leaderboard, lose nearly 50 points when you wipe its memory, and still make almost zero use of *what worked with whom*.

---

## 3. It’s not an architecture limit

Could an attention network *ever* learn to read the links? We trained attention students by **imitation** to copy the retrieval rule’s choices:
* **Plain imitation** immediately gained **+19–20 points** from intact links on validation (adding explicitly re-paired training examples only nudged that by `+0.63`, 95% CI `−0.01 to 1.27`).
* In a follow-up where students also saw the opening reader’s predictions, they gained **+20–25 points** from intact links on a brand-new cast.

So the architecture can read the cards just fine. Why PPO and score regression settle for slot popularity instead is still an open question.

*(Similar dissociations show up in language agents too: [Min et al. (2022)](https://aclanthology.org/2022.emnlp-main.759/) found in-context demonstrations still helped when labels were randomized, and [Gao et al.](https://arxiv.org/abs/2609.05279) tested transplanting a teammate’s notebook from another team onto a replacement agent, which helped in one seat and hurt in the other.)*

That brought us to the sharpest skeptical question of the whole project: **if somebody else opens a shift just like you and likes the same division of labor, and their notes buy me the same 200-point dinner, what have I actually learned about *you*?**

### Sources and experiment records

Full training recipes, response readers, and per-seed results are in [Notebook training recipes and results by seed](/blog/returning-partners/record-and-retrieval-tables/). [Download the single-decision replay by partner (CSV)](/assets/returning-partners/tables/same-decision-partners-114.csv). The student-own-history imitation stage follows [Ross, Gordon & Bagnell (2011), DAgger](https://proceedings.mlr.press/v15/ross11a.html).

---

[← Who usually works Fridays?](/blog/returning-partners/who-works-fridays/) &middot; [Series outline](/blog/returning-partners/){% comment %} &middot; [Would a look-alike’s notebook do? →](/blog/returning-partners/is-it-you/){% endcomment %}