---
layout: post
title: "Returning Partners: What Should an AI Teammate Remember About You?"
permalink: /blog/returning-partners/
# password: "partners"  # uncomment to turn the password box back on
---

Suppose we cook together every Friday. You usually take the pots, so I start prepping the ingredients. Then we spend a month working with other people. On our first shift back, you head straight for the chopping board. Do I get out of your way just this once? And where should I head *next* Friday?

In July I wanted to give an AI teammate that problem. My advisor Eugene and I were thinking about *ad hoc teamwork*, where an agent has to cooperate with whoever shows up. I imagined a household robot cooking with a family over months. It would meet some people once, see others every week, and sometimes come back to find that a familiar person had picked up a different habit. I wanted to know what the robot should keep from each encounter and when to revise it.

A paper by Mon-Williams and colleagues made that feel within reach. Their recurrent Overcooked agent could learn that its partner was faster at some jobs and adjust how it divided the work. When the partner’s strengths switched during a game, the agent adapted. The authors suggested saving its internal state and restoring it for a future encounter with that partner. I kept thinking about what had to happen between *saving* and *restoring*. A month later, with several other people’s shifts in between, how would the cook know which experience still applied? [Mon-Williams et al., partner-switch experiment and discussion](https://papers.nips.cc/paper_files/paper/2025/file/0b8e8bfc40184226888e821620b216c9-Paper-Conference.pdf)

## What people bring back to a partnership

Imagine trying to get a friend to pick the right object out of a collection. On the first try you may need a description. Once the two of you have settled on a name, a word can do the same job. Brennan and Clark found that speakers kept using descriptions established with a particular partner even when simpler descriptions would have sufficed. For the kitchen, the equivalent might be putting a plate down in a spot where you and I have come to understand what it means. [Brennan & Clark, Conceptual Pacts and Lexical Choice in Conversation](https://web.stanford.edu/~clark/1990s/Brennan.Clark.96.pdf).

How much of that advantage could someone else pick up just by watching? Wilkes-Gibbs and Clark had a director describe unfamiliar figures to one person, then work with a replacement. On the first trial with the replacement, the time to arrange the figures depended on how that person had experienced the earlier conversation. Each condition had eight groups.

| What the replacement had experienced | Mean time on the first trial together |
|---|---:|
| Sat beside the director as a silent participant | 70 seconds |
| Watched and listened on a monitor | 128 seconds |
| Heard the conversation without seeing the figures | 217 seconds |
| Came in fresh | 196 seconds |

All four rows involved a replacement. The 70-second row is easy to misread as a reunion. Even a silent participant could bring a lot of the earlier exchange into a *new* working pair. That’s exactly the sort of explanation I’d want a good teammate experiment to be able to discover. [Wilkes-Gibbs & Clark, experiment and Table 1](https://web.stanford.edu/~clark/1990s/Wilkes-Gibbs.Clark.92.pdf).

There is a human version of our interruption, too. Galati and Brennan had speakers retell a Road Runner cartoon, varying which listener had already heard it. Speakers gave an informed listener less of the story, even with another telling in between. That suggests a concrete test for an AI cook. Give it the same last shift and the same kitchen today, but change which person had shared the earlier experience. Which decision changes? [Galati & Brennan, Attenuating Information in Spoken Communication](https://zenodo.org/records/1034355/files/Galati%26Brennan_2010_JML.pdf).

One more question in that Friday example sits outside the language studies. How much should one surprising shift count? In a reward-learning task, Behrens and colleagues found that people changed how strongly they weighted new outcomes as the environment became more volatile. A person who always takes the pots and a person who switches jobs every week can make the same surprising move this morning. A good response tomorrow might differ. Our small games let us specify both histories and score that decision. [Behrens et al., Learning the Value of Information in an Uncertain World](https://doi.org/10.1038/nn1954).

Our first proposal put a lot into that one Friday. The teammate could change. Our own cook could forget a skill while training with someone else. And a good first shift with a stranger might already teach the cook everything it needed for the second. Each possibility called for a different comparison. The first surprise was more basic. We could give a cook a memory, bring the right person back, and get exactly the same score from a cook that had forgotten them. Sometimes the team couldn’t make a meal either way. That is where the experiments begin. The three questions I would pursue now come at the end.

## The route through the experiments

1. [Before the drift test, could both cooks do the job?](/blog/returning-partners/first-kitchens/) Why remembering the cook was hard to test when the team could not make a delivery.
2. [How long should a cook trust an old habit?](/blog/returning-partners/before-the-kitchen/) We supplied the person’s name and put a price on trusting an old habit.
3. [What if A just misses one shift?](/blog/returning-partners/setting-the-kitchen/) Eugene’s one-shift interruption let us hold habits fixed.
4. [One partner, four kitchens, eleven visitors](/blog/returning-partners/one-partner-four-kitchens/) We trained the onion specialists and generalists, then invited the entire cast into all four kitchens.
5. [Thirty million steps with someone else](/blog/returning-partners/two-ways-to-remember/) We let the cook keep learning while A was away. Replay, regularization and joint training gave us three ways to interpret what survived.
6. [Who usually works Fridays?](/blog/returning-partners/who-works-fridays/) An ordinary first meeting can leave a useful record. A familiar roster can also help without one.
7. [One shift, two choices](/blog/returning-partners/single-decision-test/) We changed which opening went with an earlier success and replayed the same decision.
8. [Would a look-alike’s notebook do?](/blog/returning-partners/is-it-you/) How much of the advice could someone else supply?
9. [What does remembering a regular cost a stranger?](/blog/returning-partners/when-to-trust-the-notes/) The answer depended partly on how well the cook could read a stranger on sight.
10. [Three experiments I still want to run](/blog/returning-partners/drift-and-open-questions/) A handoff, a rehearsal budget and a first shift worth spending on exploration.

### The experimental record

[September methods and tables](/blog/returning-partners/september-october-tables/) · [October training runs and comparison tables](/blog/returning-partners/october-training-tables/) · [Training recipes and continual-learning tables](/blog/returning-partners/continual-training-tables/) · [Notebook training recipes and results by seed](/blog/returning-partners/record-and-retrieval-tables/).

---

[Before the drift test, could both cooks do the job? →](/blog/returning-partners/first-kitchens/)
