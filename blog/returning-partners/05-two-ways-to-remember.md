---
layout: post
title: "Thirty million steps with someone else"
permalink: /blog/returning-partners/two-ways-to-remember/
# password: "partners"  # uncomment to turn the password box back on
---

So far, our `A → B → A` tests kept the cook’s weights frozen and asked what survived in its recurrent hidden state across a single shift. Now we flipped the regime completely: **what if the cook keeps learning while `A` is away?**

Instead of one shift, each letter now meant **30 million environment steps of training** (across 256 parallel kitchens). Partners `A` and `B` were no longer hand-coded bots; they were independently trained RL policies with fixed, genuinely conflicting conventions. Our learner kept updating the exact same network and optimizer continuously across `A → B → A` with no phase restarts and no partner labels. Once it finished with `B`, we froze the weights, wiped the recurrent state, and dropped it into fresh 400-step games with `A` to see what survived in the weights themselves.

---

## 1. Catastrophic forgetting in cooperation

On a conflicting pair on the wide layout (`wide (0, 4)`), a single PPO learner’s scores flipped completely between stints (wrong deliveries can push scores deeply negative):

| When we stopped training | Score with `A` | Score with `B` |
|---|---:|---:|
| After 30M steps with `A` | **198.4** | −168.4 |
| After another 30M with `B` | **−116.9** | **184.9** |
| After another 30M back with `A` | **198.4** | −158.0 |

Either job was completely learnable. Every time the cook mastered the new teammate, the old teammate had a miserable shift.

Was the network simply too small to hold both? Not at all. On `wide (1, 7)`, training with `A` and `B` intermixed for 60M steps scored **167–192** across both partners and seeds. With the exact same total practice split into two sequential blocks, the earlier partner collapsed to **6–49**. (On the harsher `(0, 4)` pair, even joint training was tough: only 1 of 3 joint runs cleared both bars at 90M steps.) The bottleneck wasn't capacity; it was the order of experience.

*(Why we insisted on continuous training: in our first wide-kitchen runs, we passed weights from `A` to `B` but restarted the optimizer, learning-rate, and shaping schedules. All 12 sequential runs forgot `A`, and rehearsing ~262k steps of `A`’s play during `B` saved most of it, lifting `0 → 4` from **−106.2** to **125.8** and `4 → 0` from **−146.0** to **121.2**, vs. ~175 for joint practice. But restarting schedules implicitly signaled the partner switch, and one rehearsal run failed to learn `B` at all (`17.5`). Rebuilding everything as a truly continuous learner kept the comparison honest.)*

---

## 2. Does having met `A` before at least help you relearn faster?

Even if a cook forgets `A` on day one back, surely having worked with `A` before makes it easier to pick back up?

To test that, we ran our matched-history control again, this time comparing `A → B → A` against `C → B → A` across 30M-step training histories (six matched runs per pair: both orders × three seeds):
* On `wide (0, 4)`, an earlier stint with `A` actually **lowered** `A`’s first-return score in all 6 comparisons, by **43.5 points** on average.
* On `simple (0, 5)`, it **raised** the first-return score in all 6 comparisons, by **37.9 points**.
* Neither pair showed a consistent advantage in how fast the cook recovered to `A`’s competence bar.

Prior experience with `A` didn't reliably buy you a faster comeback, and sometimes it left you in a deeper hole.

---

## 3. Throwing continual-learning fixes at the problem

Next, we tested two standard continual-learning remedies against matched **V-trace** controls ([Espeholt et al., 2018](https://proceedings.mlr.press/v80/espeholt18a.html)):
* **CLEAR** ([Rolnick et al., 2019](https://papers.nips.cc/paper_files/paper/2019/file/fa7cdfad1a5aaf8370ebeda47a1ff1c3-Paper.pdf)): mixes live play with replay from earlier encounters and a behavior-preservation loss (processing extra replay data per interaction).
* **Online EWC** ([Kirkpatrick et al., 2017](https://doi.org/10.1073/pnas.1611835114)): given explicit switch announcements and extra play to estimate Fisher information, penalizes moving weights that mattered for the old partner.

We counted how often *both* partners still cleared their competence bars (80% of each partner's library best) right after finishing `B`:

| Training method | Compatible: `simple (0, 7)` | Partly compatible: `wide (3, 4)` | Conflicting: `wide (0, 4)` |
|---|---:|---:|---:|
| **CLEAR** | 6/6 | **6/6** | **0/6** |
| V-trace control (for CLEAR) | 6/6 | 4/6 | 0/6 |
| **Online EWC** | 6/6 | **6/6** | **0/6** |
| V-trace control (for EWC) | 6/6 | 5/6 | 0/6 |

On the partly compatible pair, both replay and weight protection worked cleanly. On the severely conflicting pair, **every single method went 0/6 on immediate retention.**

Those zeros hide an important split, though. On `wide (0, 4)`, EWC lifted `A`’s first-return score by **+22.6 points** on average and recovered to `A`’s bar faster in **5/6** runs. Yet its first-return scores still ranged from **−194 to −124**. That is a cook you can retrain more quickly and still dread working with on your first day back.

*(Two quick sanity checks we also ran before moving on: giving a cook **four earlier reunions** on `wide (1, 7)` (matching total practice and the final stretch with `B`) barely moved the needle, adding just **+0.2** and **+2.3 points** on average despite seed 0 alone looking promising at +20. We also tried carrying this test to a second game, **Hanabi**, but under our predeclared qualification rule (requiring solo and joint competence before testing forgetting), V-trace failed to qualify and recurrent PPO passed 11 of 12 checks, missing the last solo bar by **0.077 points** (`13.832` vs. `13.909`), so we stopped there rather than overclaiming. [Hanabi CSV](/assets/returning-partners/tables/t9_hanabi.csv).)*

---

## The timescale problem

These continual-learning runs left me with a great question about *prevention*: if you only have a limited rehearsal budget, which partnership is actually worth saving?

More importantly, they exposed a **timescale problem** with our original Friday-night scenario. Most real teammates won’t give you 30 million practice steps. They’ll give you **one shift**, and if it goes well, they’ll show up again next week.

To test *that* kind of memory, we had to step out of network weights and give the cook a notebook.

### Sources and experiment records

Per-seed returns, joint controls, threshold sweeps, and compute costs are in [Training recipes and continual-learning tables](/blog/returning-partners/continual-training-tables/). Methods: [Espeholt et al., V-trace](https://proceedings.mlr.press/v80/espeholt18a.html) &middot; [Rolnick et al., CLEAR](https://papers.nips.cc/paper_files/paper/2019/file/fa7cdfad1a5aaf8370ebeda47a1ff1c3-Paper.pdf) &middot; [Kirkpatrick et al., EWC](https://doi.org/10.1073/pnas.1611835114).

---

[← One partner, four kitchens, eleven visitors](/blog/returning-partners/one-partner-four-kitchens/) &middot; [Series outline](/blog/returning-partners/) &middot; [Who usually works Fridays? →](/blog/returning-partners/who-works-fridays/)