---
layout: post
title: "Who usually works Fridays?"
permalink: /blog/returning-partners/who-works-fridays/
# password: "partners"  # uncomment to turn the password box back on
---

There are two things I might learn from a month of Fridays. One is who tends to be there. The other is that the last time you and I worked together, things went much better when I handled deliveries. The first kind of familiarity can improve a cook’s score without its keeping a single useful detail about our shift.

We’d already seen why the distinction mattered. On the simple layout we trained 40 pairs of cooks independently in self-play with PPO and 39 qualified. A classifier reading the cook’s observations could name the partner out of all 39 only **35%** of the time at step 100. Restrict the candidates to the three people in that lifetime and it reached the naming criterion at a median of **52 steps**. Knowing who might show up changes how much you can infer from the same kitchen. This is why selecting a response from a library by observing an unfamiliar teammate, as in PLASTIC-Policy, was a serious alternative explanation for apparent familiarity. [Barrett et al., cooperating with new teammates](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/AIJ16-Barrett.pdf)

### Knowing the roster

In a separate experiment we drew a small circle of regulars and mixed in strangers. Telling a controller the roster bought **20.3 points per game** over treating every candidate as equally likely. Learning the roster from play bought **10.5**. Three newly fitted models then gained **15.5–18.8 points** on returns after an intervening partner on fresh lifetimes. None cleared our threshold for further investment over the *whole* schedule. A regular’s return and a newcomer’s first shift could favor different assumptions about who was at the door.

I wanted to give the cook something more personal to learn than the Friday roster. So we froze ten trained cooking policies into a menu. The learner now made one decision per shift. A fixed policy played the first 50 steps, giving every candidate response the same opening. The learner then chose one of the ten policies for the remaining 350 steps. It kept the opening, its choice, and the team’s whole-game score. Only the evaluator could try all ten endings on that game. The cook saw just the outcome it earned.

### What is one ordinary shift worth?

The menu itself was a constraint. When played from the start of a game, it contained a response that met our competence bar for only **three of ten** fresh partners. One cleared its bar by just 1.7 points. A cook can pick the best response it owns and still be a poor teammate.

Our first pilot gave each of three regulars ten scheduled visits, one per response. Matching a return to similar earlier openings bought **135 points** over pooling on one regular. It also pulled the cook away from a good response on the other two. Before investing in better matching, we tried something cheaper. The cook played one ordinary game with each of three partners and kept its notes. On the fourth encounter a regular returned. When the evaluator pointed out which earlier game belonged to that person, the cook gained **12.0 points** over reading today’s opening alone. Even an ordinary shift had left something worth finding.

To price a reunion before trying to recognize anybody, we played a simpler schedule: repeated meetings with one partner, with nobody intervening. The evaluator supplied the link. These are scores *at the indicated meeting*, averaged over ten partners.

| What the cook could consult | First meeting | Fifth | Tenth | Twentieth |
|---|---:|---:|---:|---:|
| This partner’s ordinary past games | 11.7 | 51.0 | 81.5 | 93.5 |
| Today’s opening alone | 11.7 | 11.9 | 14.2 | 13.1 |
| Another partner’s games | 11.7 | 5.3 | 1.1 | −2.7 |

We’d thought a likely reunion might make it worth sacrificing points early to try an unfamiliar response. The exploration rules we tested bought nothing over remembering ordinary play on development. One rule simply reproduced ordinary choices. On the fresh panel, the bonus and noise rules lost about five and four points per game over ten meetings. Ordinary play already gave a cook reasons to try something else after a bad shift. Whether a *different* environment could make a costly first experiment pay stayed on our list.

We could now put a price on an ordinary record, provided somebody told the cook whose it was. The next experiment took that help away. Three regulars each returned ten times, strangers came once, and nobody wore a name tag. On a new group with nine qualified partners, a rule that weighted similar openings scored **16.4 points above pooled history** on late returns. We had an example where matching helped. To see whether a trained cook used those connections, we needed to catch it making a choice.
### Sources and experiment records

For choosing a policy from behavior observed in play, see [Barrett et al., Making friends on the fly](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/AIJ16-Barrett.pdf). For our comparison, see [all the reunion curves, including every visit at horizon twenty (CSV)](/assets/returning-partners/tables/all-reunion-curves.csv) and [Notebook training recipes and results by seed](/blog/returning-partners/record-and-retrieval-tables/).


---

[← Thirty million steps with someone else](/blog/returning-partners/two-ways-to-remember/) &middot; [Series outline](/blog/returning-partners/) &middot; [One shift, two choices →](/blog/returning-partners/single-decision-test/)
