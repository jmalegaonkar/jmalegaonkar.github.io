---
layout: post
title: "Three experiments I still want to run"
permalink: /blog/returning-partners/drift-and-open-questions/
# password: "partners"  # uncomment to turn the password box back on
---

The July question still makes sense to me. People change while we’re apart. One reason to postpone the grand experiment is something we saw when we actually found partners that did change.

We used three successive training checkpoints as versions of the same teammate, first after learning one job, then another, then the first again. Staying with the old response after the switch could cost **244–329 points in a game**. Yet in these six training runs, an unchanged teammate and a changed one could be distinguished from one game’s score with only **0–0.5% error**. After a common opening, a controller told which style was active came within **3.7 points** on average of picking the best response for that particular teammate. A bad shift was expensive, but it was unusually easy to explain. Our original question needs cases where a careful teammate has a real decision to make under uncertainty.

Here are three experiments I’d like to run. Each comes from a different place where our cooks could get the team score right while leaving the question about the partnership open.

### 1. Does a cooperating agent remember what worked with whom?

The notebook replay let us change a single decision by changing whose opening went with a past success. The look-alike could also supply much of that success. I’d like to try a setting where people can *work out an agreement* and then discover which parts another teammate can use.

Let a cook work out two small routines with A, spend shifts with B and C, and then return to the same job. Tell the cook truthfully who has arrived. Sometimes it’s A. Sometimes it’s a replacement who learned both routines, only one, or neither. The cook can ask a question at a cost. Does it act on the part that travels and check just the part in doubt? Score what the team accomplishes before the first reply and over the rest of the shift. A replacement who can do the whole job after a short briefing would be an informative result.

Human reference games are a reason to design this carefully. Wilkes-Gibbs and Clark found that what an observer could see and hear during the original conversation affected how quickly they could join it. Telling a replacement exactly what the original pair agreed, letting them overhear, and letting them participate give different kinds of access. That’s a distinction worth carrying into an agent handoff. [Wilkes-Gibbs & Clark, coordinating beliefs in conversation](https://web.stanford.edu/~clark/1990s/Wilkes-Gibbs.Clark.92.pdf)

### 2. Can we predict which partnership rehearsal would save?

The training blocks gave us a measurement I trust: freeze the cook after B and give A a whole shift. They also left a practical decision untouched. Suppose I have enough rehearsal time to protect one partnership. One is about to lose 100 points, and rehearsal would save two. Another is about to lose 25, and rehearsal would save twenty. I’d spend the time on the second.

Start two copies of the same competent cook *before* the first update with B. Rehearse the old partnership in one, using a matched interaction and compute budget in the control. Measure what the rehearsal saved on A and what it cost on B. The prospective test is whether a forecast on unseen partner pairs can allocate a fixed rehearsal budget better than sharing it uniformly. Jin and Ren already tested forecasting which examples a language model would forget and replaying them. For a team I’d want the forecast in **preventable points of cooperation**, with the current partner’s performance on the bill. [Jin & Ren, forecasting forgotten examples](https://arxiv.org/abs/2402.01865)

### 3. When is a future reunion worth spending something on today?

In our menu experiment a good ordinary record grew more useful at each reunion, yet every deliberate exploration rule we tried tied ordinary play or did worse on development. That leaves a distinction I’d like to test directly. Wanting yesterday’s information, once it’s free, is easy. Would a cook give up a dish *today* to get it?

Keep the price of trying a different division of labor and the number of future shifts fixed. Change only whom those shifts are with: the same teammate, a stranger known to share the teammate’s convention, or someone drawn independently. Tell the cook its prospects before it makes its first choice. Count the points given up on the trial and the points earned on every later shift. If the trial pays equally with a look-alike, it taught something useful about a group. If seeing *this person* again changes whether the trial is worth its price, we’ve measured a reason to invest in this partnership. [Wilson et al., varying the horizon for exploration](https://pmc.ncbi.nlm.nih.gov/articles/PMC5635655/)

When I picture those two people back in the kitchen on Friday, I now have three different moments in mind. The first is the handoff they can still do together. The second happened while they were apart, when practice with somebody else might have cost them that skill. The third was on their very first shift, when trying an awkward handoff might have been worth it because they’d get another Friday. I’d like to know what a good teammate does at each of those moments. We can build a separate experiment for each one.
### Sources and experiment records

For the handoff, see [Wilkes-Gibbs & Clark, experiment and Table 1](https://web.stanford.edu/~clark/1990s/Wilkes-Gibbs.Clark.92.pdf). For choosing what to rehearse, see [Jin & Ren on predicting forgetting](https://arxiv.org/abs/2402.01865). For the effect of a longer horizon on trying an informative action, see [Wilson et al., Humans use directed and random exploration](https://pmc.ncbi.nlm.nih.gov/articles/PMC5635655/). Our changing-teammate and reunion comparisons are in [Notebook training recipes and results by seed](/blog/returning-partners/record-and-retrieval-tables/).


---

[← What does remembering a regular cost a stranger?](/blog/returning-partners/when-to-trust-the-notes/) &middot; [Series outline](/blog/returning-partners/)
