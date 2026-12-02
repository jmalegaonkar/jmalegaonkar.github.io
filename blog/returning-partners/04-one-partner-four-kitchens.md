---
layout: post
title: "One partner, four kitchens, eleven visitors"
permalink: /blog/returning-partners/one-partner-four-kitchens/
---

In the last post, one specialist produced a striking `431 → 31 → 429` reunion curve. But when we tested the substitute from a fresh start, the score was `31.9`, which changed how we interpreted that result.

In hindsight, the result pointed to a **training-distribution problem**, not a memory effect. To test how much the training partner and kitchen layout mattered, we ran a full sweep: **2 training partners × 4 kitchens × 3 recurrent models = 24 specialists**. We then tested each one with all eleven scripted visitors.

---

## The setup: 24 specialists and 11 visitors

We trained two sets of cooks for **35 million environment steps** each. They received only sparse game rewards: +20 for a correct soup and −20 for a wrong one, with no reward shaping or demonstrations.

* **The `onion_bot` specialists:** trained only with a partner that fills pots and never touches a plate or delivery.
* **The `all_rounder` specialists:** trained only with a generalist that can do the whole job.

We trained three architectures across four OvercookedV2 layouts: `asymm_advantages`, `cramped_room`, `coord_ring`, and `counter_circuit`. The models were **Recurrent PPO**, which used observations only; **RL²**, which also received the previous action, reward, and episode-start flag; and **MeLIBA**, which added a learned latent belief to predict the partner’s next action. Recurrent memory carried across nine 400-step games in each lifetime. We then froze the weights and tested every specialist from a fresh state against all eleven partners:

| Visitor | Routine |
| --- | --- |
| `onion_bot` / `deliver_bot` | Only fills pots / only plates and delivers |
| `all_rounder` | Does the whole job |
| `lefty` / `righty` | `all_rounder` biased to the left or right side |
| `shadow` / `loner` | `all_rounder` staying close to or away from our cook |
| `passer` | Passes ingredients and plates across counters |
| `hoarder` / `plater` / `soup_snatcher` | Disruptive: clutters counters or holds finished soup |

---

## 1. Layout geometry and training distribution dictate everything

Testing all 24 specialists against all 11 visitors (32 fresh games per cell) made two things immediately clear:

* **The training partner determined whether a cook could get started at all.** Because `all_rounder` delivered soups independently, those specialists received a reward signal from the first step and learned on all four layouts. With `onion_bot`, the cook had to learn plating and delivery from scratch using sparse rewards. On `coord_ring`, plain Recurrent PPO scored **0.0** even with its training partner. On `counter_circuit`, *all three* `onion_bot` specialists scored **0.0**.
* **Kitchen layout mattered too.** In the more open `asymm_advantages` and `cramped_room` layouts, one cook could handle much of the work alone. Both specialist types generalized to partners with overlapping roles, such as `lefty`, `righty`, `loner`, and `shadow`, but struggled with partners that never cooked, such as `deliver_bot`, `plater`, `soup_snatcher`, and `passer`. In `coord_ring` and `counter_circuit`, sparse rewards made learning the layout itself the main challenge, before partner memory became relevant.

<details markdown="1">
<summary>Full first-meeting tables across all four layouts (24 specialists × 11 visitors)</summary>

### Asymmetric advantages

| Visitor | Onion PPO | Onion RL² | Onion MeLIBA | Rounder PPO | Rounder RL² | Rounder MeLIBA | Scripted |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `onion_bot` | 431.9 | 428.8 | 431.2 | 396.2 | 381.9 | 396.9 | 403.8 |
| `deliver_bot` | 28.1 | 30.6 | 29.4 | 31.9 | 32.5 | 31.2 | 208.8 |
| `all_rounder` | 195.6 | 190.0 | 201.9 | 201.9 | 200.6 | 207.5 | 222.5 |
| `lefty` | 155.0 | 98.8 | 185.6 | 144.4 | 136.9 | 148.1 | 190.0 |
| `righty` | 193.8 | 161.9 | 208.8 | 186.9 | 190.0 | 192.5 | 205.0 |
| `hoarder` | 188.8 | 188.8 | 184.4 | 194.4 | 201.2 | 201.2 | 249.4 |
| `plater` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 128.1 |
| `soup_snatcher` | 2.5 | 5.6 | 0.0 | 5.6 | 4.4 | 5.0 | 118.1 |
| `shadow` | 106.2 | 42.5 | 168.8 | 102.5 | 103.1 | 119.4 | 178.1 |
| `loner` | 202.5 | 178.8 | 242.5 | 196.9 | 203.8 | 188.1 | 230.0 |
| `passer` | 10.6 | 19.4 | 3.8 | 23.1 | 10.6 | 26.9 | 133.8 |

