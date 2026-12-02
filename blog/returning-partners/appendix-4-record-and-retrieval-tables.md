---
layout: post
title: "How we trained and evaluated the notebook readers"
permalink: /blog/returning-partners/record-and-retrieval-tables/
---

These studies start with recorded Overcooked games. The cook plays a common opening and chooses one of ten frozen response policies to finish the shift. An encounter earns team points over the entire game, opening included. Resampling a lifetime from those games is cheap. A million sampled lifetimes here has a different cost and meaning from a million live kitchen steps.

## Who trained on what?

| Model or controller | Training examples and budget | Selection and evaluation |
|---|---|---|
| Roster classifier | 128-unit GRU predicting the cast member, cross-entropy, Adam 0.001, at most 12,000 updates of 64 encounters | Validation early stopping; the fit table below lists retained and stopping updates |
| Opening matcher | Six hundred openings from each of ten development partners for fitting, 200 per partner held out | Retained update 2,500 of 6,000. Frozen before fresh openings were read |
| Opening score reader | Ridge regression from an opening summary and development predictions to ten response scores, 12,600 openings from 21 certified training partners, penalty 0.1 | Closed-form fit. At test it sees the opening and predicts all ten scores |
| Pooled, retrieved, shuffled and identity-supplied records | Fixed rules for combining earlier response scores with current evidence | Rule settings selected on development data. Supplying the record link gives privileged information |
| PPO selectors | GRU or attention, fixed or randomly relabelled menu, 3 training seeds, 2,000 updates × 1,024 sampled lifetimes, 4 epochs × 4 minibatches, learning rate 0.0003 | Only the selected response’s outcome during play. Kept weights by whole-lifetime validation score, checked every 50 updates |
| Regression selectors | Same two memories, relabelled menu, supervised score prediction for the chosen response or all ten, 3 seeds and the same update budget as PPO | Same validation rule. The two feedback conditions differ in what outcomes the learner can see during training |
| Imitation students | Relabelled attention, teacher action on every visit, plain or with re-paired examples. Stage 1 used 12,000 teacher lifetimes. Stage 2 added 6,000 lifetimes from each of two students, labelled by the teacher | 16,000 updates of 64 lifetimes in each stage, final weights, 3 seeds. Own-history training exposes the student to the consequences of its earlier choices |
| Imitation students with reader input | Same training budget and per-seed initialization, plus the reader’s ten predicted scores in current menu order. One teacher retrieved anonymously, the other had the correct partner link | New input weights started at zero. The students saw no identity. Tested frozen alongside the earlier plain students on seeds 80–89 |
| Decision replays, donor substitutions and choice timing | Rescore the available continuations after changing the record or how a frozen controller chooses between two responses | No additional policy training in these comparisons |

For the later selectors, 21 of the 22 partner seeds 10–31 qualified for training. Seeds 40–49 served as validation. Separate reads used seeds 50–58, 60–69, 70–79 and 80–89 as the studies progressed. In a ten-partner panel, a lifetime had three regulars who came ten times and seven newcomers who came once. “Late after someone else” means at least five earlier meetings and a different teammate on the immediately preceding visit. A learner’s training seed, a partner’s training seed and a lifetime draw are three different sources of variation.

## The reported comparisons



<details markdown="1">
<summary>Ten candidate partners or forty? The early simple-layout screen</summary>

| test_time_simple | 10 seeds (84f4e1f) | 40 seeds (a8fbbfe) |
|---|---|---|
| members, triples played (in the pool) | 10, 98 (98) | 39, 120 (7,198) |
| classifier accuracy at steps 20, 100, 399 | 0.18, 0.59, 0.81 | 0.07, 0.35, 0.62 |
| shuffled-label control at step 399 (chance) | 0.08 (0.10) | 0.02 (0.026) |
| median naming step, share named by step 400 | 80, 94 percent | 52, 97.8 percent |
| informed (switch at 0) | 137.6 | 143.5 |
| H_ret in the cook's view | 16.7 [15.3, 18.1] | 20.0 [18.6, 21.4] |
| share of informed | 12.2 percent | 14.0 percent |

</details>



<details markdown="1">
<summary>Separating the roster from reward evidence (study 91)</summary>

