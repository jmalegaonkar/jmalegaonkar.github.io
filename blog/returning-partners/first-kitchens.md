---
layout: post
title: "Before the drift test, could both cooks do the job?"
permalink: /blog/returning-partners/first-kitchens/
---

In August we had to turn “someone who changes how they play” into a teammate who would actually show up and cook. Our first partners were planners. We gave each one eleven preferences covering things like putting an ingredient in a pot, picking something up from a counter, delivering a meal and staying on one side of the room. A person’s tag could stay fixed while their preferences changed. That distinction mattered. If changing a person’s habits also changed their name, we would have given away the answer.

There was a good reason to try learning the partners too. Two people with similar preferences might find different ways to help. But rewarding a learner for pickups and drops gave it a wonderfully cheap way to satisfy us. It could put something down and pick it straight back up. Taking that opportunity away still left ways for its teammate to do the work. Before we could ask whether a partnership survived a change, we needed a kitchen in which both partners had a job worth remembering.

## Could a cook tell who had come back?

In early September we held ten scripted partners’ habits fixed and hid their identities. We compared a recurrent PPO cook, a transformer with access to its last 400 steps, and a recurrent cook given the partner’s true preference vector. The saved configurations requested ten million steps per fit, with 64 kitchens, 400-step rollouts, four PPO epochs and eight minibatches. For the recurrent model the memory was a 128-unit GRU. The transformer had two layers and four attention heads.

The interesting measurement was what happened at the boundary. An outside classifier looking at the cook’s carried state could still identify the previous partner at the start of the next game about 75% of the time for the GRU and 93% for the transformer. Yet carrying state instead of clearing it bought little in team score. Where the partner went and what they picked up soon revealed a lot anyway. Even handing the recurrent cook its partner’s preferences produced no clear scoring advantage in this kitchen.

Across training seeds 0, 1 and 2, the team scores and the outside classifier told different stories. The first two score columns split a 400-step shift. The last column asks the classifier to name the *previous* partner before the new shift supplies evidence.

| Cook | Memory at the boundary | First 100 steps | Last 300 | Whole game | Previous partner identified |
|---|---|---:|---:|---:|---:|
| Recurrent PPO | carry | 26.88 | 107.85 | 134.73 | 75.4% |
| Recurrent PPO | reset | 26.89 | 108.03 | 134.92 | 10.3% |
| Transformer | carry | 34.64 | 136.28 | 170.92 | 92.9% |
| Transformer | reset | 34.36 | 135.53 | 169.89 | 10.3% |
| Preference vector supplied | carry | 25.10 | 103.88 | 128.98 | 77.6% |
| Preference vector supplied | reset | 25.06 | 104.08 | 129.14 | 9.3% |

## Could the cook do both jobs?

Suppose A supplies onions and B delivers soup. Our cook needs very different skills to complement them. Some early policies carried plates around while their pots never reached three onions. Against a delivery specialist there was then nothing for either player to deliver. A three-million-step check still produced no deliveries in 64 test worlds in either tested condition. When we normalized PPO’s training advantages separately for the partner types, the two tested variants succeeded in 37 and 48 of 64 worlds after a million steps. The pooled normalization baseline succeeded in zero. This training fix used the partner type while updating the policy. It let us investigate memory with a cook that had acquired more of the job.

A particularly revealing pilot trained an indexed GRU with PPO for 4,996,800 steps and then tested it in 64 fresh worlds. In half the task the partner used the upper pot, in the other half the lower one. Below are full-game delivery points, broken out by which pot A used. “Wrong” loaded B’s record at A’s return.

| ABA returning A | Retrieved | Erased | Wrong B record |
| --- | --- | --- | --- |
| Upper | 22.000 | 22.667 | 20.000 |
| Lower | 0 | 0 | 0 |
| Pooled | 10.3125 | 10.625 | 9.375 |

There were 30 upper-pot worlds and 34 lower-pot worlds. A disagreement between two averages around ten sounds like an interesting memory question. The zeros in the lower row explain why it was premature. None of the memory conditions produced a single delivery there.

## Giving two cooks the same final kitchen

We also trained a recurrent PPO cook on both roles, with three successive training budgets of 4,996,800, 4,996,800 and 9,998,400 steps. We selected the delivery-first checkpoint for its coverage of the jobs. Then we tested one frozen policy with exactly the same final A, kitchen state and random draws. One history included A and B. A second included C and B. A third cleared the cook’s memory. If the advantage came from remembering what worked specifically with A, replacing A with C should hurt.

On an initial 64 worlds the relevant history had a 1.46-point advantage in the first 100 steps. On 256 fresh worlds it was 0.14. Clearing memory still cost 4.56 on those worlds. The cook had carried something useful through B. The most direct check we had for whether that something belonged to A came out close to zero. Here are all four scoring windows, including the first 25 steps when nobody had delivered yet.

| Final partner | Steps | Relevant AB | Unrelated CB | Erased | Relevant − unrelated [95% interval] | Relevant − erased [95% interval] |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| all | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| all | 50 | 4.18 | 4.21 | 2.97 | -0.03 [-0.33, +0.26] | +1.21 [+0.72, +1.72] |
| all | 100 | 25.99 | 25.85 | 21.43 | +0.14 [-0.56, +0.82] | +4.56 [+3.10, +5.96] |
| all | 200 | 65.61 | 66.00 | 60.26 | -0.39 [-1.68, +0.85] | +5.35 [+2.88, +7.93] |
| onion_bot | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| onion_bot | 50 | 9.77 | 10.04 | 6.88 | -0.27 [-1.13, +0.55] | +2.89 [+1.60, +4.22] |
| onion_bot | 100 | 45.66 | 45.43 | 38.67 | +0.23 [-1.80, +2.11] | +6.99 [+3.55, +10.43] |
| onion_bot | 200 | 116.21 | 117.85 | 105.94 | -1.64 [-5.35, +1.96] | +10.27 [+3.24, +17.19] |
| deliver_bot | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| deliver_bot | 50 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| deliver_bot | 100 | 9.92 | 10.23 | 4.92 | -0.31 [-1.02, +0.39] | +5.00 [+3.71, +6.33] |
| deliver_bot | 200 | 23.91 | 23.87 | 19.92 | +0.04 [-0.66, +0.78] | +3.98 [+2.93, +5.08] |
| all_rounder | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| all_rounder | 50 | 2.77 | 2.58 | 2.03 | +0.20 [-0.12, +0.55] | +0.74 [+0.20, +1.37] |
| all_rounder | 100 | 22.38 | 21.88 | 20.70 | +0.51 [-0.12, +1.13] | +1.68 [+0.35, +2.89] |
| all_rounder | 200 | 56.72 | 56.29 | 54.92 | +0.43 [-0.78, +1.68] | +1.80 [-0.74, +4.26] |

The comparison gave us a way to keep going. We could build a smaller game in which past experience *should* tell the returning cook something, work out what that information was worth, and ask whether a learner could collect it. Then we could bring the same controls back to the kitchen.

### Sources and further reading

The delivery table above is the September 18 cook-only pilot. The four-window table uses the September 15 matched-history confirmation and averages six partner orders within each world. The companion tables include the external identification checks. [September methods and full tables](/blog/returning-partners/september-october-tables/) · [Schulman et al., Proximal Policy Optimization](https://arxiv.org/abs/1707.06347).

---

[← Introduction](/blog/returning-partners/) · [Series outline](/blog/returning-partners/) · [How long should a cook trust an old habit? →](/blog/returning-partners/before-the-kitchen/)
