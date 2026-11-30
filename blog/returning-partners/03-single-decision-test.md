---
layout: post
title: "3. The Single-Decision Test: 200 vs. 60"
permalink: /blog/returning-partners/single-decision-test/
# password: "partners"  # uncomment to turn the password box back on
---

Once we froze the cooking skills into a 10-policy menu, we could finally ask a sharp question: **when a familiar teammate walks back in, is the agent actually using the connection between *who opened this way* and *what worked last time*?**

Imagine the cook's notebook as a stack of index cards. Every shift adds one card with three fields: the 50-step **opening** the teammate played, the **response** the cook chose, and the **score** the team earned. Suppose response 4 worked yesterday. Even a cook that completely forgot *whom* it played with might still try response 4 today simply because 4 tends to pay well.

That gives us three distinct ways to edit the notebook before a decision:

* **Erase it:** throw the cards away (the cook loses all past outcomes).
* **Pool it:** keep the responses and scores, discard the openings (the cook only knows which responses tend to pay on this rotation).
* **Re-pair it:** keep the exact same `(response, score)` pairs, but swap which past opening each pair is attached to.

*(A quick methodological note we learned the hard way: **pooled history**, not shuffled history, is the fair baseline for measuring what a link is worth. Shuffling actively attaches wrong outcomes to matching openings, which drags a retrieval rule below pooling, so comparing intact vs. shuffled mixes the benefit of right links with the penalty of wrong ones.)*

## One Shift, Two Choices

If you re-pair a cook's notes across an entire lifetime, a different choice on shift 5 changes the evidence the cook collects on shifts 6 through 20. To isolate the link itself, we ran a **single-decision fork**.

We let each controller play 1,200 ordinary lifetimes (mixing three returning regulars with one-off strangers), yielding **13,125 late returns** after an intervening teammate. At each return, we paused the game, froze the genuine history and the current 50-step opening, made a second copy with the past `(response, score)` pairs re-paired to different openings, and scored both choices on the exact same shift. Only the genuine choice ever entered future history.

The very first disagreement in the saved replay makes the intervention concrete. It was the seventh meeting with partner 61 (encounter 23 of lifetime 1):

* With its **genuine notes**, our hand-built similarity-retrieval rule picked **response 3** and earned **200 points**.
* With the **re-paired notes** (same kitchen, same current opening, same past scores), it picked **response 8** and earned **60 points**.

Across all 13,125 forks, keeping those links intact was worth **+19.19 points per return** (`[+17.69, +20.64]`) to the retrieval rule, changing its choice on 39.9% of returns. (A second control that preserved the timeline of responses and rewards while shuffling only the past openings produced the exact same result.)

<!-- TODO: Add your personal take here, e.g., what it felt like seeing the 200 vs. 60 fork, or why this single-decision counterfactual finally gave you a clean ruler for memory. -->

## The Leaderboard Paradox

Next, we ran the exact same test on **24 learned selectors**: GRU and attention networks trained with either PPO or score regression (across fixed and randomized menus, including regression models shown the scores of *all ten* responses during training).

If you only looked at the standard erasure test, you would have declared victory: **erasing the 12 regression learners' records cost them 35 to 49 points** on late returns.

Then we re-paired their records. Across the entire lifetime, re-pairing changed every single learner's score by **less than half a point**. At the single-decision fork, across all **23 learners** that passed our replay check, keeping the links intact was worth between **−0.38 and +0.66 points** (0 of 23 cleared our 10-point criterion).

Here is the twist that stuck with me the most: **on the full lifetime (which includes strangers as well as regulars), the plain PPO selectors scored 75.8–79.2 points per game, beating the retrieval rule's 71.6.**

An agent can top the leaderboard, lose nearly 50 points when you wipe its memory, and still make almost zero use of *what worked with whom*. The learners were using their history as a **slot-popularity tracker**, figuring out which responses generally paid on that rotation, rather than linking outcomes to openings.

<!-- TODO: Drop in your thoughts on the leaderboard paradox: was it surprising that plain PPO beat the retrieval rule overall while ignoring the links? -->

## Who Wrote the Notes, and Who Could Read Them?

There was still one generous excuse for the learners: maybe their own policies had simply never collected useful notes.

So we crossed the **writer** of the notebook with the **reader**. At every return, we handed each learner's genuine history to the retrieval rule, and handed the retrieval rule's history to each learner:

| Controller making the choice | History it reads | Intact score | Benefit from keeping links | Clearing 10-pt bar |
|---|---|---:|---:|---:|
| Retrieval rule | Its own | 83.51 | **+19.19** `[+17.69, +20.64]` | 1 / 1 |
| Learned selector | Its own | 58.03 – 80.76 | **−0.38 to +0.66** | 0 / 23 |
| Learned selector | Retrieval rule's | 58.12 – 80.49 | **−0.35 to +0.73** | 0 / 23 |
| Retrieval rule | Learner's | 77.26 – 80.61 | **+14.16 to +16.71** | **23 / 23** |

The verdict was unambiguous. The learners *were* collecting rich, linkable evidence: the retrieval rule extracted **+14 to +17 points** from the intact links in all 23 learners' notebooks. The learners just weren't reading them, even when handed the retrieval rule's own notes.

And it wasn't an architecture limit. When we trained an attention-based student via **imitation** to copy the retrieval rule's choices (given the exact same inputs), it immediately started using the links, gaining **+19 to +20 points** on validation, and **+20 to +25 points** on a brand-new cast of partners. Because the link's extra value over simple pooling is relatively small and noisy (~8.5–8.8 points once you have a strong opening reader), RL and regression had plenty of incentive to settle for slot popularity instead. Supervised imitation broke that incentive trap.

*(Similar dissociations show up in language agents too: **Min et al. (2022)** showed that in-context examples can still help even when their labels are randomized, and recent multi-agent studies like **Gao et al. (2026)** and **PeerMem (Chu et al., 2026)** use transplanted or shuffled notebooks to separate generic context from partner-specific records.)*

<!-- TODO: Add a quick reflection here if you want, e.g., which of these three (the 35-49 erasure drop, 200 vs. 60, or the writer-reader swap) is the result you'd screenshot first. -->

We finally had a learned agent that genuinely used linked history. Which immediately raised the most skeptical question of the whole project: **was it actually remembering *you*, or just someone who plays like you?**

---

Prev: [2. Two Ways to Remember: Weights vs. Notebooks](/blog/returning-partners/two-ways-to-remember/) &middot; Next: [4. Is It You, or Just Someone Like You?](/blog/returning-partners/is-it-you/)
