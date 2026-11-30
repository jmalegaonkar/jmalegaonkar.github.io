---
layout: post
title: "2. Two Ways to Remember: Weights vs. Notebooks"
permalink: /blog/returning-partners/two-ways-to-remember/
# password: "partners"  # uncomment to turn the password box back on
---

After those first kitchen illusions, an obvious suspicion came up: maybe our scripted bots were just too easy. When we checked how fast an ideal observer could tell our scripted partners apart, it only took a median of **6 steps** on the simpler layout and **16 steps** on the wider one, and even a strong type-based baseline (`PLASTIC-Policy`) only gained about **3%** from carrying memory across episodes. If a partner gives away its entire playbook in the first few seconds, memory barely has a job to do.

So we moved beyond hand-coded bots to more complex, independently trained partners, training a pool of **IPPO self-play** cooks (39 of 40 qualified on our layout) whose habits weren't scripted by hand.

<!-- TODO: Double-check notes on how we transitioned from the scripted/within-episode tests into the 30M-step continual-learning A->B->A regime (and consider splitting the full V-trace / CLEAR / EWC deep dive into its own standalone post). -->

## Memory in Weights: 30 Million Steps With Someone Else

With learned partners in place, we tested a much heavier version of `A → B → A`. Instead of keeping the cook's weights frozen across a few shifts, we let the cook **continually train**: 30 million environment steps with partner `A`, then 30 million with partner `B`, then 30 million back with `A` (no partner labels, no optimizer restarts). At the end of `B`'s stint, we froze the weights, wiped the recurrent state, and dropped the cook back into a fresh 400-step game with `A`.

The forgetting was stark. On one conflicting pair (`wide (0, 4)`), a single learner's scores flipped completely between stints:

| Checkpoint | Score with `A` | Score with `B` |
|---|---:|---:|
| After training with `A` | **198.4** | −168.4 |
| After continuing with `B` | **−116.9** | **184.9** |
| After continuing with `A` again | **198.4** | −158.0 |

And it wasn't because one network couldn't hold both partners. On another pair (`wide (1, 7)`), training with `A` and `B` intermixed for 60M steps scored **167–192** with both, while the same budget in sequential blocks left the earlier partner at **6–49**.

Even the natural fallback (*"surely having met `A` before helps you relearn faster?"*) didn't hold cleanly. Comparing `A → B → A` against a matched `C → B → A` history, earlier experience with `A` actually *lowered* the starting score on `wide (0, 4)` (by **43.5 points** on average) and *raised* it on `simple (0, 5)` (by **37.9 points**), with no consistent advantage in recovery speed on either pair.

Standard continual-learning fixes gave a nuanced, split verdict:

* **Replay (`CLEAR` vs. a `V-trace` control)** and **weight protection (`online EWC`)** worked well on a partly compatible pair (`wide (3, 4)`), where CLEAR kept both partners competent in **6/6** runs (vs. 4/6 for V-trace).
* **On the severely conflicting pair (`wide (0, 4)`), both went 0/6 on immediate retention.** Replay and EWC did help the cook recover *faster* during retraining (e.g., CLEAR cut median recovery from `4.72M` to `1.98M` steps, and EWC raised the initial return by `+22.6` points), but the cook still walked back into `A`'s kitchen scoring deeply negative, and paid a small performance tax with `B` along the way.

The takeaway from weights was clear: **immediate retention, recovery speed, and protecting the current partner don't move together.** *(I'll likely break out the full continual-learning experiments into a separate post; they open up a great question of their own about predicting which partnership a policy is about to forget.)*

<!-- TODO: Add smoother bridge here explaining the pivot from 30M-step weight updates to the menu-of-10 notebook setup. -->

## The Pivot: Memory in a Notebook

Long 30M-step blocks test catastrophic forgetting in network weights. They don't answer the everyday question we started with: **if you work a single ordinary shift with someone, work with strangers in between, and then that person walks back in, can you remember what worked with *them*?**

To isolate that question cleanly, we changed the task. Instead of updating the cook's weights, we froze cooking competence into a **menu of 10 pre-trained policies**. Every game in a lifetime followed a simple rhythm:

1. Watch the teammate for a fixed **50-step opening**.
2. Pick **one of the 10 menu responses** to finish the remaining 350 steps.
3. Log the episode in a notebook: `(opening, chosen response, game score)`.

The cook only ever sees the score of the response it actually picked. We, as evaluators, can play out *all 10* continuations from that exact same 50-step opening. That single design choice gave us something we never had in full-game RL: the ability to pause at a single shift, edit one note in the agent's history, and measure the exact counterfactual cost in team points.

---

Prev: [1. Setting the Kitchen, and Why Memory Is Easy to Fake](/blog/returning-partners/setting-the-kitchen/) &middot; Next: [3. The Single-Decision Test: 200 vs. 60](/blog/returning-partners/single-decision-test/)
