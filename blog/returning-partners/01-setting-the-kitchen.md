---
layout: post
title: "1. Setting the Kitchen, and Why Memory Is Easy to Fake"
permalink: /blog/returning-partners/setting-the-kitchen/
# password: "partners"  # uncomment to turn the password box back on
---

To study returning partners, we needed an environment where coordination actually matters, where small differences in a teammate's habits change what *you* should do, and where we could run thousands of lifetimes without waiting weeks for results.

The natural starting point was **Overcooked** (Carroll et al., 2019), a two-player cooperative game that has become a standard benchmark for ad hoc teamwork and human–AI coordination. Two cooks share a cramped kitchen, fetch ingredients, cook soups, plate them, and deliver orders for shared points.

The catch is that the original Overcooked turns out to be too easy to solve without genuine coordination. As **Gessler et al. (ICLR 2025)** showed, much of the apparent zero-shot coordination difficulty in classic Overcooked was really a *state-coverage* problem: because the kitchen is fully observable and deterministic, once you expose a standard PPO agent to a broader set of states during training, even plain self-play policies cooperate cleanly across layouts.

That is why we moved to **OvercookedV2**. OvercookedV2 keeps the familiar kitchen mechanics but adds the ingredients that force real coordination:

* **Partial observability:** each cook can only see a small two-cell radius around itself.
* **Stochasticity and dynamic recipes:** starting positions are randomized, and the target recipe changes after every delivery.
* **Real penalties:** correct soups earn +20 points, while delivering the wrong dish costs −20.
* **JAX speed:** running hundreds of kitchens in parallel lets us test full multi-episode lifetimes instead of isolated games.

Before we could ask whether an agent remembers *who* it is cooking with, we also needed teammates worth telling apart. Drawing on event-preference approaches like **Hidden-Utility Self-Play (Yu et al., 2023)**, which parameterizes human-like biases as weights over kitchen events, and classic type-based ad hoc teamwork (**PLASTIC**, Barrett et al., 2017), we built our own cast of eleven scripted cooks. Each partner is defined by a preference vector over kitchen events, giving us distinct personalities to play against: `all_rounder` (does everything), `onion_bot` (only fetches ingredients and fills pots, never plates or delivers), `deliver_bot` (only plates and delivers), `lefty` and `righty`, `passer` (hands items across the counter), and even disruptive ones like `hoarder`, `plater`, and `soup_snatcher`.

**Why the kitchen layout itself matters.** We tested across four OvercookedV2 layouts (`cramped_room`, `asymm_advantages`, `coord_ring`, and `counter_circuit`), and the geometry of the kitchen turned out to be a double-edged sword. On simpler, more open layouts, a single cook can theoretically do almost everything on its own, which removes the pressure to coordinate or remember a teammate at all (a pattern Mon-Williams et al. also saw when a memoryless MLP beat an RNN on their simplest layout). You are only truly forced to rely on partner memory when the layout demands a real division of labor. On the other hand, harder layouts like `coord_ring` and `counter_circuit` introduce a completely separate bottleneck: layout exploration under sparse rewards. On those maps, several of our agents scored **zero** simply because they couldn't solve the layout itself, long before partner memory ever came into play.

With the kitchen and the cast in place, we started running returning-partner tests. Almost immediately, we ran into two illusions that look just like "partner memory" if you aren't careful.

## The Specialist Illusion

We came up with a clean starting test in the kitchen: train a cook with a single partner, then run an `A → A → B → A` sequence: two shifts with its familiar partner, one interruption with a substitute, and then bring the original partner back, carrying the cook's recurrent memory across all four shifts.

We tried this with two single-partner specialists: one trained only with `all_rounder`, and one trained only with `onion_bot`. On `asymm_advantages`, the `onion_bot` specialist produced a curve that, at first glance, looked like a textbook demonstration of partner memory:

| Shift 1 (`A`) | Shift 2 (`A`) | Shift 3 (`B`, substitute) | Shift 4 (`A` returns) | Control: `B` from a fresh start |
|---:|---:|---:|---:|---:|
| 428.8 | 430.6 | 31.2 | 428.8 | **31.9** |