### Cramped room

| Visitor | Onion PPO | Onion RL² | Onion MeLIBA | Rounder PPO | Rounder RL² | Rounder MeLIBA | Scripted |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `onion_bot` | 219.4 | 218.8 | 220.0 | 215.0 | 217.5 | 218.1 | 128.1 |
| `deliver_bot` | 40.6 | 35.6 | 38.1 | 50.0 | 53.1 | 43.8 | 120.6 |
| `all_rounder` | 153.1 | 161.9 | 153.1 | 214.4 | 213.1 | 214.4 | 114.4 |
| `lefty` | 217.5 | 215.6 | 216.9 | 214.4 | 211.9 | 211.9 | 128.8 |
| `righty` | 218.1 | 217.5 | 217.5 | 214.4 | 215.6 | 215.6 | 113.8 |
| `hoarder` | 39.4 | 55.6 | 13.1 | 68.8 | 70.0 | 80.6 | 37.5 |
| `plater` | 10.0 | 14.4 | 3.1 | 11.2 | 10.6 | 11.2 | 46.9 |
| `soup_snatcher` | 20.0 | 20.0 | 20.0 | 9.4 | 21.9 | 5.6 | 29.4 |
| `shadow` | 128.1 | 165.6 | 128.1 | 201.2 | 197.5 | 201.2 | 124.4 |
| `loner` | 70.0 | 105.0 | 78.8 | 210.0 | 211.2 | 214.4 | 116.2 |
| `passer` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 35.0 |

### Coordination ring

| Visitor | Onion PPO | Onion RL² | Onion MeLIBA | Rounder PPO | Rounder RL² | Rounder MeLIBA | Scripted |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `onion_bot` | 0.0 | 166.2 | 178.1 | 0.0 | 0.0 | 0.0 | 64.4 |
| `deliver_bot` | 0.0 | 8.1 | 8.8 | 65.0 | 8.8 | 100.0 | 77.5 |
| `all_rounder` | 0.0 | 130.0 | 135.6 | 162.5 | 143.1 | 185.6 | 69.4 |
| `lefty` | 0.0 | 115.6 | 104.4 | 161.9 | 139.4 | 186.2 | 65.6 |
| `righty` | 0.0 | 178.1 | 195.0 | 18.1 | 20.6 | 24.4 | 75.0 |
| `hoarder` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 40.6 |
| `plater` | 0.0 | 0.0 | 0.0 | 3.1 | 0.0 | 3.8 | 45.6 |
| `soup_snatcher` | 0.0 | 0.0 | 4.4 | 0.0 | 0.0 | 0.0 | 25.6 |
| `shadow` | 0.0 | 89.4 | 70.0 | 120.0 | 103.8 | 153.1 | 60.6 |
| `loner` | 0.0 | 155.6 | 151.2 | 155.6 | 134.4 | 187.5 | 68.8 |
| `passer` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 35.6 |

### Counter circuit

| Visitor | Onion PPO | Onion RL² | Onion MeLIBA | Rounder PPO | Rounder RL² | Rounder MeLIBA | Scripted |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `onion_bot` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 66.2 |
| `deliver_bot` | 0.0 | 0.0 | 0.0 | 1.9 | 5.0 | 7.5 | 65.0 |
| `all_rounder` | 7.5 | 10.6 | 6.2 | 76.9 | 78.8 | 89.4 | 83.8 |
| `lefty` | 5.0 | 16.9 | 6.2 | 83.8 | 70.0 | 97.5 | 81.2 |
| `righty` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 70.0 |
| `hoarder` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 49.4 |
| `plater` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 20.6 |
| `soup_snatcher` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 20.0 |
| `shadow` | 0.6 | 0.0 | 0.0 | 64.4 | 21.2 | 51.9 | 63.8 |
| `loner` | 5.6 | 13.8 | 7.5 | 78.1 | 77.5 | 93.8 | 103.8 |
| `passer` | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 37.5 |

