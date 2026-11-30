---
layout: post
title: "One shift, two choices"
permalink: /blog/returning-partners/single-decision-test/
# password: "partners"  # uncomment to turn the password box back on
---

Imagine an index card for each earlier shift. At the top is what the teammate did in the opening. Underneath is the response the cook chose and the score they earned together. Suppose response 4 has been paying well all week. A cook could quite reasonably try it again without consulting the top half of any card.

We built a simple retrieval rule. A trained reader predicted how the responses would do from the current opening. The rule could then give more weight to past games whose openings resembled today’s. On a new cast of ten partners, we scored late returns where the cook had seen this regular at least five times and had just worked with someone else.

| What the controller had on those returns | Points per game |
|---|---:|
| Current opening alone | 56.7 |
| Opening plus pooled history | 74.7 |
| Opening plus similarity-weighted history | 83.5 |
| Same retrieval rule, earlier choices and scores re-paired with other openings | 64.7 |

Pooling lets the cook use everything it knows about which responses usually pay. The correct links bought another **8.8 points** over that. Deliberately giving the cook wrong links cost more, **18.8 points** relative to the intact rule. The first comparison tells you what matching added to an already useful history. The second tells you how much it mattered to keep the connections straight.

### Would the notes change this particular shift?

There’s a wrinkle in those comparisons. A different choice on shift five changes what goes into the notebook on shift six. To measure the immediate effect, we replayed the *same decision twice*. We held the current game, its 50-step opening and the genuine history fixed. In the second copy, we reassigned earlier response–score pairs to other openings. We scored both choices. Only the genuine choice entered the next shift’s history.

The first disagreement in the saved replay was the cook’s **seventh meeting with partner 61**. With its genuine cards the rule chose response 3 and the team earned **200 points**. With the same cards re-paired it chose response 8 and earned **60** on the very same game. Across 13,125 late returns in 1,200 lifetimes, keeping the links intact changed 39.9% of choices and earned the rule **19.19 extra points per return** (95% interval 17.69–20.64).

### Could a trained cook read its own cards?

We trained recurrent and attention-based selectors using reward from PPO or regression on game scores. Some regression learners even saw what *all ten* responses would have earned during training. Erasing the twelve regression learners’ records cost them **35–49 points** on late returns. Re-pairing the records for their runs changed each learner’s late-return score by **less than half a point**. Learning which menu slots generally paid in a lifetime was one way history could help even with the links scrambled.

We crossed the writer of the notebook with the reader. Here every comparison is the immediate value of keeping the links intact at the same decision. Of 24 frozen learners, 23 reproduced their original score within our CPU replay tolerance and entered this comparison.

| Who made the choice? | Whose notebook? | Points from intact links |
|---|---|---:|
| Retrieval rule | Its own | +19.19 |
| Learned selector | Its own | −0.38 to +0.66 |
| Learned selector | Retrieval rule’s | −0.35 to +0.73 |
| Retrieval rule | Learner’s | +14.16 to +16.71 |

Every one of those 23 learners collected a notebook the rule could use. Handing the learner the rule’s notebook did little. Yet over the *whole lifetime*, which includes strangers, the plain PPO selectors earned **75.8–79.2 points per game**, ahead of the rule’s **71.6**. I’d want both numbers if I were choosing a teammate: what did it earn, and which experience helped it earn that?

We also trained attention students to imitate the choices of the retrieval rule. Plain imitation gave **19–20 points** from intact links on validation. Adding explicitly re-paired training examples bought only **0.63** more points in actual games over plain imitation (95% interval −0.01 to 1.27). In a follow-up, students that also received the reader’s opening predictions gained **20–25 points** from intact links on a new cast. So at least one training procedure produced a learner that benefited from the right connections. Several training details changed across these experiments. Exactly why PPO and score regression missed the opportunity is still open.

Other fields have versions of this problem. Min and colleagues found language tasks where demonstrations still helped after the example labels were randomized. Gao and colleagues gave a replacement agent the notebook of someone in the same role on another team. On one cooking task the imported notebook helped in one seat and hurt in the other. Those studies suggested a sharper test for our cook: give the substitute notebook every chance to be useful. [Min et al., demonstration labels](https://aclanthology.org/2022.emnlp-main.759/) · [Gao et al., replacement teammates](https://arxiv.org/abs/2609.05279)

Now suppose somebody else opens a shift just like you and likes the same division of labor. If their notes buy me the same 200-point dinner, what have I actually learned about *you*?
### Sources and experiment records

[Notebook training recipes and results by seed](/blog/returning-partners/record-and-retrieval-tables/) includes the response readers, the training budgets and every test seed. [Download the results of changing a single decision by partner (CSV)](/assets/returning-partners/tables/same-decision-partners-114.csv). The imitation stage that lets the student take its own actions follows [Ross, Gordon & Bagnell, imitation learning on the learner’s own histories](https://proceedings.mlr.press/v15/ross11a.html).


---

[← Who usually works Fridays?](/blog/returning-partners/who-works-fridays/) &middot; [Series outline](/blog/returning-partners/) &middot; [Would a look-alike’s notebook do? →](/blog/returning-partners/is-it-you/)