Scores sat at **430.6** with its familiar partner, crashed to **31.2** when the substitute walked in, and snapped right back to **428.8** the moment `onion_bot` returned.

Then we looked at the fifth column: meeting the substitute `B` from a completely fresh start, with memory wiped. The score was **31.9**.

In hindsight, this isn't surprising at all: it's a training-distribution problem, not a memory phenomenon. As prior work in Overcooked has shown (**Carroll et al., 2019**; **Strouse et al., 2021**; **Mon-Williams et al., 2025**), training against a single partner produces a brittle specialist tuned to that partner's exact habits. Because `onion_bot` only filled pots and never delivered, our cook learned one fixed routine (plate and deliver) and never had to adapt. Even on generalization across the cast, the training distribution dictated everything: the `all_rounder` specialist learned on all four layouts (because `all_rounder` scored points on its own) and transferred to any partner whose job overlapped, whereas the `onion_bot` specialist couldn't even get off the ground on the harder `coord_ring` and `counter_circuit` layouts.

The `431 → 31 → 429` curve wasn't the cook remembering `onion_bot` across an interruption. It was a specialist blindly running its one routine, which happened to fit `A` and fail on `B`, with or without memory. Without that fresh-start control (`31.9`), the exact same numbers could easily have been misread as a dramatic reunion.

## Traces Without Utility (and Learning on the Fly)

If a single-partner specialist is too easy to fool yourself with, what about a recurrent PPO cook that actually plays with multiple partners?

We ran a matched-history test: before a final shift with partner `A`, the cook played either `A → B` (relevant history) or `C → B` (same amount of experience, same intervening `B`, but it had never met `A`), plus a third condition where we wiped its recurrent state right before the final shift.

On the first 64 evaluation worlds, `A → B → A` had a small early lead (`+1.46` points), and a linear probe trained on the cook's hidden state after `B` could still decode who the first partner was **59.2%** of the time (above the 50% baseline). On paper, it looked like partner memory had survived the interruption.

Then we ran the exact same frozen cook on 256 fresh worlds:

| First 100 steps back with `A` | `A → B → A` (relevant) | `C → B → A` (unrelated) | Memory wiped |
|---|---:|---:|---:|
| Fresh 256-world check | **25.99** | **25.85** | **21.43** |

The partner-specific advantage vanished (`+0.14`, well within noise). What survived were two uncomfortable lessons:

1. **Wiping memory can lie.** Clearing the hidden state cost ~4.5 points (`25.99 → 21.43`), which looks like lost memory, until you see that completely unrelated history (`C → B`) gave the exact same boost. The policy just performed better with a "warm" recurrent state.
2. **Probes can lie.** A classifier could still read a trace of `A` inside the hidden state (`59.2%`), yet that trace didn't earn the team a single extra dish.

Instead, this essentially confirmed what prior work on recurrent partner modeling (like **Mon-Williams et al., 2025**) already pointed to: the agent was just learning the partner on the fly *within* the episode. By step 25 of the final shift, probes could already identify the current partner ~73% of the time (and ~85% by step 50), whether the cook had met `A` before, met `C`, or started with a wiped state.

*(One quick sanity check we also learned the hard way: before interpreting any memory test, verify the cook can actually do the job. In an upper-pot/lower-pot kitchen, our cook scored **0** with its own record, **0** erased, and **0** with a wrong record, simply because it had never learned to finish a lower-pot delivery in the first place.)*

**The takeaway:** Neither a high reunion score, nor a readable hidden-state probe, nor a drop when you wipe memory proves an agent is actually *using* what it learned about a specific partner. To test that, we had to separate two very different ways an agent can remember.

---

Prev: [Before the Kitchen: Sanity-Checking Memory in Toy Worlds](/blog/returning-partners/before-the-kitchen/) &middot; Next: [2. Two Ways to Remember: Weights vs. Notebooks](/blog/returning-partners/two-ways-to-remember/)
