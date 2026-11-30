---
layout: post
title: "How long should a cook trust an old habit?"
permalink: /blog/returning-partners/before-the-kitchen/
# password: "partners"  # uncomment to turn the password box back on
---

In the first version of the project, identifying the person was the easy part. We gave the agent a name-like tag. The hard part was deciding how much weight to put on the last shift with that person. I wanted a setting where we could tell when a *good* teammate ought to doubt its own memory.

### Two people with the same last shift

In a September game, a partner had a habit of playing left or right. Matching them earned points. The agent could commit to a side or pay to watch one more play. We found pairs of people whose most recent visit gave the same evidence once we lined up which side each favored. One had been steady over many earlier visits. The other frequently changed. What should the agent do when they came back?

We held the latest visit fixed and exchanged the preceding 31 visits. A decision rule using a learned estimate of the partner’s habits usually paid to double-check the volatile person and trusted its record of the steady one. Swapping the older histories reversed those choices. The genuine histories were worth about **four points per return** on those matched pairs. We supplied the identity and the rule for pricing a check. What the model learned came from the plays it observed.

### What happens while someone is away?

In another version everyone’s preference could move each time *anyone* finished a visit. Spending longer apart now gave an old record more time to go stale. In a volatile setting with 32 visits per partner, a reference model that assumed nobody changed scored **0.87 points below** starting fresh. A model that allowed drift scored **1.20 above** starting fresh. We measured those differences when the agent had to play the first five rounds without seeing the partner’s new plays. Giving everybody the same well-chosen rate of drift already went a long way.

There was a useful warning in a separate, steadier three-person game. A reinforcement learner with a separate memory for each person captured **99.8%** of the reference model’s advantage over starting fresh. A much simpler reference that assumed *one common rate of change* captured **98.8%**. From the headline score alone I could easily have credited the learner with figuring out which people were fickle. Remembering which side each person favored already explained most of what was available to earn.

We also tried a kitchen where a partner preferred to hand things off on one side. One model estimated that preference from previous encounters, a fixed rule chose the side, and an imitation-trained cook executed the handoff. Against erasing the record, carrying it earned **3.5 extra points per unchanged return** and cost **5.6 per changed return** across 64 lifetimes. That was close to the July idea. We could watch yesterday’s perfectly sensible assumption send the cook to the wrong place today.

Giving the cook another option changed the economics. In a kitchen where a private signal indicated an order, it could spend time asking for clarification. On a ten-point scale, allowing for changes in the signal’s meaning earned an estimated **0.08** over assuming the meaning stayed fixed (95% interval −0.01 to 0.16). Allowing the cook to ask earned **0.98** over never asking. Different games had given us different answers because we had changed what the cook could find out before committing.

### What I brought to Eugene in early October

In the October 5 meeting brief, a name was still something the agent knew. I had six things I wanted that name to buy us. Could the cook **reuse** something it had learned and **associate** it with the person who taught it? Could it **accumulate** a picture of someone across several short visits? If one habit changed, could it **revise** that belief and **preserve** the rest? Finally, could it **transfer** what it knew about two individuals to a crew it had never seen together?

Those were different ambitions even in our little kitchens. Following your usual handoff on the left was reuse. Moving to the right after seeing you change sides was revision. Remembering that you still preferred to deliver the soup would have demonstrated preservation. We could score the first two in the handoff game. We had designed only one preference to change, so there was very little of the third to save. A two-cook kitchen also gave us little way to ask the question about a new crew.

Going into October, even the rate at which people changed was a decision *we* were making for them. On October 9 Eugene asked what real rate we could defend. He suggested a smaller experiment: suppose A usually works with you, B covers one shift, and then A is back. We could leave both partners’ habits alone and still test the moment I cared about.
### Sources and experiment records

For the human volatility result behind our steady and changeable partners, see [Behrens et al., Learning the Value of Information in an Uncertain World](https://doi.org/10.1038/nn1954). The original lever brief, matched-pair controls, fitted-belief and live-kitchen results are collected in the [September methods and tables](/blog/returning-partners/september-october-tables/).


---

[← The first kitchens](/blog/returning-partners/first-kitchens/) &middot; [What if A just misses one shift? →](/blog/returning-partners/setting-the-kitchen/)
