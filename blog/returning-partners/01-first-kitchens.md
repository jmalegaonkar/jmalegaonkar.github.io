---
layout: post
title: "Before the drift test, could both cooks do the job?"
permalink: /blog/returning-partners/first-kitchens/
---

Before you can ask whether an AI teammate remembers you, you have to answer a much more embarrassing question: **can it even finish a dish?**

When we started turning "someone whose habits change" into an actual Overcooked teammate, we hit a wall almost immediately. It is surprisingly hard to build partners that actually give a learner something worth remembering.

We started with scripted planners—each defined by eleven preferences over kitchen events (filling pots, using counters, delivering soup, sticking to one side of the room)—so we could keep a partner’s identity fixed while varying their habits. We also tried training partners with RL, which produced a classic reward-hacking headache: reward a cook for pickups and drops, and it happily spends the shift picking an onion up and putting it right back down. Even after patching that, we still had to make sure both cooks actually had a distinct job to do.

Once we had a working cast, we ran our first memory tests—and immediately ran into three ways a kitchen experiment can fool you.

---

## 1. The network remembers, but the score doesn’t care

First, we held ten scripted partners’ habits fixed, hid their identities, and compared three cooks: a recurrent PPO agent (128-unit GRU), a causal transformer (seeing its last 400 steps), and a recurrent cook handed the partner’s *true preference vector* directly.

At the boundary between shifts, we trained an external classifier on each cook’s carried state to see if it could name the previous partner *before* the new shift even started:

| Cook | Memory at boundary | Whole-game score | Previous partner decoded |
|---|---|---:|---:|
| Recurrent PPO (GRU) | Carry | 134.73 | **75.4%** |
| Recurrent PPO (GRU) | Reset | 134.92 | 10.3% |
| Transformer | Carry | 170.92 | **92.9%** |
| Transformer | Reset | 169.89 | 10.3% |
| True preferences supplied | Carry | 128.98 | **77.6%** |
| True preferences supplied | Reset | 129.14 | 9.3% |

The internal state and the scoreboard told two completely different stories. A probe could decode the previous partner **75% to 93%** of the time—yet carrying that memory across shifts bought almost zero extra points. Worse, even handing the cook its partner’s true preference vector didn’t help. Where the partner walked and what they picked up gave away enough on the fly that memory had nothing left to do.

---

## 2. You can’t test memory on a job the cook can’t do

Next, we tried pairing partners with complementary roles—say, one who supplies onions and another who only delivers soup. Early PPO policies struggled just to acquire both skills: against a delivery specialist, our cook would wander around holding a plate while the pots stayed empty, leaving nothing for either player to deliver. (Normalizing PPO’s advantages separately per partner type eventually unlocked the skill—jumping from 0/64 successful worlds to 37–48/64.)

A quick pilot in a two-pot kitchen drove the lesson home. In half the worlds, partner `A` used the upper pot; in the other half, the lower pot. We tested an indexed GRU on returning to `A` with its own record retrieved, erased, or swapped for `B`’s:

| Returning to `A` | Retrieved | Erased | Wrong (`B`) record |
|---|---:|---:|---:|
| Upper pot | 22.0 | 22.7 | 20.0 |
| Lower pot | **0.0** | **0.0** | **0.0** |
| Pooled | 10.3 | 10.6 | 9.4 |

Looking only at the pooled row, a small gap around 10 points might look like a subtle memory effect. The lower-pot row shows why it was meaningless: the cook scored **zero** in every condition because it hadn’t learned how to complete a lower-pot delivery in the first place.

---

## 3. Wiping memory can lie

Finally, we took a recurrent PPO cook that *could* handle both roles, froze its weights, and ran a clean matched-history test. Before a final shift with partner `A`, the cook played one of three histories leading into the exact same final kitchen:
* **Relevant (`A → B → A`):** it had met `A` before, then `B`, then `A` again.
* **Unrelated (`C → B → A`):** same experience length, same intervening `B`, but it had never met `A`.
* **Erased:** its recurrent state was wiped right before the final `A`.

