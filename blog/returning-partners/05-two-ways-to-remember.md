---
layout: post
title: "Thirty million steps with someone else"
permalink: /blog/returning-partners/two-ways-to-remember/
# password: "partners"  # uncomment to turn the password box back on
---

So far, our `A → B → A` tests kept the cook’s weights fixed and asked what its recurrent hidden state retained across a single shift. Now we changed the setup: **what happens when the cook keeps learning while `A` is away?**

Here, each letter represented **30 million environment steps of training** across 256 parallel kitchens, rather than a single shift. Partners `A` and `B` were independently trained RL policies, not hand-coded bots, and they followed genuinely conflicting conventions. The learner continuously updated the same network and optimizer across `A → B → A`, with no phase restarts or partner labels. After training with `B`, we froze the weights, reset the recurrent state, and tested the cook in fresh 400-step games with `A`. This let us measure what remained in the weights themselves.

---

## 1. Catastrophic forgetting in cooperation

On the `wide (0, 4)` layout, we trained a single PPO learner with a pair of partners whose conventions conflicted. Its scores swung sharply between training stints. Wrong deliveries can push scores far below zero:

| When we stopped training | Score with `A` | Score with `B` |
|---|---:|---:|
| After 30M steps with `A` | **198.4** | −168.4 |
| After another 30M with `B` | **−116.9** | **184.9** |
| After another 30M back with `A` | **198.4** | −158.0 |

The cook could learn either partner’s role. But when it learned to work with the new partner, its performance with the previous one fell sharply.

Was the network too small to support both partners? The results suggest otherwise. On `wide (1, 7)`, interleaving training with `A` and `B` for 60 million steps produced scores of **167–192** across both partners and seeds. With the same amount of practice split into two sequential blocks, scores with the earlier partner fell to **6–49**. The more difficult `(0, 4)` pair was challenging even with joint training: at 90 million steps, only one of three runs cleared both competence bars. The order of experience mattered, though the harder pair also shows that training both partners remained difficult.

*(Why insist on continuous training? In our first wide-kitchen runs, we transferred the weights from `A` to `B` but restarted the optimizer, learning-rate, and shaping schedules. All 12 sequential runs forgot `A`. Rehearsing about 262,000 steps of `A`’s play during `B`’s stint preserved much of that performance: scores rose from **−106.2** to **125.8** for `0 → 4`, and from **−146.0** to **121.2** for `4 → 0`, compared with about 175 under joint training. But restarting the schedules may have signaled the partner switch, and one rehearsal run failed to learn `B` at all, scoring `17.5`. We rebuilt the experiment as continuous training to make the comparison more controlled.)*

---

## 2. Does having worked with `A` before help the cook relearn faster?

Even if the cook performs poorly when `A` first returns, might its earlier experience with `A` help it relearn the partnership more quickly?

To test this, we ran the matched-history control again. We compared `A → B → A` with `C → B → A` across training histories of 30 million steps per phase, using six matched runs for each pair: both orders and three seeds.

* On `wide (0, 4)`, prior training with `A` **lowered** its first-return score in all six comparisons, by an average of **43.5 points**.
* On `simple (0, 5)`, prior training with `A` **raised** the first-return score in all six comparisons, by an average of **37.9 points**.
* Neither pair showed a consistent advantage in how fast the cook recovered to `A`’s competence bar.

Prior experience with `A` did not reliably help the cook recover faster. In some cases, its first return was worse.

---

## 3. Throwing continual-learning fixes at the problem

Next, we tested two standard continual-learning remedies against matched **V-trace** controls ([Espeholt et al., 2018](https://proceedings.mlr.press/v80/espeholt18a.html)):

* **CLEAR** ([Rolnick et al., 2019](https://papers.nips.cc/paper_files/paper/2019/file/fa7cdfad1a5aaf8370ebeda47a1ff1c3-Paper.pdf)) combines live play with replay from earlier encounters and a loss that encourages the agent to preserve its previous behavior. It also processes extra replay data during training.
* **Online EWC** ([Kirkpatrick et al., 2017](https://doi.org/10.1073/pnas.1611835114)) penalizes changes to weights that mattered for the previous partner. In our setup, it received explicit announcements when partners switched and extra play to estimate Fisher information.

After training with `B`, we counted how often the cook still met *both* partners’ competence bars. Each bar was set at 80% of that partner’s best score in the library:

| Training method | Compatible: `simple (0, 7)` | Partly compatible: `wide (3, 4)` | Conflicting: `wide (0, 4)` |
|---|---:|---:|---:|
| **CLEAR** | 6/6 | **6/6** | **0/6** |
| V-trace control (for CLEAR) | 6/6 | 4/6 | 0/6 |
| **Online EWC** | 6/6 | **6/6** | **0/6** |
| V-trace control (for EWC) | 6/6 | 5/6 | 0/6 |

On the partly compatible pair, both replay and weight protection preserved performance. On the severely conflicting pair, **none of the methods retained both partners above their competence bars in any of the six runs.**

The zero retention rate hides a difference between methods. On `wide (0, 4)`, EWC improved `A`’s first-return score by **22.6 points** on average and reached `A`’s competence bar faster in **five of six** runs. But first-return scores still ranged from **−194 to −124**. EWC helped the cook recover, but its performance with `A` remained poor at first.

*(Two additional checks: On `wide (1, 7)`, we gave the cook **four earlier reunions** while matching total practice and the final stretch with `B`. The effect was small, adding an average of **0.2** and **2.3 points**, despite a promising +20 result for seed 0 alone. We also tried the test in **Hanabi**. Under our predeclared qualification rule, which required solo and joint competence before testing forgetting, V-trace did not qualify. Recurrent PPO passed 11 of 12 checks, missing the final solo threshold by **0.077 points** (`13.832` versus `13.909`). We stopped there rather than draw a broader conclusion. The Hanabi results are available in the [CSV](/assets/returning-partners/tables/t9_hanabi.csv).)*

---

## The timescale problem

These continual-learning runs left us with a practical question: if rehearsal time is limited, which partnership should we prioritize preserving?

They also exposed a **mismatch in timescale**. Most real teammates will not give an AI 30 million practice steps. They will work **one shift**, then perhaps return the following week.

To study memory on that timescale, we moved beyond what the network weights retained and gave the cook a notebook.

### Sources and experiment records

Per-seed returns, joint controls, threshold sweeps, and compute costs are in [Training recipes and continual-learning tables](/blog/returning-partners/continual-training-tables/). Methods: [Espeholt et al., V-trace](https://proceedings.mlr.press/v80/espeholt18a.html) &middot; [Rolnick et al., CLEAR](https://papers.nips.cc/paper_files/paper/2019/file/fa7cdfad1a5aaf8370ebeda47a1ff1c3-Paper.pdf) &middot; [Kirkpatrick et al., EWC](https://doi.org/10.1073/pnas.1611835114).

---

[← One partner, four kitchens, eleven visitors](/blog/returning-partners/one-partner-four-kitchens/) &middot; [Series outline](/blog/returning-partners/) &middot; [Who usually works Fridays? →](/blog/returning-partners/who-works-fridays/)