</details>

[Download the full first-meeting CSV](/assets/returning-partners/tables/october-specialist-cast.csv)

---

## 2. Across all 24 specialists, memory played no role in the switch

We ran the `A → A → B → A` interruption test on all 24 specialists. We also tested `B` from a fresh state, with memory wiped, and after two strangers. The same pattern appeared in every case:

* In every row, `B` scored within a few points after `A` and from a fresh start.
* When `A` returned, scores immediately returned to their usual level. The specialist’s fixed routine fit `A`, so this was not evidence of memory.
* Even over **nine consecutive shifts** with `A`, scores stayed flat whether the agent carried its memory across shifts or had it wiped at each boundary.

<details markdown="1">
<summary>All 24 interrupted-shift rows (`A → A → B → A` vs. fresh and matched `B`)</summary>

| Layout | A | Model | A first | A repeat | B after A | A returns | B fresh | B matched |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Asymmetric advantages | `onion_bot` | Recurrent PPO | 428.8 | 430.6 | 31.2 | 428.8 | 31.9 | 31.9 |
| Asymmetric advantages | `onion_bot` | RL² | 427.5 | 428.8 | 31.9 | 426.9 | 31.2 | 31.9 |
| Asymmetric advantages | `onion_bot` | MeLIBA | 430.0 | 431.9 | 31.2 | 430.0 | 31.2 | 31.2 |
| Asymmetric advantages | `all_rounder` | Recurrent PPO | 200.6 | 195.0 | 193.1 | 188.8 | 185.6 | 193.8 |
| Asymmetric advantages | `all_rounder` | RL² | 204.4 | 198.8 | 193.8 | 196.2 | 185.6 | 189.4 |
| Asymmetric advantages | `all_rounder` | MeLIBA | 200.6 | 204.4 | 190.6 | 196.2 | 192.5 | 197.5 |
| Cramped room | `onion_bot` | Recurrent PPO | 220.0 | 219.4 | 38.8 | 218.8 | 39.4 | 38.1 |
| Cramped room | `onion_bot` | RL² | 218.1 | 218.8 | 36.9 | 219.4 | 36.2 | 36.9 |
| Cramped room | `onion_bot` | MeLIBA | 220.0 | 219.4 | 36.2 | 218.8 | 35.6 | 36.9 |
| Cramped room | `all_rounder` | Recurrent PPO | 210.0 | 215.0 | 213.8 | 213.8 | 214.4 | 213.8 |
| Cramped room | `all_rounder` | RL² | 211.9 | 215.6 | 214.4 | 213.8 | 213.8 | 214.4 |
| Cramped room | `all_rounder` | MeLIBA | 211.2 | 216.9 | 209.4 | 213.1 | 209.4 | 211.2 |
| Coordination ring | `onion_bot` | Recurrent PPO | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Coordination ring | `onion_bot` | RL² | 163.8 | 165.6 | 5.6 | 162.5 | 6.2 | 5.6 |
| Coordination ring | `onion_bot` | MeLIBA | 176.2 | 177.5 | 6.9 | 175.6 | 7.5 | 7.5 |
| Coordination ring | `all_rounder` | Recurrent PPO | 164.4 | 159.4 | 28.1 | 161.2 | 24.4 | 26.2 |
| Coordination ring | `all_rounder` | RL² | 146.9 | 147.5 | 25.6 | 145.6 | 25.6 | 23.8 |
| Coordination ring | `all_rounder` | MeLIBA | 181.2 | 181.2 | 30.6 | 181.9 | 30.0 | 28.8 |
| Counter circuit | `onion_bot` | Recurrent PPO | 0.0 | 0.0 | 0.0 | 0.0 | 0.6 | 0.6 |
| Counter circuit | `onion_bot` | RL² | 0.0 | 0.0 | 0.6 | 0.0 | 0.6 | 1.2 |
| Counter circuit | `onion_bot` | MeLIBA | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Counter circuit | `all_rounder` | Recurrent PPO | 79.4 | 79.4 | 0.0 | 75.6 | 0.0 | 0.0 |
| Counter circuit | `all_rounder` | RL² | 75.6 | 78.8 | 0.0 | 75.6 | 0.0 | 0.0 |
| Counter circuit | `all_rounder` | MeLIBA | 90.6 | 88.8 | 0.0 | 87.5 | 0.0 | 0.0 |