On our first 64 test worlds, `A → B → A` had a tempting **+1.46-point** lead in the first 100 steps. Then we ran the exact same frozen cook on **256 fresh worlds**:

| First 100 steps back with `A` | `A → B → A` (Relevant) | `C → B → A` (Unrelated) | Memory erased |
|---|---:|---:|---:|
| Fresh 256-world confirmation | **25.99** | **25.85** | **21.43** |

The partner-specific advantage vanished (`+0.14`, well within noise). Yet wiping memory still cost **4.56 points**.

That single table taught us two things we carried through the rest of the project:
1. **A drop on memory erasure isn’t proof of partner memory.** Unrelated history (`C → B`) gave the exact same boost as relevant history (`A → B`). The cook just performed better with a "warm" hidden state.
2. **The agent was learning on the fly.** Just as prior work on recurrent partner modeling suggests, the cook wasn’t pulling up an old model of `A`—it was reading whoever walked in during the first 25–50 steps of the shift.

<details markdown="1">
<summary>Full 256-world breakdown across all four time windows (25, 50, 100, and 200 steps)</summary>

| Final partner | Steps | Relevant `AB` | Unrelated `CB` | Erased | Relevant − Unrelated [95% CI] | Relevant − Erased [95% CI] |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| all | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| all | 50 | 4.18 | 4.21 | 2.97 | −0.03 [−0.33, +0.26] | +1.21 [+0.72, +1.72] |
| all | 100 | 25.99 | 25.85 | 21.43 | +0.14 [−0.56, +0.82] | +4.56 [+3.10, +5.96] |
| all | 200 | 65.61 | 66.00 | 60.26 | −0.39 [−1.68, +0.85] | +5.35 [+2.88, +7.93] |
| `onion_bot` | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| `onion_bot` | 50 | 9.77 | 10.04 | 6.88 | −0.27 [−1.13, +0.55] | +2.89 [+1.60, +4.22] |
| `onion_bot` | 100 | 45.66 | 45.43 | 38.67 | +0.23 [−1.80, +2.11] | +6.99 [+3.55, +10.43] |
| `onion_bot` | 200 | 116.21 | 117.85 | 105.94 | −1.64 [−5.35, +1.96] | +10.27 [+3.24, +17.19] |
| `deliver_bot` | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| `deliver_bot` | 50 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| `deliver_bot` | 100 | 9.92 | 10.23 | 4.92 | −0.31 [−1.02, +0.39] | +5.00 [+3.71, +6.33] |
| `deliver_bot` | 200 | 23.91 | 23.87 | 19.92 | +0.04 [−0.66, +0.78] | +3.98 [+2.93, +5.08] |
| `all_rounder` | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| `all_rounder` | 50 | 2.77 | 2.58 | 2.03 | +0.20 [−0.12, +0.55] | +0.74 [+0.20, +1.37] |
| `all_rounder` | 100 | 22.38 | 21.88 | 20.70 | +0.51 [−0.12, +1.13] | +1.68 [+0.35, +2.89] |
| `all_rounder` | 200 | 56.72 | 56.29 | 54.92 | +0.43 [−0.78, +1.68] | +1.80 [−0.74, +4.26] |

</details>

---

Before we tried fixing this inside a full 2D kitchen, we stepped back. We needed a stripped-down game where we knew *exact* answers: when memory should help, when a stale memory should hurt, and how much that information is actually worth.

### Sources and further reading

Full per-window tables and external identification probes live in [September methods and full tables](/blog/returning-partners/september-october-tables/). For PPO, see [Schulman et al. (2017)](https://arxiv.org/abs/1707.06347).

---

[← Introduction](/blog/returning-partners/) &middot; [Series outline](/blog/returning-partners/) &middot; [How long should a cook trust an old habit? →](/blog/returning-partners/before-the-kitchen/)