| benefit | mean | interval over circles (the rule's) | interval over lifetimes | demonstrated |
|---|---|---|---|---|
| possible: roster minus population | +20.3 | [15.3, 25.6] | [17.6, 22.9] | yes |
| obtained: learned_joint minus population (the rule's) | +10.5 | [6.1, 14.9] | [7.8, 13.0] | no: below the bar |
| obtained: learned_evidence minus population | +8.1 | [3.8, 12.5] | | no; decides nothing |

| gain | all encounters | regulars' first meetings | regulars' returns | newcomers |
|---|---|---|---|---|
| learned_joint minus population | +10.5 [6.1, 14.9] | −5.5 [−10.1, −0.5] | **+21.3 [15.6, 27.5]** | −2.3 [−8.7, 4.1] |
| learned_evidence minus population | +8.1 [3.8, 12.5] | −10.0 [−15.8, −4.4] | +21.0 [15.5, 26.8] | −5.9 [−11.9, −0.2] |
| roster minus population | +20.3 [15.3, 25.6] | +27.5 [22.0, 33.7] | +26.4 [19.4, 33.3] | −10.7 [−18.4, −3.8] |
| roster minus learned_joint | +9.9 [7.4, 12.3] | +33.0 [28.8, 37.8] | +5.1 [1.7, 8.6] | −8.3 [−13.8, −2.8] |

| regular's return | encounters | lifetimes | learned_joint minus population | roster minus population | share learned_joint obtains |
|---|---|---|---|---|---|
| same member as the previous encounter | 591 | 238 | +29.9 [23.1, 37.8] | +31.6 [23.0, 40.4] | 0.95 [0.80, 1.15] |
| after a different member | 980 | all 256 | **+17.7 [11.0, 24.7]** | +24.8 [17.4, 32.4] | 0.71 [0.56, 0.84] |

</details>



<details markdown="1">
<summary>Replicating the roster comparison (study 92)</summary>

| belief | all encounters | returns after a different member | criterion | gate |
|---|---|---|---|---|
| model1 | +9.6 [5.9, 13.0] | **+18.8 [13.8, 23.8]** | met | not met |
| model2 | +10.3 [6.5, 13.9] | **+18.2 [11.4, 24.5]** | met | not met |
| model3 | +7.0 [2.8, 11.0] | **+15.5 [10.2, 21.1]** | met | not met |
| section 91's belief (model0, the reference) | +8.5 [4.3, 12.8] | +17.2 [11.0, 23.9] | decides nothing | |

| learned_joint minus population | all encounters | returns after a different member |
|---|---|---|
| each model's mean | 9.6, 10.3, 7.0 (spread 3.4) | 18.8, 18.2, 15.5 (spread 3.4) |
| averaged over the models, circle interval (conditional on these three fits) | +9.0 [5.5, 12.3] | +17.5 [12.6, 22.5] |
| crossed bootstrap over models and circles | **+9.0 [4.8, 12.7]**, sd 2.0 | **+17.5 [12.3, 23.3]**, sd 2.8 |

| belief | population | learned_joint | learned_evidence | roster | familiarity gain |
|---|---|---|---|---|---|
| model1 | 84.3 | 93.9 | 93.5 | 103.6 | +9.6 |
| model2 | 85.8 | 96.2 | 95.3 | 105.7 | +10.3 |
| model3 | 89.4 | 96.4 | 94.8 | 104.4 | +7.0 |
| model0 | 86.8 | 95.3 | 94.4 | 105.3 | +8.5 |

| belief | regulars' first meetings | returns | after a different member | repeats | newcomers |
|---|---|---|---|---|---|
| model1 | −6.1 [−10.7, −1.7] | +20.0 [14.7, 24.7] | +18.8 [13.8, 23.8] | +21.5 [13.6, 29.6] | −2.6 [−9.2, 4.4] |
| model2 | −5.8 [−9.7, −1.9] | +20.3 [15.0, 25.5] | +18.2 [11.4, 24.5] | +24.6 [17.6, 31.3] | +0.1 [−5.4, 6.3] |
| model3 | −8.5 [−13.2, −4.1] | +18.7 [13.9, 24.0] | +15.5 [10.2, 21.1] | +25.0 [17.9, 32.5] | **−11.2 [−17.1, −5.2]** |
| model0 | −10.9 [−15.4, −6.8] | +20.5 [14.4, 26.4] | +17.2 [11.0, 23.9] | +27.8 [19.5, 35.1] | −4.1 [−9.0, 0.8] |

| belief | record seed | fit seed | temperature | kept at | stopped at | validation loss | held-out accuracy at step 399 | dishes alone |
|---|---|---|---|---|---|---|---|---|
| model1 | 9211 | 9221 | 1.32 | 3,500 | 6,500 | 2.19 | 0.452 | 0.079 |
| model2 | 9212 | 9222 | 1.15 | 2,500 | 5,500 | 2.27 | 0.441 | 0.071 |
| model3 | 9213 | 9223 | 1.32 | 3,500 | 6,500 | 2.16 | 0.466 | 0.068 |
| model0 (section 91's) | 9103 | 9105 | 1.15 | 2,500 | 5,500 | 2.26 | 0.443 | 0.080 |

</details>



<details markdown="1">
<summary>Can the menu serve the fresh partners? (study 102)</summary>

| Fresh target | Selected development response | Held-out score | Bar | Margin |
|---|---:|---:|---:|---:|
| 0 | 0 | 184.6 | 159.52 | +25.08 |
| 2 | 4 | 155.8 | 154.08 | +1.72 |
| 6 | 0 | 165.8 | 150.56 | +15.24 |

| Block | Targets covered | Own record | Pooled over all ten | Another target's record |
|---|---:|---:|---:|---:|
| Development responses, fresh targets | 3/10 | 121.55 | 18.56 | −30.45 |
| Fresh responses, development targets | 2/10 | 74.45 | 1.18 | −41.02 |

</details>



<details markdown="1">
<summary>Scheduled visits and anonymous retrieval (study 103)</summary>

| Primary check (50-step opening) | Paired difference in game points [95% interval] | Required lower bound | Result |
|---|---:|---:|---|
| Retrieval minus opening-aware pooling, target 2 | +134.8 [113.9, 160.2] | >0 | Pass |
| Same, equal-weight mean of the three regulars | +33.4 [27.0, 41.2] | >0 | Pass |
| Retrieval minus shuffled links, target 2 | +97.1 [83.4, 114.7] | >0 | Pass |
| Same, three-regular mean | +41.5 [35.8, 48.6] | >0 | Pass |
| Retrieval minus opening-aware pooling, target 0 | −23.9 [−38.8, −12.0] | >−10 | Fail |
| Same, target 6 | −10.6 [−23.1, +2.1] | >−10 | Fail |

| Arm | Target 0 | Target 2 | Target 6 | Regular mean | Seven newcomers, mean |
|---|---:|---:|---:|---:|---:|
| Current opening alone | 37.2 | 65.0 | 29.2 | 43.8 | 0.9 |
| Opening-aware pooling | 109.7 | −71.6 | 76.8 | 38.3 | −23.0 |
| Anonymous retrieval | 85.8 | 63.1 | 66.2 | 71.7 | −27.7 |
| Shuffled links (all six permutations) | 77.8 | −34.0 | 46.9 | 30.2 | −27.3 |
| Supplied identity, one game per response | 128.1 | 132.2 | 99.5 | 119.9 | 0.9 |
| Supplied identity, all acquisition games | 139.8 | 144.4 | 108.4 | 130.9 | 0.9 |
| Keep opening response 3 | −152.6 | 120.0 | −55.8 | −29.5 | 0.9 |

</details>



<details markdown="1">
<summary>One ordinary meeting (study 104)</summary>

| Check (50-step opening, returns) | Paired difference in game points [95% interval] | Required | Result |
|---|---:|---:|---|
| Supplied link minus current-only | +12.0 [9.0, 14.6] | lower bound >0 | Holds |
| Same, size of the estimate | +12.0 | ≥10 | Holds |
| Supplied link minus pooled history | +8.3 [6.0, 10.6] | lower bound >0 | Holds |

| Arm | On a return | With a newcomer | Plays another response than current-only (returns) |
|---|---:|---:|---:|
| Current-only | 13.8 [8.8, 18.7] | 13.8 | |
| Pooled history | 17.5 [13.6, 21.2] | 9.4 [5.3, 13.6] | 42% |
| Anonymous retrieval | 20.4 [16.3, 24.6] | 12.8 [8.5, 17.0] | 38% |
| Shuffled links (all six permutations) | 18.0 [14.1, 21.8] | 11.5 [7.2, 15.5] | 35% |
| Supplied link | 25.8 [21.2, 30.0] | 13.8 | 27% |
| Known partner (reference) | 109.2 [104.8, 111.8] | 13.8 | 77% |

| How the first meeting scored | Share of returns | Current-only repeats that response | Supplied link repeats it | Return score, current-only | Return score, supplied link | Gain | Share of the whole gain |
|---|---:|---:|---:|---:|---:|---:|---:|
| Above zero (mean +81.7) | 52% | 30% | 39% | 27.6 | 46.8 | +19.2 | 84% |
| Zero | 7% | 32% | 4% | 12.2 | 7.0 | −5.3 | −3% |
| Below zero (mean −77.0) | 40% | 21% | 0.1% | −3.8 | 1.9 | +5.8 | 19% |

</details>



<details markdown="1">
<summary>When the partner really changes (study 105)</summary>

| Proposed check | Needed | Found | Result |
|---|---|---|---|
| The preferred response reverses and returns, with responses that work | at least 4 of 6 lineages | 4 | Holds |
| One game does not settle whether the teammate changed | median best one-game error of at least 5% | 0.0% | Fails |
| The opening leaves work for history | mean headroom of at least 10 points | 28.7 | Holds |

| Lineage | Response chosen at checkpoints 1, 2, 3 | Old response at 1, 2, 3 | New response at 1, 2, 3 | Keeping the old one after the change costs | Taking the new one early costs | Keeping the new one after the return costs |
|---|---|---|---|---:|---:|---:|
| seed 0, 0→4→0 | fresh 0, fresh 2, fresh 0 | 185.4, −148.0, 166.8 | −162.0, 172.8, −139.0 | 320.8 [309.4, 332.6] | 347.4 [335.2, 358.8] | 305.8 [288.2, 323.8] |
| seed 1, 0→4→0 | fresh 0, dev 3, fresh 0 | 169.2, −133.6, 181.0 | −145.4, 195.2, −166.2 | 328.8 [319.0, 338.2] | 314.6 [302.0, 326.8] | 347.2 [339.0, 355.4] |
| seed 2, 0→4→0 | fresh 0, dev 3, fresh 0 | 188.4, −143.6, 159.0 | −106.0, 165.0, −143.8 | 308.6 [296.8, 319.6] | 294.4 [275.6, 312.6] | 302.8 [289.8, 315.2] |
| seed 0, 4→0→4 | dev 3, fresh 0, dev 3 | 176.6, −137.2, 177.6 | −151.4, 167.2, −142.6 | 304.4 [292.4, 314.8] | 328.0 [316.2, 338.8] | 320.2 [307.8, 331.4] |
| seed 1, 4→0→4 | dev 3, fresh 0, dev 3 | 188.4, −90.4, 122.8 | −163.4, 153.6, −165.6 | 244.0 [225.0, 262.0] | 351.8 [343.2, 360.4] | 288.4 [273.4, 303.4] |
| seed 2, 4→0→4 | fresh 2, fresh 0, dev 5 | 169.2, −163.0, 28.6 | −149.4, 152.2, −15.4 | 315.2 [304.2, 326.0] | 318.6 [304.6, 332.0] | 44.0 [36.2, 52.4] |

| Controller | Checkpoint 1 | Checkpoint 2 | Checkpoint 3 | All 18 |
|---|---:|---:|---:|---:|
| The old response kept | 129.0 | −97.6 | 92.6 | 41.4 |
| The simple opening reader | 101.9 | 123.4 | 57.9 | 94.4 |
| The pooled response for the true mode | 127.8 | 134.8 | 95.5 | 119.4 |
| This teammate's own best response | 129.0 | 136.2 | 104.1 | 123.1 |
| The opening response kept | 22.6 | 26.1 | −12.7 | 12.0 |
| (The lineage's own coworker, after the same opening) | 144.7 | 149.1 | 127.0 | 140.3 |

</details>



<details markdown="1">
<summary>What the next meeting is worth (study 106)</summary>

| Points at the indicated visit | 1st | 2nd | 3rd | 5th | 10th | 20th |
|---|---:|---:|---:|---:|---:|---:|
| Supplied own record, greedy choice | 11.7 | 25.3 | 34.3 | 51.0 | 81.5 | 93.5 |
| Current opening alone | 11.7 | 12.8 | 12.2 | 11.9 | 14.2 | 13.1 |
| Another partner's record, greedy choice | 11.7 | 11.7 | 9.1 | 5.3 | 1.1 | −2.7 |
| Known-partner menu reference | 108.0 | 108.2 | 109.7 | 110.6 | 109.9 | 108.1 |

</details>



<details markdown="1">
<summary>Returns without names (study 107)</summary>

| Controller | Regular, first meeting | Regular, fourth meeting | Regular, tenth meeting | Late returns (meetings 6–10) | Newcomers | Whole stream |
|---|---:|---:|---:|---:|---:|---:|
| Opening only | 12.3 | 10.7 | 14.2 | 12.1 | 13.3 | 12.1 |
| Pooled history | 11.1 | 17.3 | 33.1 | 28.1 | −2.5 | 17.5 |
| Anonymous retrieval | 10.1 | 25.1 | 49.1 | 42.7 | −0.2 | 25.5 |
| Shuffled links | 10.2 | 14.7 | 21.5 | 19.2 | −4.4 | 12.7 |
| Evaluator-supplied record | 12.3 | 43.6 | 81.9 | 71.6 | 13.3 | 45.1 |

</details>



<details markdown="1">
<summary>The frozen retrieval rule on a new cast (study 108)</summary>

| Controller | Regular, first meeting | Regular, fourth meeting | Regular, tenth meeting | Late returns | Newcomers | Whole stream |
|---|---:|---:|---:|---:|---:|---:|
| Opening only | −3.5 | 1.4 | −0.6 | 0.6 | 0.6 | −0.4 |
| Pooled history | −3.6 | 16.6 | 27.9 | 27.1 | −8.1 | 14.3 |
| Anonymous retrieval | −2.6 | 23.4 | 45.4 | 43.5 | −4.6 | 24.0 |
| Shuffled links | −3.4 | 16.8 | 22.3 | 21.2 | −10.1 | 10.9 |
| Evaluator-supplied record | −3.5 | 49.8 | 82.5 | 75.7 | 0.6 | 45.2 |

</details>



<details markdown="1">
<summary>Reward-trained selectors (study 109)</summary>

| PPO selector | Record carried | Carried minus shuffled | Carried minus wiped | Whole lifetime, carried |
|---|---:|---:|---:|---:|
| Plain GRU | 51.5, 51.6, 54.6 | +0.1, −0.1, −0.1 | +0.2, −0.5, +2.0 | 51.3, 51.6, 54.8 |
| Plain attention | 55.4, 58.5, 54.3 | −0.1, +0.2, −0.2 | +3.4, +3.1, +3.8 | 55.0, 57.8, 54.1 |
| Relabelled GRU | 46.2, 46.0, 48.1 | +1.6, +0.7, +0.9 | +38.5, +35.7, +37.2 | 40.6, 41.0, 43.0 |
| Relabelled attention | 48.8, 43.6, 50.4 | +0.3, +0.4, +0.4 | +41.4, +38.6, +45.1 | 42.2, 39.7, 43.7 |

| Hand-built controller with the trained reader | Late return after someone else | Newcomer | Whole lifetime |
|---|---:|---:|---:|
| Opening reader alone | 44.6 | 40.3 | 43.2 |
| Pooled history | 54.2 | 35.3 | 49.4 |
| Anonymous retrieval | 62.7 | 27.9 | 51.9 |
| Shuffled links | 43.5 | 28.3 | 41.0 |
| Link supplied | 90.6 | 40.3 | 73.5 |

</details>



<details markdown="1">
<summary>Training on chosen or full feedback (study 110)</summary>

| Selector | Scores used for regression in training | Record carried | Carried minus shuffled | Carried minus wiped |
|---|---|---:|---:|---:|
| Attention | All ten | 64.7, 61.6, 61.7 | +0.1, +0.2, 0.0 | +40.8, +37.6, +38.8 |
| Attention | Chosen only | 61.1, 58.1, 60.6 | +0.3, −0.1, 0.0 | +36.9, +35.6, +37.1 |
| GRU | All ten | 61.5, 65.8, 63.9 | 0.0, +0.1, −0.4 | +34.8, +43.5, +40.6 |
| GRU | Chosen only | 68.3, 68.6, 69.2 | −0.2, −0.1, −0.1 | +45.3, +48.9, +47.8 |

| Hand-built controller with trained opening reader | Late return after someone else | Newcomer | Whole lifetime |
|---|---:|---:|---:|
| Reader alone | 56.7 | 58.5 | 57.9 |
| Pooled history | 74.7 | 57.6 | 68.6 |
| Anonymous retrieval | 83.5 | 49.8 | 71.6 |
| Shuffled links | 64.7 | 49.6 | 60.0 |
| Link supplied | 104.5 | 58.5 | 88.0 |

</details>



<details markdown="1">
<summary>Other partners with similar openings (study 112)</summary>

| Record at the decision or paired difference | Section 110 cast (10 targets) | Section 108 cast (9 targets) |
|---|---:|---:|
| Genuine history as played | 80.8 | 60.4 |
| Own teammate’s record, independently redrawn | 79.5 | 58.1 |
| Nearest donor by opening similarity | 54.4 | 47.7 |
| Random donor, averaged across the bank | 36.3 | 23.5 |
| Returning teammate’s entries removed, everyone else’s kept | 37.6 | 23.6 |
| Opening reader with all history removed | 52.0 | 43.1 |
| Nearest donor minus random donor, 95% interval | +18.1 [14.5, 21.5] | +24.2 [21.0, 28.6] |
| Own minus nearest donor, 95% interval | **+25.1 [19.7, 29.4]** | **+10.4 [6.4, 15.0]** |
| Own minus nearest among credible opening matches | +20.0 [14.8, 25.1] (8 targets) | +9.1 [4.5, 18.6] (3 targets) |
| Own minus donor chosen by predicted response scores, all targets | +22.4 [17.4, 26.8] | +15.9 [12.2, 22.3] |
| Genuine history minus history built by playing with the nearest donor | +25.2 [19.9, 29.3] | +14.9 [10.5, 20.9] |

</details>



<details markdown="1">
<summary>Fresh confirmation and the wider donor bank (study 113)</summary>

| Decision or comparison | Frozen bank of 10 donors | Secondary bank of 29 donors |
|---|---:|---:|
| Own record, redrawn | 65.9 | 65.9 |
| Nearest donor by the opening matcher | 58.4 | 55.0 |
| Random donor | 25.2 | 24.1 |
| Target’s earlier entries removed, other entries kept | 25.3 | 25.3 |
| Nearest minus random, matcher | +33.2 [29.5, 36.7] | +30.9 [26.4, 34.3] |
| Own minus nearest, matcher, all targets | **+7.5 [4.2, 11.4]** | +10.9 [7.3, 15.6] |
| Own minus nearest, matcher, credible matches | +5.6 [0.8, 10.2] (6) | +4.8 [1.4, 9.9] (8) |
| Own minus nearest, response-profile reader, all targets | +18.7 [15.4, 24.1] | +13.7 [10.3, 18.5] |
| Own minus nearest, response-profile reader, credible matches | +3.5 [−0.1, 8.4] (6) | +3.8 [0.2, 9.8] (6) |

</details>



<details markdown="1">
<summary>Exchanging the whole history (study 115)</summary>

| Reader | Collector | Intact game score | Intact minus shuffled, points on late returns | Meeting the 10-point rule |
|---|---|---:|---:|---:|
| Retrieval reference | Reference | 83.51 | +19.19 [17.69, 20.64] | 1/1 |
| Frozen learner | Same learner | 58.03 to 80.76 | −0.38 to +0.66 | 0/23 |
| Frozen learner | Reference | 58.12 to 80.49 | −0.35 to +0.73 | 0/23 |
| Retrieval reference | Learner | 77.26 to 80.61 | +14.16 to +16.71 | 23/23 |

</details>



<details markdown="1">
<summary>Teaching the selector to imitate (study 116)</summary>

| Final checkpoint, points per game | Plain (three seeds) | Paired (three seeds) | Retrieval teacher | Opening reader |
|---|---:|---:|---:|---:|
| Late return after a different teammate | 67.9–68.7 | 68.7–69.2 | 74.2 | 59.1 |
| First visit of the lifetime | 15.2–17.5 | 12.7–15.7 | 61.1 | 61.1 |
| Newcomers | 28.4–30.8 | 29.1–30.2 | 39.8 | 59.1 |
| Whole lifetime | 52.1–52.9 | 52.2–53.3 | 62.7 | 58.5 |

</details>



<details markdown="1">
<summary>What would changing only the first action buy? (study 117)</summary>

We froze the six imitation students and replaced just the first action of the lifetime. Across 1,200 first visits, the students earned 12.73–17.47 points. A reader fit using only the student’s visible inputs earned 30.30. The reader with the known menu order earned 61.13. Giving each student that last reader’s first action raised its whole-lifetime mean by 1.66–2.51. Even after the replacement, the students averaged 53.84–55.15 over the lifetime, against the reader’s 58.53. There was still a problem to solve on later visits. [Every student and scoring window](/assets/returning-partners/tables/first-action-117.csv).

</details>

<details markdown="1">
<summary>Giving students an opening reader (study 118)</summary>

| Final students | Late return minus reader | Newcomer minus reader | Whole lifetime minus reader | Intact minus re-paired at the same decision |
|---|---:|---:|---:|---:|
| A, anonymous teacher | +11.44 [10.23, 12.62] | −24.71 [−26.39, −23.09] | −0.69 [−1.37, −0.01] | +17.74 to +19.31 |
| B, identity-supplied teacher | +3.58 [2.64, 4.53] | −7.88 [−9.19, −6.66] | −0.86 [−1.38, −0.33] | +3.99 to +5.25 |

</details>



<details markdown="1">
<summary>Frozen students on ten fresh partners (study 119)</summary>

| Frozen students | Late return minus reader | Whole lifetime minus reader | Newcomer minus reader | Same-decision memory gain, seeds 0 / 1 / 2 |
|---|---:|---:|---:|---:|
| 118 A, anonymous teacher | +38.47 [36.98, 39.95] | +23.31 [22.56, 24.02] | +4.27 [2.76, 5.70] | +20.39 / +24.63 / +23.17 |
| 118 B, identity-supplied teacher | +16.60 [15.54, 17.74] | +9.40 [8.86, 9.94] | +0.69 [−0.47, 1.76] | +7.80 / +7.95 / +8.50 |
| 116 plain, reported alongside | +32.55 [31.19, 33.91] | +17.01 [16.27, 17.75] | −0.88 [−2.53, 0.73] | +21.52 / +19.89 / +20.21 |

</details>



<details markdown="1">
<summary>When to let memory overrule the opening (study 120)</summary>

| Primary cast | Rule minus matched random timing | Seeds 0 / 1 / 2 | Passes |
|---|---:|---:|---|
| 108 (9 partners, 840 lifetimes × 36) | +3.42 [3.08, 3.73] | +3.19 / +3.35 / +3.73 | yes |
| 110 (10 partners, 1,200 × 37) | +4.69 [4.36, 4.99] | +4.68 / +4.72 / +4.66 | yes |
| 113 (10 partners, 1,200 × 37) | +3.70 [3.43, 3.93] | +3.69 / +3.85 / +3.57 | yes |

| Cast | Always R | Always M | Trust rule | Matched random | Restricted teacher | Teacher over all ten | Better of R and M in hindsight |
|---|---:|---:|---:|---:|---:|---:|---:|
| 108 | 43.17 | 49.22 | 49.82 | 46.40 | 51.67 | 51.98 | 69.07 |
| 110 | 57.86 | 66.58 | 66.99 | 62.30 | 68.81 | 70.02 | 88.69 |
| 113 | 48.26 | 48.71 | 53.37 | 49.67 | 53.13 | 54.62 | 70.33 |
| 119, no vote | 21.21 | 44.52 | 34.08 | 28.62 | 41.61 | 43.92 | 59.01 |

| Cast | Rule minus restricted teacher, late returns | Rule minus restricted teacher, newcomers | Rule minus always M, late returns | Rule minus always M, newcomers |
|---|---:|---:|---:|---:|
| 108 | −5.76 [−6.74, −4.85] | +9.43 [8.01, 10.89] | −4.64 [−5.81, −3.53] | +14.92 [13.03, 16.84] |
| 110 | −5.59 [−6.35, −4.89] | +8.45 [7.22, 9.71] | −6.08 [−6.97, −5.17] | +15.59 [14.09, 17.12] |
| 113 | −4.95 [−5.64, −4.25] | +11.78 [10.73, 12.83] | −3.48 [−4.36, −2.60] | +20.63 [19.34, 21.97] |

</details>

## Machine-readable results

- [Every target in both directions of the menu coverage test](/assets/returning-partners/tables/menu-coverage-102.csv)
- [All three openings, ten targets and retrieval controls in the scheduled-visit pilot](/assets/returning-partners/tables/scheduled-retrieval-103.csv)
- [One ordinary meeting, every target on returns and with newcomers](/assets/returning-partners/tables/ordinary-visit-104.csv)
- [Anonymous reunions across three casts, by number of earlier visits and by target](/assets/returning-partners/tables/anonymous-return-curves.csv)
- [First-action replacement in all six frozen imitation students](/assets/returning-partners/tables/first-action-117.csv)
- [Timing comparisons on all three main casts and the separate weak-reader cast](/assets/returning-partners/tables/timing-120.csv)
- Study 109, every controller and learner seed, carried, wiped and shuffled rows, each visit count and scoring window · [Download the CSV](/assets/returning-partners/tables/selectors-109.csv)
- Study 110, every controller and learner seed, carried, wiped and shuffled rows, each visit count and scoring window · [Download the CSV](/assets/returning-partners/tables/selectors-110.csv)
- Trained selectors, including the exploration candidates · [Download the CSV](/assets/returning-partners/tables/selector-training.csv)
- Study 116, every student, recorded stage, comparison and scoring window · [Download the CSV](/assets/returning-partners/tables/imitation-116.csv)
- Study 118, every student, recorded stage, comparison and scoring window · [Download the CSV](/assets/returning-partners/tables/imitation-118.csv)
- Study 119, every student, recorded stage, comparison and scoring window · [Download the CSV](/assets/returning-partners/tables/imitation-119.csv)
- Matched-decision replay for every included checkpoint · [48 rows, CSV](/assets/returning-partners/tables/same-decision-114.csv)
- The same replay by target partner · [480 rows, CSV](/assets/returning-partners/tables/same-decision-partners-114.csv)
- Exchanged records by reader and collector · [92 rows, CSV](/assets/returning-partners/tables/history-exchange-115.csv)
- Reunion curves for every recorded horizon, visit and controller · [Download the CSV](/assets/returning-partners/tables/all-reunion-curves.csv)
- Donor substitutions for each individual target on all three panels · [Download the CSV](/assets/returning-partners/tables/lookalike-by-partner.csv)

The CSVs use the saved readers’ measure names. “after” is a late return after another teammate, “late” includes immediate repeats, “first” is the first visit to a partner and “first_ever” is the first visit of the lifetime. Intervals, where recorded, are conditional on the cast. A zero in the score column is a measured result. An empty interval cell means that row reports a point estimate.

### Sources and further reading

These are the reported comparisons and saved panel evaluations for studies 73 and 91–120 as identified above. For the rationale for collecting histories under a student’s own actions, see [Ross, Gordon & Bagnell, dataset aggregation in imitation learning](https://proceedings.mlr.press/v15/ross11a.html).{% comment %} [The same-decision experiment](/blog/returning-partners/single-decision-test/).{% endcomment %}
