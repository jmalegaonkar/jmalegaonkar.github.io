---
layout: post
title: "What if A just misses one shift?"
permalink: /blog/returning-partners/setting-the-kitchen/
# password: "partners"  # uncomment to turn the password box back on
---

How much can one intervening shift tell us? We started Eugene’s interruption test with five levers. You and a partner pull simultaneously, and matching earns a point. Each partner favors one lever 70% of the time. You get four pulls together. On the first pull back, they haven’t yet shown you what they’ll do.

With 16 partners marked by arbitrary tags, a learner with a memory slot for each tag scored **0.687 per pull** on returns after seeing someone else, matching the best possible policy to three decimals. Starting each encounter fresh scored **0.455**. A tag gave away nothing about the favorite lever, but it told the learner exactly which memory to consult. In a kitchen without tags, a cook has to decide what to do while finding out who is there.

We briefly considered a second kind of return. In a game like Diplomacy, one person might cooperate for several turns, change tactics, then go back. Here the letter A would stand for a *way of playing*. The very same person might produce the entire A → B → A sequence. We tried scripted roles and unannounced behavior switches in the kitchen. If a cook could read the new role from the opening moves, recognizing a return had little time to save a meal. A simpler question for the October meeting was whether changing the *person* caused a loss in the first place. We could answer that one by training a specialist.

### The score I’d want beside any reunion curve

We used OvercookedV2. Two cooks share points for delivering the requested soup. In our four-layout experiment, each cook had a two-cell view radius, starts were randomized, and a wrong delivery cost 20 points. Earlier work by Gessler and colleagues showed that training on a wider variety of kitchen states could remove much of the apparent difficulty of working with an unfamiliar cook in the original Overcooked. The V2 layouts gave us more control over what each cook could see. [Carroll et al., human–AI coordination in Overcooked](https://arxiv.org/abs/1910.05789) · [OvercookedV2, original-game comparison and new layouts](https://proceedings.iclr.cc/paper_files/paper/2025/file/9d521f48cd3a9b218290a274af16905a-Paper-Conference.pdf)

For this test we had eleven scripted partners. One, `onion_bot`, filled pots and never plated or delivered. We trained a recurrent cook alongside it with PPO, a reinforcement-learning method that updates the policy using the rewards it earns. Then we froze the weights. The cook played two 400-step shifts with its usual partner, one with a substitute, and one back with its usual partner. Its recurrent state carried across the shifts.

| Shift, in the asymmetric kitchen | Team points |
|---|---:|
| First shift with the usual partner | 428.8 |
| Second shift with the usual partner | 430.6 |
| A substitute takes over | 31.2 |
| The usual partner returns | 428.8 |
| The substitute, tested separately from a fresh start | 31.9 |

The story in the first four rows almost tells itself. The last row is why I hesitate to tell it. The substitute earned about 31 points even when the cook came in fresh. A cook that learned to plate and deliver whenever someone else fills the pots could produce this whole curve by continuing to do its job.

Training with different partners did change the picture. In the cramped kitchen we trained a cook that also predicted its teammate’s next action. Across three training seeds, carrying state helped a returning partner **11–21 points more** than it helped a newcomer. The stranger who interrupted paid for some of that persistence: they scored **13–29 points less** than if the cook had met them fresh. Already there were two people whose experience of the same cook deserved a row in the results.

The September confirmation gave us a useful comparison to carry into this test. In identical final kitchens, clearing the cook’s state cost 4.56 points over the first 100 steps. Replacing its earlier time with A by the same length of time with C cost only 0.14 points. When a cook brings something useful back to the kitchen, the relevant question is *which part of the earlier experience* it needed. [All four scoring windows and the identification probes](/blog/returning-partners/september-october-tables/).

The September comparison made me want to look again at that onion specialist. The substitute in the example was one visitor on one layout. Would the same story hold in a kitchen where plating was harder, or with a cook trained beside someone who could do every job? We had trained both sets of specialists. The next chapter lays out how each one did with every visitor.
### Sources and experiment records

For the training protocol, [the October lever specification and full results (PDF)](/assets/returning-partners/tables/october-lever-experiments.pdf) and [September methods and tables](/blog/returning-partners/september-october-tables/). The four-layout kitchen sweep is in [One partner, four kitchens, eleven visitors](/blog/returning-partners/one-partner-four-kitchens/). The environment design and its comparison to the original kitchen are in [Gessler et al., OvercookedV2](https://proceedings.iclr.cc/paper_files/paper/2025/file/9d521f48cd3a9b218290a274af16905a-Paper-Conference.pdf).


---

[← How long should a cook trust an old habit?](/blog/returning-partners/before-the-kitchen/) &middot; [Series outline](/blog/returning-partners/) &middot; [One partner, four kitchens, eleven visitors →](/blog/returning-partners/one-partner-four-kitchens/)
