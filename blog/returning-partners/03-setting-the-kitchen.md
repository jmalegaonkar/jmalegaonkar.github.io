---
layout: post
title: "What if A just misses one shift?"
permalink: /blog/returning-partners/setting-the-kitchen/
# password: "partners"  # uncomment to turn the password box back on
---

Once we held our partners’ habits fixed, we could ask a more focused question: **what does an agent retain after one interruption?**

Suppose you work with teammate `A`, spend one shift with `B`, and then `A` returns. How much of what you learned about working together carries over?

---

## First, a sanity check with five levers

Before returning to the 2D kitchen, we tested the `A → B → A` sequence in a simpler setting: a five-lever coordination game. You and a partner each pull a lever at the same time and earn a point if you match. Each partner has a hidden favorite that they choose 70% of the time, and you get only four pulls together. On the first pull after a partner returns, they have not provided any new information. To do better than guessing, the agent has to remember that partner’s favorite.

We gave each of 16 partners an arbitrary tag. A learner with a separate memory for each tag scored **0.687 per pull** when a partner returned after an interruption, matching the theoretical optimum to three decimal places. A learner that started fresh each time scored **0.455**.

The tags revealed nothing about a partner’s favorite lever. But they did solve part of the task: the agent knew *which memory to retrieve*. In a real kitchen, there are no tags. The cook has to act while working out who is across the counter.

*(We also briefly tested a different kind of return, inspired by Diplomacy: one partner cooperates, switches tactics, and then switches back. Here, `A` and `B` are modes of the same person, not different partners. In our scripted kitchens, the cook could infer the new role from the opening moves, so recognizing a returning mode had little time to affect the outcome.)*

---

## Moving to OvercookedV2 and the Specialist Illusion

To test returning partners in a cooperative task, we moved to **OvercookedV2** ([Gessler et al., 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/9d521f48cd3a9b218290a274af16905a-Paper-Conference.pdf)). Original Overcooked ([Carroll et al., 2019](https://arxiv.org/abs/1910.05789)) is a standard benchmark for ad hoc teamwork. But Gessler and colleagues showed that training across a broader range of kitchen states removes much of its apparent zero-shot coordination difficulty. OvercookedV2 gives us more control, with a two-cell view radius, randomized starts, dynamic recipes, and a 20-point penalty for wrong deliveries.

We built eleven scripted partners, including `onion_bot`, who only fills pots and never plates or delivers. Then we ran a simple test. We trained a recurrent PPO cook with `onion_bot`, froze its weights, and put it through an `A → A → B → A` sequence: two 400-step shifts with its usual partner, one shift with a substitute, and one shift back with the original partner. The cook carried its recurrent state across all four shifts.

On the asymmetric kitchen, the scores looked like a textbook demonstration of partner memory:

| Shift (asymmetric kitchen) | Team points |
|---|---:|
| First shift with usual partner (`A`) | 428.8 |
| Second shift with usual partner (`A`) | 430.6 |
| Substitute takes over (`B`) | 31.2 |
| Usual partner returns (`A`) | 428.8 |
| **Control: substitute `B` from a fresh start** | **31.9** |

The first four rows seem to tell a clear story: *the cook’s score falls from 431 to 31 with a stranger, then rises to 429 when its usual teammate returns.*

The fifth row shows why a reunion curve needs a fresh-start control. When the cook met the substitute from scratch, with its memory wiped, it scored **31.9**. So the apparent reunion effect did not show that the cook remembered `onion_bot`. It had only trained with a partner who filled pots, so it learned a fixed routine of plating and delivering, then kept following that routine regardless of who walked in.

---

## Two sides of the counter

Training with a *diverse* cast of partners changed the results. It also revealed a trade-off that is easy to miss if you measure only how the returning partner fares.

In the cramped kitchen, we trained a cook to work with different partners and predict their next actions. Across three training seeds, carrying recurrent state improved scores with a returning partner by **11–21 points more** than it did with a newcomer.

But consider the shift from the substitute’s perspective. **They scored 13–29 points lower** than they would have if the cook had met them with a fresh state. A cook that keeps expecting its old teammate can make things harder for whoever arrives next.

This fits with our earlier matched-history check. Wiping the state cost **4.56 points** over the first 100 steps, while replacing `A`’s history with that of an unrelated partner, `C`, cost only **0.14 points** ([full windows and probes](/blog/returning-partners/september-october-tables/)), and the evaluation lesson gets sharp: whenever a cook brings something back from an earlier shift, you have to ask both *which part* of the history mattered, and *who* benefited from it.

We still had one open question about the specialist illusion. The `431 → 31 → 429` curve came from one substitute on one layout. Would the same pattern hold for both `onion_bot` and `all_rounder` specialists, tested against all eleven visitors across all four kitchens? That is what we look at next.

### Sources and experiment records

For the lever-game specification and full results, see [the lever experiment report (PDF)](/assets/returning-partners/tables/october-lever-experiments.pdf) and [September methods and tables](/blog/returning-partners/september-october-tables/). The full four-layout sweep is in [One partner, four kitchens, eleven visitors](/blog/returning-partners/one-partner-four-kitchens/). For the Overcooked environments, see [Carroll et al. (2019)](https://arxiv.org/abs/1910.05789) and [Gessler et al. (2025), OvercookedV2](https://proceedings.iclr.cc/paper_files/paper/2025/file/9d521f48cd3a9b218290a274af16905a-Paper-Conference.pdf).

---

[← How long should a cook trust an old habit?](/blog/returning-partners/before-the-kitchen/) &middot; [Series outline](/blog/returning-partners/) &middot; [One partner, four kitchens, eleven visitors →](/blog/returning-partners/one-partner-four-kitchens/)
