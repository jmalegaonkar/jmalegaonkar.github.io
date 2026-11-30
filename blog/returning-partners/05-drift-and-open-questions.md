---
layout: post
title: "5. What Happened to Drift, and Three Questions Worth Pursuing"
permalink: /blog/returning-partners/drift-and-open-questions/
# password: "partners"  # uncomment to turn the password box back on
---

If you remember where we started, the original motivation was *behavioral drift*: what happens when a teammate comes back with new habits?

We didn't abandon drift because it isn't real. We paused it because two different kitchen experiments taught us how easy it is for drift to become a non-issue in practice:

1. **Sometimes you can just ask.** In an early private-code kitchen where a cook could spend time clarifying an order, modeling how a partner's conventions might drift gained just **+0.08 points** on a ten-point scale (`[−0.01, 0.16]`) over assuming nobody ever changed. Simply giving the cook the option to ask for clarification was worth **+0.98 points**.
2. **Dramatic changes give themselves away.** Later, we tested partners whose behavior genuinely changed and then changed back (using successive training checkpoints as different versions of the same teammate). Sticking with an outdated response after a change could cost **244–329 points** in a single game, yet one game's score under the old response revealed the switch with **0–0.5% error**. Once you knew which style was active, knowing the specific teammate added just **3.7 points** on average.

Before we study the Friday when your habits change, there are three sharper questions about the Fridays leading up to it that deserve their own experiments.

## 1. How much of a reunion requires *both* teammates to remember?

Our Overcooked experiments showed how to measure reliance on linked history at a single decision, but frozen partners can only ever test *your* memory of *their* fixed style. A real relationship needs partners who remember too.

Imagine two collaborators who work out a shared routine, spend several shifts working with other people, and then reunite. How much of that reunion's benefit can be handed to a well-informed stranger (someone who overheard the original session or was given a two-line briefing), and how much exists only because *both* of you lived through it? Human reference-game studies (**Schober & Clark, 1989**; **Wilkes-Gibbs & Clark, 1992**; **Gorman et al., 2013**; **Metzing & Brennan, 2003**) already give us the exact controls to separate portable information from shared participation, and running the same protocol on both humans and notebook-keeping language agents is a clean next step.

## 2. Can we predict *preventable* forgetting before it happens?

This is the standalone question that grew out of our 30M-step `A → B → A` continual-learning runs. Suppose a cook is competent with partner `A`, is about to start training with partner `B`, and has a fixed budget of rehearsal to protect old partnerships.

One partnership might be about to lose 100 points, where that rehearsal can only save 2. Another might lose 25 points, where the same rehearsal saves 20. A perfect risk predictor spends the budget on the wrong partner. Work on language models (**Jin & Ren, 2024**) already forecasts forgetting to target replay; in cooperative RL, the open question is whether we can predict **preventable loss in team points** on unseen partner pairs, before the first training update with `B`, well enough to beat uniform rehearsal while still learning `B`.

## 3. When is it worth paying to learn a teammate firsthand?

If a look-alike stranger's notebook can recover 82% of the value of a teammate's own record, why spend part of your first shift together experimenting?

To test this cleanly, keep today's task, the cost of trying an unusual move, and the number of future shifts identical, and vary *whom* those future shifts are with: this specific person, a stranger known to share their convention, or someone drawn independently (mirroring the horizon manipulation of **Wilson et al., 2014**). Count the dishes you give up today alongside the ones you earn later. If ordinary play already teaches you everything a costly trial would reveal, the practical answer is simple: skip the experiment and just start cooking.

<!-- TODO: Add a short 2–3 sentence personal sign-off wrapping up what this whole journey taught you about evaluating AI teammates. -->

---

## References

* Barrett, S., Rosenfeld, A., Kraus, S., & Stone, P. (2017). Making friends on the fly: Cooperating with new teammates. *Artificial Intelligence*, 242, 132–171.
* Carroll, M., Shah, R., Ho, M. K., Griffiths, T. L., Seshia, S. A., Abbeel, P., & Dragan, A. (2019). On the utility of learning about humans for human–AI coordination. *NeurIPS*.
* Chu, et al. (2026). PeerMem. *arXiv:2611.09990*.
* Collins, A., & Koechlin, E. (2012). Reasoning, learning, and creativity: Frontal lobe function and human decision-making. *PLoS Biology*, 10(3), e1001293.
* Espeholt, L., et al. (2018). IMPALA: Scalable distributed deep-RL with importance weighted actor–learner architectures. *ICML*.
* Gao, et al. (2026). Testing interchangeability in LLM agent teams. *arXiv:2609.05279*.
* Gessler, T., Dizdarevic, T., Calinescu, A., Ellis, B., Lupu, A., & Foerster, J. (2025). OvercookedV2: Rethinking Overcooked for zero-shot coordination. *ICLR*.
* Gorman, K. S., Gegg-Harrison, W., Marsh, C. R., & Tanenhaus, M. K. (2013). What's learned together stays together: Speakers' choice of referring expression reflects shared experience. *JEP: Learning, Memory, and Cognition*, 39(3).
* Hawkins, R. D., Franke, M., Frank, M. C., Goldberg, A. E., Smith, K., Griffiths, T. L., & Goodman, N. D. (2023). From partners to populations: A hierarchical Bayesian account of coordination and convention. *Psychological Review*, 130(4).
* Jin, X., & Ren, X. (2024). Demystifying forgetting in language model fine-tuning with statistical analysis of example associations. *ICML*.
* Kirkpatrick, J., et al. (2017). Overcoming catastrophic forgetting in neural networks. *PNAS*, 114(13), 3521–3526.
* Metzing, C., & Brennan, S. E. (2003). When conceptual pacts are broken: Partner-specific effects on the comprehension of referring expressions. *Journal of Memory and Language*, 49(2), 201–213.
* Min, S., Lyu, X., Holtzman, A., Artetxe, M., Lewis, M., Hajishirzi, H., & Zettlemoyer, L. (2022). Rethinking the role of demonstrations: What makes in-context learning work? *EMNLP*.
* Mon-Williams, R., et al. (2025). Partner modelling emerges in recurrent agents (but only when it matters). *NeurIPS*.
* Rolnick, D., Ahuja, A., Schwarz, J., Lillicrap, T., & Wayne, G. (2019). Experience replay for continual learning. *NeurIPS*.
* Schober, M. F., & Clark, H. H. (1989). Understanding by addressees and overhearers. *Cognitive Psychology*, 21(2), 211–232.
* Schwarz, J., et al. (2018). Progress & Compress: A scalable framework for continual learning. *ICML*.
* Strouse, D., McKee, K., Botvinick, M., Hughes, E., & Everett, R. (2021). Collaborating with humans without human data. *NeurIPS*.
* Wilkes-Gibbs, D., & Clark, H. H. (1992). Coordinating beliefs in conversation. *Journal of Memory and Language*, 31(2), 183–194.
* Wilson, R. C., Geana, A., White, J. M., Ludvig, E. A., & Cohen, J. D. (2014). Humans use directed and random exploration to solve the explore–exploit dilemma. *JEP: General*, 143(6), 2074–2081.
* Yu, C., Gao, J., Liu, W., Xu, B., Tang, H., Yang, J., Wang, Y., & Wu, Y. (2023). Learning zero-shot cooperation with humans, assuming humans are biased. *ICLR*.

---

Prev: [4. Is It You, or Just Someone Like You?](/blog/returning-partners/is-it-you/)
