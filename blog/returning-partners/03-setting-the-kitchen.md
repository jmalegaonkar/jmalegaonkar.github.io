---
layout: post
title: "What if A just misses one shift?"
permalink: /blog/returning-partners/setting-the-kitchen/
# password: "partners"  # uncomment to turn the password box back on
---

Once we froze our partners’ habits, the question got much simpler: **what actually survives a single interruption?**

If you work with teammate `A`, cover one shift with `B`, and then `A` walks back in, how much of your shared rhythm is still there?

---

## First, a sanity check with five levers

Before stepping back into a 2D kitchen, we tested the `A → B → A` interruption in the cleanest possible setting: a five-lever coordination game. You and a partner pull simultaneously, earning a point whenever you match. Each partner has a hidden favorite lever they pull 70% of the time, and you only get four pulls together. On the very first pull when someone returns, they haven’t given you any new information yet, so remembering their favorite is the only way to beat guessing.

With 16 partners marked by arbitrary tags, a learner with a separate memory slot per tag scored **0.687 per pull** on returns after working with someone else, matching the theoretical optimum to three decimal places. Starting each encounter fresh scored **0.455**.

A tag gave away nothing about a partner’s favorite lever, yet it solved half the problem for the agent: it told the learner *which memory drawer to open*. Strip those tags away in a real kitchen, and the cook has to act while figuring out who is standing across the counter.

*(We also briefly tested a second kind of return: the Diplomacy-style case where a single partner cooperates, switches tactics, and switches back, so `A` and `B` are modes rather than people. In our scripted kitchens, though, a cook could read the new role fast enough from opening moves that recognizing a returning mode barely had time to save a meal.)*

---

## Moving to OvercookedV2 and the Specialist Illusion

To test returning partners in a real cooperative task, we moved to **OvercookedV2** ([Gessler et al., 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/9d521f48cd3a9b218290a274af16905a-Paper-Conference.pdf)). Original Overcooked ([Carroll et al., 2019](https://arxiv.org/abs/1910.05789)) is a classic ad hoc teamwork benchmark, but Gessler and colleagues showed that training on a broader set of kitchen states removes much of its apparent zero-shot coordination difficulty. OvercookedV2 gives us tighter control: a two-cell view radius, randomized starts, dynamic recipes, and a 20-point penalty for wrong deliveries.

We built a cast of eleven scripted partners, including `onion_bot`, who only fills pots and never plates or delivers. Then we ran a simple test: train a recurrent PPO cook alongside `onion_bot`, freeze its weights, and play an `A → A → B → A` sequence (two 400-step shifts with its usual partner, one shift with a substitute, and one shift back), carrying its recurrent state across all four shifts.

On the asymmetric kitchen, the scores looked like a textbook demonstration of partner memory:

| Shift (asymmetric kitchen) | Team points |
|---|---:|
| First shift with usual partner (`A`) | 428.8 |
| Second shift with usual partner (`A`) | 430.6 |
| Substitute takes over (`B`) | 31.2 |
| Usual partner returns (`A`) | 428.8 |
| **Control: substitute `B` from a fresh start** | **31.9** |

The first four rows practically write their own headline: *the cook drops from 431 to 31 with a stranger, then snaps straight back to 429 when its teammate returns!*

The fifth row is why you should never trust a reunion curve without a fresh-start control. Meeting the substitute from scratch (with memory completely wiped) scored **31.9**. The cook wasn’t remembering `onion_bot` across an interruption. Because it had only ever trained with a partner that filled pots, it had learned one fixed routine (plate and deliver) and kept running it regardless of who walked in.

---

## Two sides of the counter

Training against a *diverse* cast of partners changed the picture and revealed a trade-off that is easy to miss if you only score the returning regular.

In the cramped kitchen, we trained a cook that met different partners and also learned to predict its teammate’s next action. Across three training seeds, carrying recurrent state helped a returning partner **11–21 points more** than it helped a newcomer. 

But look at the shift from the interrupting stranger’s point of view: **that stranger scored 13–29 points worse** than if the cook had met them fresh. A cook that stubbornly expects its old teammate can be a frustrating coworker for whoever shows up next.

Combine that with our earlier matched-history check, where wiping state cost **4.56 points** over the first 100 steps, while swapping `A` for an unrelated partner `C` cost only **0.14 points** ([full windows and probes](/blog/returning-partners/september-october-tables/)), and the evaluation lesson gets sharp: whenever a cook brings something back from an earlier shift, you have to ask both *which part* of that history mattered and *who* paid for it.

That still left an open question about our specialist illusion. That `431 → 31 → 429` curve was just one substitute on one layout. What happens when you test both `onion_bot` and `all_rounder` specialists against all eleven visitors across all four kitchens? That’s next.

### Sources and experiment records

For the lever-game specification and full results, see [the lever experiment report (PDF)](/assets/returning-partners/tables/october-lever-experiments.pdf) and [September methods and tables](/blog/returning-partners/september-october-tables/). The full four-layout sweep is in [One partner, four kitchens, eleven visitors](/blog/returning-partners/one-partner-four-kitchens/). For the Overcooked environments, see [Carroll et al. (2019)](https://arxiv.org/abs/1910.05789) and [Gessler et al. (2025), OvercookedV2](https://proceedings.iclr.cc/paper_files/paper/2025/file/9d521f48cd3a9b218290a274af16905a-Paper-Conference.pdf).

---

[← How long should a cook trust an old habit?](/blog/returning-partners/before-the-kitchen/) &middot; [Series outline](/blog/returning-partners/) &middot; [One partner, four kitchens, eleven visitors →](/blog/returning-partners/one-partner-four-kitchens/)