</details>

[Download the interrupted-shift CSV](/assets/returning-partners/tables/october-specialist-switch.csv) &middot; [Download the 9-visit repeat CSV](/assets/returning-partners/tables/october-specialist-repeat.csv)

---

## 3. What changes when training itself includes strangers?

In a related experiment, we moved beyond training with a single partner. Each nine-game training lifetime included a *different* partner, while keeping the same 35-million-step budget. This gave the cook a reason to pay attention to who was in the kitchen.

On held-out partners in `cramped_room`, **MeLIBA** showed a partner-specific gain when a partner returned across all three training seeds: **+13.8, +20.9, and +11.2 points** compared with carrying memory into an equally late first meeting. The interrupting substitute also paid a cost for that persistence, scoring **12.7 to 28.8 points** lower than when meeting the cook in a fresh state. When we tripled the budget to 105 million steps, MeLIBA’s first-meeting score rose from **89.9 to 144.1**, while retaining a **+9.6-point** return-specific gain.

<details markdown="1">
<summary>Mixed-lifetime sweep and replicated MeLIBA fits (held-out partners)</summary>

| Layout, seed | Agent | First | Return | Return gain (`G`) | Carried − erased (return) | Carried − erased (new) | Drop vs. fresh `B` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `cramped_room`, s0 | Recurrent PPO | 80.6 | 85.8 | +5.2 | +10.4 | +5.2 | +1.5 |
| `cramped_room`, s0 | RL² | 80.2 | 80.3 | +0.1 | +3.7 | +3.6 | +1.6 |
| `cramped_room`, s0 | MeLIBA | 89.9 | 103.7 | **+13.8** | +11.5 | −2.3 | **−12.7** |
| `cramped_room`, s1 | MeLIBA | 84.3 | 105.2 | **+20.9** | +24.9 | +4.0 | **−28.8** |
| `cramped_room`, s2 | MeLIBA | 91.0 | 102.2 | **+11.2** | +16.9 | +5.7 | **−15.8** |
| `asymm_advantages`, s0 | MeLIBA | 130.1 | 145.6 | **+15.5** | +10.9 | −4.6 | −6.7 |
| `asymm_advantages`, s1 | MeLIBA | 136.5 | 143.5 | **+7.0** | −0.9 | −7.9 | −11.1 |
| `asymm_advantages`, s2 | MeLIBA | 139.2 | 144.6 | **+5.5** | −2.1 | −7.6 | −8.3 |

</details>

*(For the full multi-architecture sweep, including identity cues, transformers, and `PLASTIC-Policy` baselines, see the [October training tables](/blog/returning-partners/october-training-tables/).)*

---

## Why we moved beyond scripted bots

By the end of these sweeps, we could see the limits of scripted partners. Their roles were often easy to infer, and the same strategy worked against too many of them.

To test whether an agent could remember one teammate after working with another, we needed partners that were not hand-coded. We trained them independently with reinforcement learning so they could develop genuinely conflicting conventions. We also wanted to study a longer interruption, one in which the agent spent **thirty million steps learning to work with someone new**.

### Sources and further reading

For the training methods, see [Schulman et al. (2017), PPO](https://arxiv.org/abs/1707.06347), [Duan et al. (2016), RL²](https://arxiv.org/abs/1611.02779), and [Zintgraf et al. (2021), MeLIBA](https://arxiv.org/abs/2101.03864).

---

[← What if A just misses one shift?](/blog/returning-partners/setting-the-kitchen/) &middot; [Series outline](/blog/returning-partners/) &middot; [Thirty million steps with someone else →](/blog/returning-partners/two-ways-to-remember/)