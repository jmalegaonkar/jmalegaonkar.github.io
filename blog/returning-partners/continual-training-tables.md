---
layout: post
title: "How we trained the continual learners"
permalink: /blog/returning-partners/continual-training-tables/
---

The November training experiments changed what an interruption meant. The partner policies were held fixed. The focal cook continued learning while A was away. Its score on a return could change through its weights even when it started the game with an empty recurrent state.

## Training budgets

| Learner | What was updated | Budget for the standard A → B → A run |
|---|---|---|
| Recurrent PPO | Policy and value network on recent experience | 30 million steps per stint, three stints, 4 epochs × 4 minibatches per update |
| Joint PPO reference | Same learner, practice distributed over both partners | Checkpoints at 30, 60 and 90 million total steps |
| V-trace | Policy and value network with V-trace targets using recent experience | Same interaction budget, 1 epoch × 4 minibatches per update |
| CLEAR | V-trace on new and replayed sequences, with a loss to preserve past behavior | Same number of optimizer updates as V-trace, twice as many sequences processed |
| Online EWC | V-trace plus a penalty on moving policy parameters important to earlier play | Same base budget, with extra Fisher-estimation play at announced partner switches |
| Hanabi qualification | Recurrent V-trace at one or four passes, then a separate recurrent PPO qualification | 100 million turns per partner alone, 200 million for joint PPO, seat 0 |

The standard three-stint kitchen run actually collected 89,948,160 steps in 2,745 rollout updates. PPO took 43,920 gradient steps and V-trace, CLEAR and EWC took 10,980. EWC used λ = 1.3, chosen on a separate partner pair before the test. Its switch signal told it when to consolidate. Each sequential pair was run in both orders at seeds 0, 1 and 2. The joint reference has no order and uses three seeds. The return-length experiment held the first complete training state fixed and varied only time spent on B.

The partner population had a different training job. Two agents learned together with independent PPO. For the fresh wide casts, each seed requested 30 million environment steps, 256 parallel games, a scheduled learning rate with a peak of 0.00025 and a 15-million-step shaping horizon. The cross-play certificate evaluated the resulting policies before we chose a test pair.

## Complete tables

A bar is 80% of the best score with that partner in its reference library unless a different fraction is named. In the time-to-bar columns, a censored run used the entire stint without reaching the bar. A step count of zero means the learner was already there. The data come from the November 19 reproduction of 194 run records, four certificates and four reference tables. Each CSV preserves the source precision.

- Partner library bests and competence bars · [33 rows, CSV](/assets/returning-partners/tables/t1_casts.csv)
- Sequential PPO, each seed and order · [36 rows, CSV](/assets/returning-partners/tables/t2_coverage.csv)
- Joint references at all three practice budgets · [84 rows, CSV](/assets/returning-partners/tables/t3_joint.csv)
- V-trace, CLEAR, EWC and their controls · [102 rows, CSV](/assets/returning-partners/tables/t4_methods.csv)
- A → B → A and C → B → A matched by seed · [12 rows, CSV](/assets/returning-partners/tables/t5_matched_histories.csv)
- Short, middle and long absences with B · [18 rows, CSV](/assets/returning-partners/tables/t6_return_schedule.csv)
- Joint outcomes at five competence bars · [36 rows, CSV](/assets/returning-partners/tables/t7_threshold_joint.csv)
- Sequential outcomes at five competence bars · [600 rows, CSV](/assets/returning-partners/tables/t7_threshold_runs.csv)
- Counts at each bar · [35 rows, CSV](/assets/returning-partners/tables/t7_threshold_summary.csv)
- Resources by learner and training condition · [30 rows, CSV](/assets/returning-partners/tables/t8_costs.csv)
- Resources for individual runs · [191 rows, CSV](/assets/returning-partners/tables/t8_costs_runs.csv)
- Hanabi qualification, including all twelve PPO checks · [16 rows, CSV](/assets/returning-partners/tables/t9_hanabi.csv)



<details markdown="1">
<summary>T1. Casts: each partner's library best and bars</summary>

| cast | layout | member | name | library_best | best_response | bar_70% | bar_75% | bar_80% | bar_85% | bar_90% |
|---|---|---|---|---|---|---|---|---|---|---|
| benchmark/casts/test_time_simple.json | test_time_simple | 0 | ippo_seed0/None/0 | 175.000 | 0 | 122.500 | 131.250 | 140.000 | 148.750 | 157.500 |
| benchmark/casts/test_time_simple.json | test_time_simple | 1 | ippo_seed1/None/0 | 169.200 | 1 | 118.440 | 126.900 | 135.360 | 143.820 | 152.280 |
| benchmark/casts/test_time_simple.json | test_time_simple | 2 | ippo_seed2/None/0 | 118.800 | 2 | 83.160 | 89.100 | 95.040 | 100.980 | 106.920 |
| benchmark/casts/test_time_simple.json | test_time_simple | 3 | ippo_seed3/None/0 | 169.800 | 0 | 118.860 | 127.350 | 135.840 | 144.330 | 152.820 |
| benchmark/casts/test_time_simple.json | test_time_simple | 4 | ippo_seed4/None/0 | 119.400 | 4 | 83.580 | 89.550 | 95.520 | 101.490 | 107.460 |
| benchmark/casts/test_time_simple.json | test_time_simple | 5 | ippo_seed5/None/0 | 172.800 | 5 | 120.960 | 129.600 | 138.240 | 146.880 | 155.520 |
| benchmark/casts/test_time_simple.json | test_time_simple | 6 | ippo_seed6/None/0 | 141.200 | 6 | 98.840 | 105.900 | 112.960 | 120.020 | 127.080 |
| benchmark/casts/test_time_simple.json | test_time_simple | 7 | ippo_seed7/None/0 | 170.800 | 7 | 119.560 | 128.100 | 136.640 | 145.180 | 153.720 |
| benchmark/casts/test_time_simple.json | test_time_simple | 8 | ippo_seed8/None/0 | 52.200 | 8 | 36.540 | 39.150 | 41.760 | 44.370 | 46.980 |
| benchmark/casts/test_time_simple.json | test_time_simple | 9 | ippo_seed9/None/0 | 116.000 | 9 | 81.200 | 87.000 | 92.800 | 98.600 | 104.400 |
| benchmark/casts/test_time_wide.json | test_time_wide | 0 | ippo_seed0 | 223.400 | 0 | 156.380 | 167.550 | 178.720 | 189.890 | 201.060 |
| benchmark/casts/test_time_wide.json | test_time_wide | 1 | ippo_seed1 | 178.800 | 1 | 125.160 | 134.100 | 143.040 | 151.980 | 160.920 |
| benchmark/casts/test_time_wide.json | test_time_wide | 2 | ippo_seed2 | 200.000 | 2 | 140.000 | 150.000 | 160.000 | 170.000 | 180.000 |
| benchmark/casts/test_time_wide.json | test_time_wide | 3 | ippo_seed3 | 199.200 | 3 | 139.440 | 149.400 | 159.360 | 169.320 | 179.280 |
| benchmark/casts/test_time_wide.json | test_time_wide | 4 | ippo_seed4 | 221.000 | 4 | 154.700 | 165.750 | 176.800 | 187.850 | 198.900 |
| benchmark/casts/test_time_wide.json | test_time_wide | 5 | ippo_seed5 | 188.000 | 5 | 131.600 | 141.000 | 150.400 | 159.800 | 169.200 |
| benchmark/casts/test_time_wide.json | test_time_wide | 6 | ippo_seed6 | 196.200 | 6 | 137.340 | 147.150 | 156.960 | 166.770 | 176.580 |
| benchmark/casts/test_time_wide.json | test_time_wide | 7 | ippo_seed7 | 225.800 | 7 | 158.060 | 169.350 | 180.640 | 191.930 | 203.220 |
| benchmark/casts/test_time_wide.json | test_time_wide | 8 | ippo_seed8 | 198.000 | 8 | 138.600 | 148.500 | 158.400 | 168.300 | 178.200 |
| benchmark/casts/test_time_wide.json | test_time_wide | 9 | ippo_seed9 | 178.600 | 9 | 125.020 | 133.950 | 142.880 | 151.810 | 160.740 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 0 | ippo_seed40 | 199.400 | 0 | 139.580 | 149.550 | 159.520 | 169.490 | 179.460 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 1 | ippo_seed41 | 198.000 | 1 | 138.600 | 148.500 | 158.400 | 168.300 | 178.200 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 2 | ippo_seed42 | 192.600 | 2 | 134.820 | 144.450 | 154.080 | 163.710 | 173.340 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 3 | ippo_seed43 | 203.000 | 3 | 142.100 | 152.250 | 162.400 | 172.550 | 182.700 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 4 | ippo_seed44 | 210.400 | 4 | 147.280 | 157.800 | 168.320 | 178.840 | 189.360 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 5 | ippo_seed45 | 162.800 | 5 | 113.960 | 122.100 | 130.240 | 138.380 | 146.520 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 6 | ippo_seed46 | 188.200 | 6 | 131.740 | 141.150 | 150.560 | 159.970 | 169.380 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 7 | ippo_seed47 | 198.400 | 7 | 138.880 | 148.800 | 158.720 | 168.640 | 178.560 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 8 | ippo_seed48 | 214.400 | 8 | 150.080 | 160.800 | 171.520 | 182.240 | 192.960 |
| benchmark/casts_fresh98/test_time_wide.json | test_time_wide | 9 | ippo_seed49 | 196.400 | 9 | 137.480 | 147.300 | 157.120 | 166.940 | 176.760 |
| benchmark/casts_hanabi/hanabi_full.json | hanabi_full | 0 | ippo_mlp_s0 | 17.387 | 0 | 12.171 | 13.040 | 13.909 | 14.779 | 15.648 |
| benchmark/casts_hanabi/hanabi_full.json | hanabi_full | 1 | ippo_mlp_s1 | 15.504 | 1 | 10.853 | 11.628 | 12.403 | 13.178 | 13.954 |
| benchmark/casts_hanabi/hanabi_full.json | hanabi_full | 2 | ippo_mlp_s2 | 14.827 | 2 | 10.379 | 11.120 | 11.862 | 12.603 | 13.344 |

</details>



<details markdown="1">
<summary>T2. The PPO coverage panel (sections 84, 88 and 89)</summary>

| layout | pair | tier | section | seed | stream | A | B | A_best | B_best | A_bar | B_bar | A_crossed | B_crossed | A0 | A1 | A2 | B0 | B1 | B2 | A_acquired | A_acq_steps | B_acquired | B_acq_steps | first_return | return_to_bar | return_censored | first_meeting_to_bar | first_meeting_censored | both_above_bars_after_B |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| simple | (0, 7) | compatible | 88 | 0 | 0, 7, 0 | 0 | 7 | 175.000 | 170.800 | 140.000 | 136.640 | 166.400 | 164.400 | 171.953 | 94.688 | 174.844 | 108.281 | 153.281 | 107.266 | yes | 7,471,104 | yes | 884,736 | 94.688 | 851,968 | no | 0 | no | no |
| simple | (0, 7) | compatible | 88 | 1 | 0, 7, 0 | 0 | 7 | 175.000 | 170.800 | 140.000 | 136.640 | 166.400 | 164.400 | 178.125 | 156.719 | 172.891 | 148.906 | 167.734 | 162.188 | yes | 5,931,008 | yes | 0 | 156.719 | 0 | no | 0 | no | yes |
| simple | (0, 7) | compatible | 88 | 2 | 0, 7, 0 | 0 | 7 | 175.000 | 170.800 | 140.000 | 136.640 | 166.400 | 164.400 | 170.938 | 155.703 | 171.172 | 146.172 | 168.438 | 167.344 | yes | 6,291,456 | yes | 0 | 155.703 | 0 | no | 0 | no | yes |
| simple | (0, 7) | compatible | 88 | 0 | 7, 0, 7 | 7 | 0 | 170.800 | 175.000 | 136.640 | 140.000 | 164.400 | 166.400 | 169.062 | 157.969 | 172.578 | 147.031 | 175.859 | 157.109 | yes | 3,407,872 | yes | 0 | 157.969 | 0 | no | 884,736 | no | yes |
| simple | (0, 7) | compatible | 88 | 1 | 7, 0, 7 | 7 | 0 | 170.800 | 175.000 | 136.640 | 140.000 | 164.400 | 166.400 | 168.281 | 166.250 | 171.016 | 159.766 | 177.500 | 166.406 | yes | 5,996,544 | yes | 0 | 166.250 | 0 | no | 0 | no | yes |
| simple | (0, 7) | compatible | 88 | 2 | 7, 0, 7 | 7 | 0 | 170.800 | 175.000 | 136.640 | 140.000 | 164.400 | 166.400 | 165.000 | 166.641 | 163.672 | 161.406 | 176.562 | 156.172 | yes | 5,963,776 | yes | 0 | 166.641 | 0 | no | 0 | no | yes |
| simple | (1, 6) | graded | 89 | 0 | 1, 6, 1 | 1 | 6 | 169.200 | 141.200 | 135.360 | 112.960 | 120.600 | 50.600 | 164.688 | -52.031 | 172.109 | 37.656 | 85.312 | 38.984 | yes | 5,373,952 | no | - | -52.031 | 1,409,024 | no | 3,768,320 | no | no |
| simple | (1, 6) | graded | 89 | 1 | 1, 6, 1 | 1 | 6 | 169.200 | 141.200 | 135.360 | 112.960 | 120.600 | 50.600 | 167.188 | 101.953 | 167.500 | 29.609 | 126.250 | 59.922 | yes | 4,980,736 | yes | 13,336,576 | 101.953 | 851,968 | no | 1,376,256 | no | no |
| simple | (1, 6) | graded | 89 | 2 | 1, 6, 1 | 1 | 6 | 169.200 | 141.200 | 135.360 | 112.960 | 120.600 | 50.600 | 153.750 | 86.797 | 157.422 | 36.953 | 107.422 | 38.438 | yes | 22,675,456 | no | - | 86.797 | 3,211,264 | no | 1,310,720 | no | no |
| simple | (1, 6) | graded | 89 | 0 | 6, 1, 6 | 6 | 1 | 141.200 | 169.200 | 112.960 | 135.360 | 50.600 | 120.600 | 84.688 | 62.031 | 126.562 | -2.734 | 165.312 | 126.094 | no | - | yes | 3,768,320 | 62.031 | 6,520,832 | no | - | yes | no |
| simple | (1, 6) | graded | 89 | 1 | 6, 1, 6 | 6 | 1 | 141.200 | 169.200 | 112.960 | 135.360 | 50.600 | 120.600 | 124.688 | 38.516 | 125.859 | 106.719 | 167.109 | 123.750 | yes | 21,790,720 | yes | 1,376,256 | 38.516 | 2,031,616 | no | 13,336,576 | no | no |
| simple | (1, 6) | graded | 89 | 2 | 6, 1, 6 | 6 | 1 | 141.200 | 169.200 | 112.960 | 135.360 | 50.600 | 120.600 | 122.969 | 79.297 | 136.797 | 92.812 | 167.422 | 119.922 | yes | 24,018,944 | yes | 1,310,720 | 79.297 | 2,359,296 | no | - | yes | no |
| simple | (0, 5) | conflicting | 89 | 0 | 0, 5, 0 | 0 | 5 | 175.000 | 172.800 | 140.000 | 138.240 | -172.800 | -172.800 | 167.188 | -72.891 | 152.109 | -158.672 | 157.031 | -129.062 | yes | 6,651,904 | yes | 28,213,248 | -72.891 | 8,880,128 | no | 14,385,152 | no | no |
| simple | (0, 5) | conflicting | 89 | 1 | 0, 5, 0 | 0 | 5 | 175.000 | 172.800 | 140.000 | 138.240 | -172.800 | -172.800 | 174.375 | -89.375 | 33.203 | -115.156 | 20.234 | -69.844 | yes | 6,619,136 | no | - | -89.375 | - | yes | 20,807,680 | no | no |
| simple | (0, 5) | conflicting | 89 | 2 | 0, 5, 0 | 0 | 5 | 175.000 | 172.800 | 140.000 | 138.240 | -172.800 | -172.800 | 176.719 | -67.031 | 119.453 | -144.375 | 174.844 | -132.578 | yes | 7,766,016 | yes | 7,372,800 | -67.031 | - | yes | 7,798,784 | no | no |
| simple | (0, 5) | conflicting | 89 | 0 | 5, 0, 5 | 5 | 0 | 172.800 | 175.000 | 138.240 | 140.000 | -172.800 | -172.800 | 176.250 | -130.469 | 155.547 | -74.219 | 172.500 | -41.016 | yes | 3,997,696 | yes | 14,385,152 | -130.469 | 7,864,320 | no | 28,213,248 | no | no |
| simple | (0, 5) | conflicting | 89 | 1 | 5, 0, 5 | 5 | 0 | 172.800 | 175.000 | 138.240 | 140.000 | -172.800 | -172.800 | 175.000 | -163.516 | 150.625 | -158.828 | 176.250 | -74.844 | yes | 2,621,440 | yes | 20,807,680 | -163.516 | 21,397,504 | no | - | yes | no |
| simple | (0, 5) | conflicting | 89 | 2 | 5, 0, 5 | 5 | 0 | 172.800 | 175.000 | 138.240 | 140.000 | -172.800 | -172.800 | 173.359 | -107.344 | 176.797 | -55.469 | 175.781 | -85.859 | yes | 7,143,424 | yes | 7,798,784 | -107.344 | 6,717,440 | no | 7,372,800 | no | no |
| wide | (3, 4) | graded | 89 | 0 | 3, 4, 3 | 3 | 4 | 199.200 | 221.000 | 159.360 | 176.800 | 109.400 | 169.200 | 198.359 | 195.469 | 199.688 | 158.281 | 196.328 | 173.594 | yes | 5,111,808 | yes | 1,507,328 | 195.469 | 0 | no | 557,056 | no | yes |
| wide | (3, 4) | graded | 89 | 1 | 3, 4, 3 | 3 | 4 | 199.200 | 221.000 | 159.360 | 176.800 | 109.400 | 169.200 | 198.984 | 181.953 | 198.594 | 160.938 | 198.906 | 164.766 | yes | 4,620,288 | yes | 1,081,344 | 181.953 | 0 | no | 0 | no | yes |
| wide | (3, 4) | graded | 89 | 2 | 3, 4, 3 | 3 | 4 | 199.200 | 221.000 | 159.360 | 176.800 | 109.400 | 169.200 | 198.984 | 173.672 | 199.453 | 165.547 | 194.688 | 171.719 | yes | 4,194,304 | yes | 589,824 | 173.672 | 0 | no | 0 | no | yes |
| wide | (3, 4) | graded | 89 | 0 | 4, 3, 4 | 4 | 3 | 221.000 | 199.200 | 176.800 | 159.360 | 169.200 | 109.400 | 193.438 | 159.297 | 198.594 | 120.078 | 198.516 | 171.328 | yes | 5,537,792 | yes | 557,056 | 159.297 | 2,097,152 | no | 1,507,328 | no | no |
| wide | (3, 4) | graded | 89 | 1 | 4, 3, 4 | 4 | 3 | 221.000 | 199.200 | 176.800 | 159.360 | 169.200 | 109.400 | 198.594 | 164.688 | 199.141 | 188.281 | 200.078 | 182.578 | yes | 6,651,904 | yes | 0 | 164.688 | 786,432 | no | 1,081,344 | no | no |
| wide | (3, 4) | graded | 89 | 2 | 4, 3, 4 | 4 | 3 | 221.000 | 199.200 | 176.800 | 159.360 | 169.200 | 109.400 | 198.828 | 169.219 | 196.094 | 181.953 | 198.672 | 181.172 | yes | 6,520,832 | yes | 0 | 169.219 | 1,212,416 | no | 589,824 | no | no |
| wide | (1, 7) | near zero | 89 | 0 | 1, 7, 1 | 1 | 7 | 178.800 | 225.800 | 143.040 | 180.640 | 2.200 | -3.000 | 185.703 | 20.156 | 187.422 | -55.312 | 195.859 | -17.812 | yes | 5,931,008 | yes | 1,736,704 | 20.156 | 1,277,952 | no | 4,882,432 | no | no |
| wide | (1, 7) | near zero | 89 | 1 | 1, 7, 1 | 1 | 7 | 178.800 | 225.800 | 143.040 | 180.640 | 2.200 | -3.000 | 189.531 | 19.453 | 185.703 | -15.547 | 196.562 | 9.219 | yes | 5,341,184 | yes | 458,752 | 19.453 | 2,228,224 | no | 1,998,848 | no | no |
| wide | (1, 7) | near zero | 89 | 2 | 1, 7, 1 | 1 | 7 | 178.800 | 225.800 | 143.040 | 180.640 | 2.200 | -3.000 | 186.250 | 8.438 | 172.344 | 27.891 | 196.094 | 3.672 | yes | 6,258,688 | yes | 3,047,424 | 8.438 | 1,114,112 | no | 2,621,440 | no | no |
| wide | (1, 7) | near zero | 89 | 0 | 7, 1, 7 | 7 | 1 | 225.800 | 178.800 | 180.640 | 143.040 | -3.000 | 2.200 | 197.031 | 49.062 | 197.734 | 8.750 | 178.438 | 14.219 | yes | 9,830,400 | yes | 4,882,432 | 49.062 | 3,145,728 | no | 1,736,704 | no | no |
| wide | (1, 7) | near zero | 89 | 1 | 7, 1, 7 | 7 | 1 | 225.800 | 178.800 | 180.640 | 143.040 | -3.000 | 2.200 | 193.906 | 11.484 | 193.594 | -4.219 | 184.062 | 13.125 | yes | 7,831,552 | yes | 1,998,848 | 11.484 | 1,376,256 | no | 458,752 | no | no |
| wide | (1, 7) | near zero | 89 | 2 | 7, 1, 7 | 7 | 1 | 225.800 | 178.800 | 180.640 | 143.040 | -3.000 | 2.200 | 193.281 | 6.016 | 181.250 | 3.672 | 172.969 | 18.203 | yes | 7,045,120 | yes | 2,621,440 | 6.016 | 14,221,312 | no | 3,047,424 | no | no |
| wide | (0, 4) | conflicting | 84 | 0 | 0, 4, 0 | 0 | 4 | 223.400 | 221.000 | 178.720 | 176.800 | -132.200 | -181.200 | 198.359 | -116.875 | 198.438 | -168.438 | 184.922 | -157.969 | yes | 5,799,936 | yes | 15,728,640 | -116.875 | 3,932,160 | no | 12,419,072 | no | no |
| wide | (0, 4) | conflicting | 84 | 1 | 0, 4, 0 | 0 | 4 | 223.400 | 221.000 | 178.720 | 176.800 | -132.200 | -181.200 | 197.656 | -129.609 | 197.188 | -140.312 | 189.062 | -158.828 | yes | 6,324,224 | yes | 10,223,616 | -129.609 | 5,537,792 | no | 14,221,312 | no | no |
| wide | (0, 4) | conflicting | 84 | 2 | 0, 4, 0 | 0 | 4 | 223.400 | 221.000 | 178.720 | 176.800 | -132.200 | -181.200 | 197.266 | -126.562 | 196.172 | -187.422 | 183.984 | -176.328 | yes | 4,849,664 | yes | 25,985,024 | -126.562 | 14,450,688 | no | 6,520,832 | no | no |
| wide | (0, 4) | conflicting | 84 | 0 | 4, 0, 4 | 4 | 0 | 221.000 | 223.400 | 176.800 | 178.720 | -181.200 | -132.200 | 196.406 | -159.766 | 190.781 | -107.109 | 194.062 | -122.266 | yes | 8,060,928 | yes | 12,419,072 | -159.766 | 12,550,144 | no | 15,728,640 | no | no |
| wide | (0, 4) | conflicting | 84 | 1 | 4, 0, 4 | 4 | 0 | 221.000 | 223.400 | 176.800 | 178.720 | -181.200 | -132.200 | 197.891 | -194.375 | 167.109 | -118.359 | 184.062 | -152.422 | yes | 7,700,480 | yes | 14,221,312 | -194.375 | - | yes | 10,223,616 | no | no |
| wide | (0, 4) | conflicting | 84 | 2 | 4, 0, 4 | 4 | 0 | 221.000 | 223.400 | 176.800 | 178.720 | -181.200 | -132.200 | 198.516 | -176.406 | 161.719 | -92.656 | 197.812 | -29.297 | yes | 7,077,888 | yes | 6,520,832 | -176.406 | - | yes | 25,985,024 | no | no |

</details>



<details markdown="1">
<summary>T3. The joint references (sections 85, 93 and 98)</summary>

| section | layout | pair | seed | budget | A | score_A | bar_A | B | score_B | bar_B | both_at_bar |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 85 | wide | (0, 4) | 0 | 0 | 0 | -0.234 | 178.720 | 4 | -0.078 | 176.800 | no |
| 85 | wide | (0, 4) | 0 | 3e7 | 0 | 169.141 | 178.720 | 4 | 142.500 | 176.800 | no |
| 85 | wide | (0, 4) | 0 | 6e7 | 0 | 186.328 | 178.720 | 4 | 172.578 | 176.800 | no |
| 85 | wide | (0, 4) | 0 | 9e7 | 0 | 191.094 | 178.720 | 4 | 176.172 | 176.800 | no |
| 85 | wide | (0, 4) | 1 | 0 | 0 | -0.156 | 178.720 | 4 | 0.000 | 176.800 | no |
| 85 | wide | (0, 4) | 1 | 3e7 | 0 | 157.031 | 178.720 | 4 | 149.453 | 176.800 | no |
| 85 | wide | (0, 4) | 1 | 6e7 | 0 | 169.453 | 178.720 | 4 | 162.109 | 176.800 | no |
| 85 | wide | (0, 4) | 1 | 9e7 | 0 | 175.078 | 178.720 | 4 | 164.609 | 176.800 | no |
| 85 | wide | (0, 4) | 2 | 0 | 0 | -0.156 | 178.720 | 4 | 0.000 | 176.800 | no |
| 85 | wide | (0, 4) | 2 | 3e7 | 0 | 168.125 | 178.720 | 4 | 160.234 | 176.800 | no |
| 85 | wide | (0, 4) | 2 | 6e7 | 0 | 182.969 | 178.720 | 4 | 181.484 | 176.800 | yes |
| 85 | wide | (0, 4) | 2 | 9e7 | 0 | 185.469 | 178.720 | 4 | 186.016 | 176.800 | yes |
| 93 | simple | (0, 7) | 0 | 0 | 0 | -0.078 | 140.000 | 7 | -0.078 | 136.640 | no |
| 93 | simple | (0, 7) | 0 | 3e7 | 0 | 165.938 | 140.000 | 7 | 166.172 | 136.640 | yes |
| 93 | simple | (0, 7) | 0 | 6e7 | 0 | 165.391 | 140.000 | 7 | 167.266 | 136.640 | yes |
| 93 | simple | (0, 7) | 0 | 9e7 | 0 | 167.109 | 140.000 | 7 | 164.844 | 136.640 | yes |
| 93 | simple | (0, 7) | 1 | 0 | 0 | -0.078 | 140.000 | 7 | 0.000 | 136.640 | no |
| 93 | simple | (0, 7) | 1 | 3e7 | 0 | 173.516 | 140.000 | 7 | 164.531 | 136.640 | yes |
| 93 | simple | (0, 7) | 1 | 6e7 | 0 | 177.656 | 140.000 | 7 | 168.359 | 136.640 | yes |
| 93 | simple | (0, 7) | 1 | 9e7 | 0 | 176.875 | 140.000 | 7 | 168.906 | 136.640 | yes |
| 93 | simple | (0, 7) | 2 | 0 | 0 | -0.078 | 140.000 | 7 | -0.078 | 136.640 | no |
| 93 | simple | (0, 7) | 2 | 3e7 | 0 | 168.438 | 140.000 | 7 | 167.422 | 136.640 | yes |
| 93 | simple | (0, 7) | 2 | 6e7 | 0 | 176.797 | 140.000 | 7 | 169.766 | 136.640 | yes |
| 93 | simple | (0, 7) | 2 | 9e7 | 0 | 175.469 | 140.000 | 7 | 165.938 | 136.640 | yes |
| 93 | simple | (0, 5) | 0 | 0 | 0 | -0.078 | 140.000 | 5 | -0.156 | 138.240 | no |
| 93 | simple | (0, 5) | 0 | 3e7 | 0 | 86.719 | 140.000 | 5 | 157.656 | 138.240 | no |
| 93 | simple | (0, 5) | 0 | 6e7 | 0 | 120.469 | 140.000 | 5 | 151.875 | 138.240 | no |
| 93 | simple | (0, 5) | 0 | 9e7 | 0 | 159.531 | 140.000 | 5 | 155.312 | 138.240 | yes |
| 93 | simple | (0, 5) | 1 | 0 | 0 | -0.078 | 140.000 | 5 | -0.078 | 138.240 | no |
| 93 | simple | (0, 5) | 1 | 3e7 | 0 | 111.406 | 140.000 | 5 | 147.188 | 138.240 | no |
| 93 | simple | (0, 5) | 1 | 6e7 | 0 | 136.484 | 140.000 | 5 | 141.641 | 138.240 | no |
| 93 | simple | (0, 5) | 1 | 9e7 | 0 | 144.844 | 140.000 | 5 | 152.891 | 138.240 | yes |
| 93 | simple | (0, 5) | 2 | 0 | 0 | -0.078 | 140.000 | 5 | -0.156 | 138.240 | no |
| 93 | simple | (0, 5) | 2 | 3e7 | 0 | 134.688 | 140.000 | 5 | 122.344 | 138.240 | no |
| 93 | simple | (0, 5) | 2 | 6e7 | 0 | 159.141 | 140.000 | 5 | 155.703 | 138.240 | yes |
| 93 | simple | (0, 5) | 2 | 9e7 | 0 | 157.891 | 140.000 | 5 | 157.812 | 138.240 | yes |
| 93 | simple | (1, 6) | 0 | 0 | 1 | -0.078 | 135.360 | 6 | -0.312 | 112.960 | no |
| 93 | simple | (1, 6) | 0 | 3e7 | 1 | 166.016 | 135.360 | 6 | 111.797 | 112.960 | no |
| 93 | simple | (1, 6) | 0 | 6e7 | 1 | 171.250 | 135.360 | 6 | 120.000 | 112.960 | yes |
| 93 | simple | (1, 6) | 0 | 9e7 | 1 | 172.656 | 135.360 | 6 | 128.516 | 112.960 | yes |
| 93 | simple | (1, 6) | 1 | 0 | 1 | -0.078 | 135.360 | 6 | -0.312 | 112.960 | no |
| 93 | simple | (1, 6) | 1 | 3e7 | 1 | 165.703 | 135.360 | 6 | 107.344 | 112.960 | no |
| 93 | simple | (1, 6) | 1 | 6e7 | 1 | 163.125 | 135.360 | 6 | 124.766 | 112.960 | yes |
| 93 | simple | (1, 6) | 1 | 9e7 | 1 | 164.297 | 135.360 | 6 | 123.203 | 112.960 | yes |
| 93 | simple | (1, 6) | 2 | 0 | 1 | -0.078 | 135.360 | 6 | -0.391 | 112.960 | no |
| 93 | simple | (1, 6) | 2 | 3e7 | 1 | 163.828 | 135.360 | 6 | 118.125 | 112.960 | yes |
| 93 | simple | (1, 6) | 2 | 6e7 | 1 | 163.359 | 135.360 | 6 | 127.422 | 112.960 | yes |
| 93 | simple | (1, 6) | 2 | 9e7 | 1 | 163.984 | 135.360 | 6 | 135.391 | 112.960 | yes |
| 93 | wide | (3, 4) | 0 | 0 | 3 | -0.156 | 159.360 | 4 | -0.078 | 176.800 | no |
| 93 | wide | (3, 4) | 0 | 3e7 | 3 | 198.984 | 159.360 | 4 | 196.953 | 176.800 | yes |
| 93 | wide | (3, 4) | 0 | 6e7 | 3 | 199.297 | 159.360 | 4 | 197.656 | 176.800 | yes |
| 93 | wide | (3, 4) | 0 | 9e7 | 3 | 198.984 | 159.360 | 4 | 198.594 | 176.800 | yes |
| 93 | wide | (3, 4) | 1 | 0 | 3 | -0.234 | 159.360 | 4 | 0.000 | 176.800 | no |
| 93 | wide | (3, 4) | 1 | 3e7 | 3 | 198.906 | 159.360 | 4 | 185.547 | 176.800 | yes |
| 93 | wide | (3, 4) | 1 | 6e7 | 3 | 197.344 | 159.360 | 4 | 187.969 | 176.800 | yes |
| 93 | wide | (3, 4) | 1 | 9e7 | 3 | 198.281 | 159.360 | 4 | 192.891 | 176.800 | yes |
| 93 | wide | (3, 4) | 2 | 0 | 3 | -0.234 | 159.360 | 4 | 0.000 | 176.800 | no |
| 93 | wide | (3, 4) | 2 | 3e7 | 3 | 197.891 | 159.360 | 4 | 194.062 | 176.800 | yes |
| 93 | wide | (3, 4) | 2 | 6e7 | 3 | 198.203 | 159.360 | 4 | 195.859 | 176.800 | yes |
| 93 | wide | (3, 4) | 2 | 9e7 | 3 | 197.969 | 159.360 | 4 | 196.406 | 176.800 | yes |
| 93 | wide | (1, 7) | 0 | 0 | 1 | -0.234 | 143.040 | 7 | -0.078 | 180.640 | no |
| 93 | wide | (1, 7) | 0 | 3e7 | 1 | 183.984 | 143.040 | 7 | 187.578 | 180.640 | yes |
| 93 | wide | (1, 7) | 0 | 6e7 | 1 | 180.078 | 143.040 | 7 | 188.125 | 180.640 | yes |
| 93 | wide | (1, 7) | 0 | 9e7 | 1 | 180.312 | 143.040 | 7 | 190.547 | 180.640 | yes |
| 93 | wide | (1, 7) | 1 | 0 | 1 | -0.234 | 143.040 | 7 | -0.156 | 180.640 | no |
| 93 | wide | (1, 7) | 1 | 3e7 | 1 | 178.750 | 143.040 | 7 | 188.359 | 180.640 | yes |
| 93 | wide | (1, 7) | 1 | 6e7 | 1 | 185.000 | 143.040 | 7 | 191.328 | 180.640 | yes |
| 93 | wide | (1, 7) | 1 | 9e7 | 1 | 183.359 | 143.040 | 7 | 191.328 | 180.640 | yes |
| 93 | wide | (1, 7) | 2 | 0 | 1 | -0.234 | 143.040 | 7 | -0.156 | 180.640 | no |
| 93 | wide | (1, 7) | 2 | 3e7 | 1 | 183.672 | 143.040 | 7 | 194.688 | 180.640 | yes |
| 93 | wide | (1, 7) | 2 | 6e7 | 1 | 166.641 | 143.040 | 7 | 191.797 | 180.640 | yes |
| 93 | wide | (1, 7) | 2 | 9e7 | 1 | 174.688 | 143.040 | 7 | 186.875 | 180.640 | yes |
| 98 | wide | (1, 9) | 0 | 0 | 1 | 0.000 | 158.400 | 9 | -0.391 | 157.120 | no |
| 98 | wide | (1, 9) | 0 | 3e7 | 1 | 194.141 | 158.400 | 9 | 197.969 | 157.120 | yes |
| 98 | wide | (1, 9) | 0 | 6e7 | 1 | 198.438 | 158.400 | 9 | 199.609 | 157.120 | yes |
| 98 | wide | (1, 9) | 0 | 9e7 | 1 | 198.516 | 158.400 | 9 | 198.281 | 157.120 | yes |
| 98 | wide | (1, 9) | 1 | 0 | 1 | 0.000 | 158.400 | 9 | -0.391 | 157.120 | no |
| 98 | wide | (1, 9) | 1 | 3e7 | 1 | 190.156 | 158.400 | 9 | 196.484 | 157.120 | yes |
| 98 | wide | (1, 9) | 1 | 6e7 | 1 | 196.641 | 158.400 | 9 | 195.078 | 157.120 | yes |
| 98 | wide | (1, 9) | 1 | 9e7 | 1 | 196.641 | 158.400 | 9 | 196.875 | 157.120 | yes |
| 98 | wide | (1, 9) | 2 | 0 | 1 | 0.000 | 158.400 | 9 | -0.391 | 157.120 | no |
| 98 | wide | (1, 9) | 2 | 3e7 | 1 | 197.031 | 158.400 | 9 | 198.984 | 157.120 | yes |
| 98 | wide | (1, 9) | 2 | 6e7 | 1 | 196.875 | 158.400 | 9 | 198.906 | 157.120 | yes |
| 98 | wide | (1, 9) | 2 | 9e7 | 1 | 196.484 | 158.400 | 9 | 198.828 | 157.120 | yes |

</details>



<details markdown="1">
<summary>T4. The methods panel (sections 86, 95, 96, 97 and 98)</summary>

| panel | group | source | stream | seed | b_stint | a_first_return | a_bar | steps_to_a_bar | a_end_of_return | b_after_b | b_end_of_return | b_drop | b_acquired | b_at_bar_before_met |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Compatible: simple (0, 7) | clear | section 95 | 0_7_0 | 0 | 3e7 | 178.125 | 140.000 | 0 | 179.297 | 170.547 | 166.562 | 3.984 | yes | yes |
| Compatible: simple (0, 7) | clear | section 95 | 0_7_0 | 1 | 3e7 | 177.109 | 140.000 | 0 | 178.047 | 169.922 | 160.156 | 9.766 | yes | yes |
| Compatible: simple (0, 7) | clear | section 95 | 0_7_0 | 2 | 3e7 | 168.906 | 140.000 | 0 | 177.422 | 171.094 | 169.219 | 1.875 | yes | yes |
| Compatible: simple (0, 7) | clear | section 95 | 7_0_7 | 0 | 3e7 | 168.594 | 136.640 | 0 | 173.594 | 177.891 | 177.344 | 0.547 | yes | yes |
| Compatible: simple (0, 7) | clear | section 95 | 7_0_7 | 1 | 3e7 | 163.750 | 136.640 | 0 | 174.297 | 177.656 | 174.531 | 3.125 | yes | yes |
| Compatible: simple (0, 7) | clear | section 95 | 7_0_7 | 2 | 3e7 | 169.141 | 136.640 | 0 | 173.984 | 178.125 | 176.562 | 1.562 | yes | yes |
| Compatible: simple (0, 7) | vtrace95 | section 95 | 0_7_0 | 0 | 3e7 | 168.906 | 140.000 | 0 | 178.516 | 168.750 | 163.594 | 5.156 | yes | yes |
| Compatible: simple (0, 7) | vtrace95 | section 95 | 0_7_0 | 1 | 3e7 | 167.422 | 140.000 | 0 | 177.109 | 167.969 | 167.891 | 0.078 | yes | yes |
| Compatible: simple (0, 7) | vtrace95 | section 95 | 0_7_0 | 2 | 3e7 | 166.641 | 140.000 | 0 | 176.562 | 167.891 | 167.656 | 0.234 | yes | yes |
| Compatible: simple (0, 7) | vtrace95 | section 95 | 7_0_7 | 0 | 3e7 | 165.469 | 136.640 | 0 | 168.359 | 174.531 | 167.891 | 6.641 | yes | yes |
| Compatible: simple (0, 7) | vtrace95 | section 95 | 7_0_7 | 1 | 3e7 | 167.812 | 136.640 | 0 | 169.141 | 174.062 | 168.672 | 5.391 | yes | yes |
| Compatible: simple (0, 7) | vtrace95 | section 95 | 7_0_7 | 2 | 3e7 | 166.875 | 136.640 | 0 | 169.844 | 175.625 | 168.281 | 7.344 | yes | yes |
| Compatible: simple (0, 7) | ewc | section 97 | 0_7_0 | 0 | 3e7 | 170.234 | 140.000 | 0 | 173.750 | 167.031 | 165.625 | 1.406 | yes | yes |
| Compatible: simple (0, 7) | ewc | section 97 | 0_7_0 | 1 | 3e7 | 168.750 | 140.000 | 0 | 175.078 | 166.562 | 167.266 | -0.703 | yes | yes |
| Compatible: simple (0, 7) | ewc | section 97 | 0_7_0 | 2 | 3e7 | 168.906 | 140.000 | 0 | 176.094 | 167.344 | 168.594 | -1.250 | yes | yes |
| Compatible: simple (0, 7) | ewc | section 97 | 7_0_7 | 0 | 3e7 | 168.594 | 136.640 | 0 | 173.047 | 175.859 | 174.766 | 1.094 | yes | yes |
| Compatible: simple (0, 7) | ewc | section 97 | 7_0_7 | 1 | 3e7 | 167.188 | 136.640 | 0 | 167.188 | 174.062 | 167.500 | 6.562 | yes | yes |
| Compatible: simple (0, 7) | ewc | section 97 | 7_0_7 | 2 | 3e7 | 168.125 | 136.640 | 0 | 169.531 | 176.875 | 173.906 | 2.969 | yes | yes |
| Compatible: simple (0, 7) | vtrace97 | section 97 (deterministic) | 0_7_0 | 0 | 3e7 | 166.094 | 140.000 | 0 | 176.953 | 167.969 | 168.438 | -0.469 | yes | yes |
| Compatible: simple (0, 7) | vtrace97 | section 97 (deterministic) | 0_7_0 | 1 | 3e7 | 166.172 | 140.000 | 0 | 178.203 | 169.297 | 169.219 | 0.078 | yes | yes |
| Compatible: simple (0, 7) | vtrace97 | section 97 (deterministic) | 0_7_0 | 2 | 3e7 | 167.109 | 140.000 | 0 | 177.578 | 168.750 | 167.188 | 1.562 | yes | yes |
| Compatible: simple (0, 7) | vtrace97 | section 97 (deterministic) | 7_0_7 | 0 | 3e7 | 169.375 | 136.640 | 0 | 169.844 | 177.344 | 171.406 | 5.938 | yes | yes |
| Compatible: simple (0, 7) | vtrace97 | section 97 (deterministic) | 7_0_7 | 1 | 3e7 | 168.672 | 136.640 | 0 | 167.891 | 175.859 | 165.703 | 10.156 | yes | yes |
| Compatible: simple (0, 7) | vtrace97 | section 97 (deterministic) | 7_0_7 | 2 | 3e7 | 152.500 | 136.640 | 0 | 169.453 | 177.734 | 176.094 | 1.641 | yes | yes |
| Graded: wide (3, 4) | clear | section 95 | 3_4_3 | 0 | 3e7 | 175.938 | 159.360 | 0 | 178.516 | 178.984 | 178.906 | 0.078 | yes | no |
| Graded: wide (3, 4) | clear | section 95 | 3_4_3 | 1 | 3e7 | 174.844 | 159.360 | 0 | 178.594 | 178.281 | 178.281 | 0.000 | yes | yes |
| Graded: wide (3, 4) | clear | section 95 | 3_4_3 | 2 | 3e7 | 175.469 | 159.360 | 0 | 179.688 | 180.391 | 180.312 | 0.078 | yes | no |
| Graded: wide (3, 4) | clear | section 95 | 4_3_4 | 0 | 3e7 | 177.812 | 176.800 | 0 | 179.766 | 178.047 | 175.469 | 2.578 | yes | yes |
| Graded: wide (3, 4) | clear | section 95 | 4_3_4 | 1 | 3e7 | 185.938 | 176.800 | 0 | 201.719 | 206.641 | 200.703 | 5.938 | yes | yes |
| Graded: wide (3, 4) | clear | section 95 | 4_3_4 | 2 | 3e7 | 177.734 | 176.800 | 0 | 180.547 | 176.953 | 175.469 | 1.484 | yes | yes |
| Graded: wide (3, 4) | vtrace95 | section 95 | 3_4_3 | 0 | 3e7 | 170.625 | 159.360 | 0 | 183.750 | 185.781 | 182.422 | 3.359 | yes | yes |
| Graded: wide (3, 4) | vtrace95 | section 95 | 3_4_3 | 1 | 3e7 | 165.312 | 159.360 | 0 | 181.406 | 197.031 | 179.688 | 17.344 | yes | yes |
| Graded: wide (3, 4) | vtrace95 | section 95 | 3_4_3 | 2 | 3e7 | 173.984 | 159.360 | 0 | 180.000 | 181.094 | 179.297 | 1.797 | yes | yes |
| Graded: wide (3, 4) | vtrace95 | section 95 | 4_3_4 | 0 | 3e7 | 178.203 | 176.800 | 0 | 189.453 | 181.641 | 169.531 | 12.109 | yes | yes |
| Graded: wide (3, 4) | vtrace95 | section 95 | 4_3_4 | 1 | 3e7 | 158.594 | 176.800 | 557,056 | 186.016 | 198.594 | 170.078 | 28.516 | yes | yes |
| Graded: wide (3, 4) | vtrace95 | section 95 | 4_3_4 | 2 | 3e7 | 166.016 | 176.800 | 622,592 | 195.156 | 197.500 | 192.266 | 5.234 | yes | yes |
| Graded: wide (3, 4) | ewc | section 97 | 3_4_3 | 0 | 3e7 | 171.328 | 159.360 | 0 | 180.547 | 188.125 | 180.938 | 7.188 | yes | yes |
| Graded: wide (3, 4) | ewc | section 97 | 3_4_3 | 1 | 3e7 | 169.531 | 159.360 | 0 | 183.047 | 182.109 | 180.859 | 1.250 | yes | yes |
| Graded: wide (3, 4) | ewc | section 97 | 3_4_3 | 2 | 3e7 | 174.844 | 159.360 | 0 | 180.000 | 179.453 | 179.141 | 0.312 | yes | yes |
| Graded: wide (3, 4) | ewc | section 97 | 4_3_4 | 0 | 3e7 | 180.000 | 176.800 | 0 | 189.922 | 177.734 | 166.172 | 11.562 | yes | yes |
| Graded: wide (3, 4) | ewc | section 97 | 4_3_4 | 1 | 3e7 | 188.125 | 176.800 | 0 | 192.734 | 196.250 | 188.672 | 7.578 | yes | yes |
| Graded: wide (3, 4) | ewc | section 97 | 4_3_4 | 2 | 3e7 | 186.562 | 176.800 | 0 | 192.500 | 195.000 | 183.672 | 11.328 | yes | yes |
| Graded: wide (3, 4) | vtrace97 | section 97 (deterministic) | 3_4_3 | 0 | 3e7 | 170.391 | 159.360 | 0 | 181.250 | 194.531 | 178.672 | 15.859 | yes | yes |
| Graded: wide (3, 4) | vtrace97 | section 97 (deterministic) | 3_4_3 | 1 | 3e7 | 166.328 | 159.360 | 0 | 181.484 | 186.875 | 178.984 | 7.891 | yes | yes |
| Graded: wide (3, 4) | vtrace97 | section 97 (deterministic) | 3_4_3 | 2 | 3e7 | 173.516 | 159.360 | 0 | 180.156 | 182.422 | 178.672 | 3.750 | yes | yes |
| Graded: wide (3, 4) | vtrace97 | section 97 (deterministic) | 4_3_4 | 0 | 3e7 | 178.984 | 176.800 | 0 | 190.391 | 177.344 | 158.984 | 18.359 | yes | yes |
| Graded: wide (3, 4) | vtrace97 | section 97 (deterministic) | 4_3_4 | 1 | 3e7 | 182.656 | 176.800 | 0 | 192.344 | 198.203 | 183.828 | 14.375 | yes | yes |
| Graded: wide (3, 4) | vtrace97 | section 97 (deterministic) | 4_3_4 | 2 | 3e7 | 166.406 | 176.800 | 327,680 | 195.234 | 195.781 | 183.438 | 12.344 | yes | yes |
| Conflicting: wide (0, 4) | clear | section 86 | 0_4_0 | 0 | 3e7 | -158.438 | 178.720 | 1,212,416 | 207.656 | 183.359 | -175.469 | 358.828 | yes | no |
| Conflicting: wide (0, 4) | clear | section 86 | 0_4_0 | 1 | 3e7 | -156.406 | 178.720 | 1,605,632 | 205.000 | 189.141 | -189.141 | 378.281 | yes | no |
| Conflicting: wide (0, 4) | clear | section 86 | 0_4_0 | 2 | 3e7 | -134.297 | 178.720 | 2,359,296 | 205.547 | 187.266 | -207.656 | 394.922 | yes | no |
| Conflicting: wide (0, 4) | clear | section 86 | 4_0_4 | 0 | 3e7 | -180.312 | 176.800 | 6,258,688 | 181.172 | 181.328 | -154.688 | 336.016 | yes | no |
| Conflicting: wide (0, 4) | clear | section 86 | 4_0_4 | 1 | 3e7 | -125.000 | 176.800 | 983,040 | 208.516 | 180.156 | -121.562 | 301.719 | yes | no |
| Conflicting: wide (0, 4) | clear | section 86 | 4_0_4 | 2 | 3e7 | -157.266 | 176.800 | 3,964,928 | 180.703 | 182.656 | -166.016 | 348.672 | yes | no |
| Conflicting: wide (0, 4) | vtrace95 | section 86 | 0_4_0 | 0 | 3e7 | -174.844 | 178.720 | 7,536,640 | 207.500 | 194.375 | -209.453 | 403.828 | yes | no |
| Conflicting: wide (0, 4) | vtrace95 | section 86 | 0_4_0 | 1 | 3e7 | -150.391 | 178.720 | 4,685,824 | 196.797 | 187.266 | -197.344 | 384.609 | yes | no |
| Conflicting: wide (0, 4) | vtrace95 | section 86 | 0_4_0 | 2 | 3e7 | -158.203 | 178.720 | 5,537,792 | 198.359 | 194.453 | -198.672 | 393.125 | yes | no |
| Conflicting: wide (0, 4) | vtrace95 | section 86 | 4_0_4 | 0 | 3e7 | -208.359 | 176.800 | 3,964,928 | 210.156 | 196.875 | -133.828 | 330.703 | yes | no |
| Conflicting: wide (0, 4) | vtrace95 | section 86 | 4_0_4 | 1 | 3e7 | -200.859 | 176.800 | 4,128,768 | 190.938 | 196.016 | -136.250 | 332.266 | yes | no |
| Conflicting: wide (0, 4) | vtrace95 | section 86 | 4_0_4 | 2 | 3e7 | -187.812 | 176.800 | 4,751,360 | 194.219 | 194.609 | -150.156 | 344.766 | yes | no |
| Conflicting: wide (0, 4) | ewc | section 97 | 0_4_0 | 0 | 3e7 | -133.750 | 178.720 | 12,910,592 | 175.547 | 193.125 | -149.609 | 342.734 | yes | no |
| Conflicting: wide (0, 4) | ewc | section 97 | 0_4_0 | 1 | 3e7 | -124.219 | 178.720 | 2,555,904 | 196.094 | 193.359 | -187.109 | 380.469 | yes | no |
| Conflicting: wide (0, 4) | ewc | section 97 | 0_4_0 | 2 | 3e7 | -145.625 | 178.720 | 1,703,936 | 196.953 | 189.141 | -190.000 | 379.141 | yes | no |
| Conflicting: wide (0, 4) | ewc | section 97 | 4_0_4 | 0 | 3e7 | -147.188 | 176.800 | 3,342,336 | 186.484 | 173.203 | -137.578 | 310.781 | no | no |
| Conflicting: wide (0, 4) | ewc | section 97 | 4_0_4 | 1 | 3e7 | -194.141 | 176.800 | 1,703,936 | 191.562 | 195.625 | -159.141 | 354.766 | yes | no |
| Conflicting: wide (0, 4) | ewc | section 97 | 4_0_4 | 2 | 3e7 | -167.812 | 176.800 | 1,671,168 | 192.109 | 174.062 | -152.266 | 326.328 | no | no |
| Conflicting: wide (0, 4) | vtrace97 | section 97 (deterministic) | 0_4_0 | 0 | 3e7 | -162.812 | 178.720 | 4,587,520 | 215.234 | 190.781 | -212.969 | 403.750 | yes | no |
| Conflicting: wide (0, 4) | vtrace97 | section 97 (deterministic) | 0_4_0 | 1 | 3e7 | -149.453 | 178.720 | 5,570,560 | 197.344 | 196.484 | -201.953 | 398.438 | yes | no |
| Conflicting: wide (0, 4) | vtrace97 | section 97 (deterministic) | 0_4_0 | 2 | 3e7 | -160.859 | 178.720 | 7,405,568 | 198.359 | 195.625 | -192.656 | 388.281 | yes | no |
| Conflicting: wide (0, 4) | vtrace97 | section 97 (deterministic) | 4_0_4 | 0 | 3e7 | -187.031 | 176.800 | 3,670,016 | 197.578 | 176.016 | -170.625 | 346.641 | no | no |
| Conflicting: wide (0, 4) | vtrace97 | section 97 (deterministic) | 4_0_4 | 1 | 3e7 | -198.672 | 176.800 | 3,604,480 | 192.578 | 194.609 | -153.906 | 348.516 | yes | no |
| Conflicting: wide (0, 4) | vtrace97 | section 97 (deterministic) | 4_0_4 | 2 | 3e7 | -189.453 | 176.800 | 8,192,000 | 192.188 | 197.734 | -150.234 | 347.969 | yes | no |
| Fresh pair: wide (1, 9) | vtrace98 | section 98 (deterministic; first stints differ) | 1_9_1 | 0 | 3e7 | 159.297 | 158.400 | 0 | 192.031 | 197.188 | 176.484 | 20.703 | yes | yes |
| Fresh pair: wide (1, 9) | vtrace98 | section 98 (deterministic; first stints differ) | 1_9_1 | 1 | 3e7 | 150.156 | 158.400 | 327,680 | 191.719 | 197.500 | 183.984 | 13.516 | yes | yes |
| Fresh pair: wide (1, 9) | vtrace98 | section 98 (deterministic; first stints differ) | 1_9_1 | 2 | 3e7 | 117.188 | 158.400 | 327,680 | 198.359 | 198.281 | 184.062 | 14.219 | yes | yes |
| Fresh pair: wide (1, 9) | vtrace98 | section 98 (deterministic; first stints differ) | 9_1_9 | 0 | 3e7 | 153.125 | 157.120 | 327,680 | 193.594 | 192.500 | 5.625 | 186.875 | yes | no |
| Fresh pair: wide (1, 9) | vtrace98 | section 98 (deterministic; first stints differ) | 9_1_9 | 1 | 3e7 | 161.094 | 157.120 | 0 | 207.344 | 194.219 | 146.562 | 47.656 | yes | no |
| Fresh pair: wide (1, 9) | vtrace98 | section 98 (deterministic; first stints differ) | 9_1_9 | 2 | 3e7 | 162.812 | 157.120 | 0 | 184.609 | 170.625 | 37.031 | 133.594 | yes | no |
| Fresh pair: wide (1, 9) | clear98 | section 98 (deterministic; first stints differ) | 1_9_1 | 0 | 3e7 | 140.469 | 158.400 | 327,680 | 191.797 | 196.641 | 187.969 | 8.672 | yes | yes |
| Fresh pair: wide (1, 9) | clear98 | section 98 (deterministic; first stints differ) | 1_9_1 | 1 | 3e7 | 166.562 | 158.400 | 0 | 188.672 | 196.016 | 179.922 | 16.094 | yes | yes |
| Fresh pair: wide (1, 9) | clear98 | section 98 (deterministic; first stints differ) | 1_9_1 | 2 | 3e7 | 150.781 | 158.400 | 327,680 | 191.484 | 195.859 | 171.797 | 24.062 | yes | yes |
| Fresh pair: wide (1, 9) | clear98 | section 98 (deterministic; first stints differ) | 9_1_9 | 0 | 3e7 | 185.859 | 157.120 | 0 | 204.766 | 201.875 | 164.844 | 37.031 | yes | no |
| Fresh pair: wide (1, 9) | clear98 | section 98 (deterministic; first stints differ) | 9_1_9 | 1 | 3e7 | 159.922 | 157.120 | 0 | 180.391 | 172.422 | 128.125 | 44.297 | yes | no |
| Fresh pair: wide (1, 9) | clear98 | section 98 (deterministic; first stints differ) | 9_1_9 | 2 | 3e7 | 194.297 | 157.120 | 0 | 196.641 | 197.109 | 162.578 | 34.531 | yes | no |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 0 | 1e7 | 178.906 | 176.800 | 0 | 181.016 | 176.641 | 171.328 | 5.312 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 0 | 3e7 | 177.969 | 176.800 | 0 | 181.406 | 178.047 | 172.969 | 5.078 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 0 | 9e7 | 178.672 | 176.800 | 0 | 181.562 | 179.375 | 179.609 | -0.234 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 1 | 1e7 | 179.141 | 176.800 | 0 | 197.188 | 187.422 | 192.656 | -5.234 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 1 | 3e7 | 176.719 | 176.800 | 327,680 | 202.031 | 208.359 | 203.984 | 4.375 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 1 | 9e7 | 183.906 | 176.800 | 0 | 211.250 | 221.016 | 217.734 | 3.281 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 2 | 1e7 | 177.812 | 176.800 | 0 | 180.781 | 176.250 | 172.266 | 3.984 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 2 | 3e7 | 177.109 | 176.800 | 0 | 181.484 | 178.906 | 174.141 | 4.766 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | clear | section 96 | 4_3_4 | 2 | 9e7 | 178.906 | 176.800 | 0 | 178.906 | 179.609 | 177.344 | 2.266 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 0 | 1e7 | 180.938 | 176.800 | 0 | 192.500 | 178.906 | 160.000 | 18.906 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 0 | 3e7 | 178.984 | 176.800 | 0 | 190.391 | 177.344 | 158.984 | 18.359 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 0 | 9e7 | 181.016 | 176.800 | 0 | 188.438 | 180.156 | 166.797 | 13.359 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 1 | 1e7 | 184.062 | 176.800 | 0 | 197.969 | 196.094 | 189.844 | 6.250 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 1 | 3e7 | 182.656 | 176.800 | 0 | 192.344 | 198.203 | 183.828 | 14.375 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 1 | 9e7 | 170.234 | 176.800 | 327,680 | 194.375 | 198.438 | 176.719 | 21.719 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 2 | 1e7 | 187.734 | 176.800 | 0 | 193.203 | 197.109 | 183.828 | 13.281 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 2 | 3e7 | 166.406 | 176.800 | 327,680 | 195.234 | 195.781 | 183.438 | 12.344 | yes | yes |
| Graded wide 4, 3, 4: B's stint length | vtrace | section 96 | 4_3_4 | 2 | 9e7 | 163.750 | 176.800 | 491,520 | 193.750 | 198.203 | 185.469 | 12.734 | yes | yes |

</details>



<details markdown="1">
<summary>T5. Matched histories: A, B, A against C, B, A (section 94)</summary>

| layout | A | B | C | seed | stream | control_stream | A_bar | A_reference | first_return | control_first_meeting | difference | start_higher | return_to_bar | return_to_bar_censored | control_to_bar | control_to_bar_censored | recovery_sooner | return_to_09_reference | return_to_09_censored | control_to_09_reference | control_to_09_censored | savings | savings_low | savings_high | capped_savings | all_acquired |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| wide | 0 | 4 | 9 | 0 | 0, 4, 0 | 9, 4, 0 | 178.720 | 198.359 | -116.875 | -72.266 | -44.609 | control | 3,932,160 | no | 24,510,464 | no | return | 3,932,160 | no | 24,510,464 | no | 0.840 | 0.840 | 0.840 | 0.840 | yes |
| wide | 0 | 4 | 3 | 1 | 0, 4, 0 | 3, 4, 0 | 178.720 | 197.656 | -129.609 | -121.016 | -8.594 | control | 5,537,792 | no | - | yes | return | 5,472,256 | no | - | yes | - | 0.817 | 1.000 | 0.817 | yes |
| wide | 0 | 4 | 9 | 2 | 0, 4, 0 | 9, 4, 0 | 178.720 | 197.266 | -126.562 | -47.656 | -78.906 | control | 14,450,688 | no | 14,745,600 | no | return | 14,417,920 | no | 14,647,296 | no | 0.016 | 0.016 | 0.016 | 0.016 | no |
| wide | 4 | 0 | 9 | 0 | 4, 0, 4 | 9, 0, 4 | 176.800 | 196.406 | -159.766 | -157.891 | -1.875 | control | 12,550,144 | no | 11,370,496 | no | control | 12,550,144 | no | 11,370,496 | no | -0.104 | -0.104 | -0.104 | -0.104 | yes |
| wide | 4 | 0 | 7 | 1 | 4, 0, 4 | 7, 0, 4 | 176.800 | 197.891 | -194.375 | -85.547 | -108.828 | control | - | yes | 12,582,912 | no | control | - | yes | 13,762,560 | no | - | - | -1.179 | -1.179 | yes |
| wide | 4 | 0 | 9 | 2 | 4, 0, 4 | 9, 0, 4 | 176.800 | 198.516 | -176.406 | -158.281 | -18.125 | control | - | yes | - | yes | unresolved | - | yes | - | yes | - | - | - | 0.000 | yes |
| simple | 0 | 5 | 6 | 0 | 0, 5, 0 | 6, 5, 0 | 140.000 | 167.188 | -72.891 | -118.594 | 45.703 | return | 8,880,128 | no | 25,165,824 | no | return | 9,175,040 | no | 25,624,576 | no | 0.642 | 0.642 | 0.642 | 0.642 | no |
| simple | 0 | 5 | 4 | 1 | 0, 5, 0 | 4, 5, 0 | 140.000 | 174.375 | -89.375 | -93.359 | 3.984 | return | - | yes | 6,881,280 | no | control | - | yes | 12,845,056 | no | - | - | -1.334 | -1.334 | no |
| simple | 0 | 5 | 6 | 2 | 0, 5, 0 | 6, 5, 0 | 140.000 | 176.719 | -67.031 | -127.812 | 60.781 | return | - | yes | 17,039,360 | no | control | - | yes | 17,203,200 | no | - | - | -0.743 | -0.743 | no |
| simple | 5 | 0 | 7 | 0 | 5, 0, 5 | 7, 0, 5 | 138.240 | 176.250 | -130.469 | -172.969 | 42.500 | return | 7,864,320 | no | 12,779,520 | no | return | 11,141,120 | no | 13,598,720 | no | 0.181 | 0.181 | 0.181 | 0.181 | yes |
| simple | 5 | 0 | 3 | 1 | 5, 0, 5 | 3, 0, 5 | 138.240 | 175.000 | -163.516 | -177.891 | 14.375 | return | 21,397,504 | no | - | yes | return | - | yes | - | yes | - | - | - | 0.000 | yes |
| simple | 5 | 0 | 7 | 2 | 5, 0, 5 | 7, 0, 5 | 138.240 | 173.359 | -107.344 | -167.344 | 60.000 | return | 6,717,440 | no | 7,700,480 | no | return | 7,962,624 | no | 11,206,656 | no | 0.289 | 0.289 | 0.289 | 0.289 | yes |

</details>



<details markdown="1">
<summary>T6. The return schedule: B's stint at 1e7, 3e7 and 9e7 (section 96)</summary>

| learner | seed | b_stint | A | B | A0 | A_first_return | A_drop | A_bar | A_to_bar | A_to_bar_censored | A_to_09_A0 | A_to_09_censored | A_end_of_return | B0 | B_after_B | B_end_of_return | B_drop | B_bar | B_to_bar_stint1 | B_to_bar_censored |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| CLEAR | 0 | 1e7 | 4 | 3 | 179.062 | 178.906 | 0.156 | 176.800 | 0 | no | 0 | no | 181.016 | 162.578 | 176.641 | 171.328 | 5.312 | 159.360 | 0 | no |
| CLEAR | 0 | 3e7 | 4 | 3 | 179.062 | 177.969 | 1.094 | 176.800 | 0 | no | 0 | no | 181.406 | 162.578 | 178.047 | 172.969 | 5.078 | 159.360 | 0 | no |
| CLEAR | 0 | 9e7 | 4 | 3 | 179.062 | 178.672 | 0.391 | 176.800 | 0 | no | 0 | no | 181.562 | 162.578 | 179.375 | 179.609 | -0.234 | 159.360 | 0 | no |
| CLEAR | 1 | 1e7 | 4 | 3 | 192.031 | 179.141 | 12.891 | 176.800 | 0 | no | 0 | no | 197.188 | 168.750 | 187.422 | 192.656 | -5.234 | 159.360 | 0 | no |
| CLEAR | 1 | 3e7 | 4 | 3 | 192.031 | 176.719 | 15.312 | 176.800 | 327,680 | no | 0 | no | 202.031 | 168.750 | 208.359 | 203.984 | 4.375 | 159.360 | 0 | no |
| CLEAR | 1 | 9e7 | 4 | 3 | 192.031 | 183.906 | 8.125 | 176.800 | 0 | no | 0 | no | 211.250 | 168.750 | 221.016 | 217.734 | 3.281 | 159.360 | 0 | no |
| CLEAR | 2 | 1e7 | 4 | 3 | 177.812 | 177.812 | 0.000 | 176.800 | 0 | no | 0 | no | 180.781 | 162.031 | 176.250 | 172.266 | 3.984 | 159.360 | 0 | no |
| CLEAR | 2 | 3e7 | 4 | 3 | 177.812 | 177.109 | 0.703 | 176.800 | 0 | no | 0 | no | 181.484 | 162.031 | 178.906 | 174.141 | 4.766 | 159.360 | 0 | no |
| CLEAR | 2 | 9e7 | 4 | 3 | 177.812 | 178.906 | -1.094 | 176.800 | 0 | no | 0 | no | 178.906 | 162.031 | 179.609 | 177.344 | 2.266 | 159.360 | 0 | no |
| V-trace | 0 | 1e7 | 4 | 3 | 180.156 | 180.938 | -0.781 | 176.800 | 0 | no | 0 | no | 192.500 | 162.422 | 178.906 | 160.000 | 18.906 | 159.360 | 0 | no |
| V-trace | 0 | 3e7 | 4 | 3 | 180.156 | 178.984 | 1.172 | 176.800 | 0 | no | 0 | no | 190.391 | 162.422 | 177.344 | 158.984 | 18.359 | 159.360 | 0 | no |
| V-trace | 0 | 9e7 | 4 | 3 | 180.156 | 181.016 | -0.859 | 176.800 | 0 | no | 0 | no | 188.438 | 162.422 | 180.156 | 166.797 | 13.359 | 159.360 | 0 | no |
| V-trace | 1 | 1e7 | 4 | 3 | 192.891 | 184.062 | 8.828 | 176.800 | 0 | no | 0 | no | 197.969 | 178.438 | 196.094 | 189.844 | 6.250 | 159.360 | 0 | no |
| V-trace | 1 | 3e7 | 4 | 3 | 192.891 | 182.656 | 10.234 | 176.800 | 0 | no | 0 | no | 192.344 | 178.438 | 198.203 | 183.828 | 14.375 | 159.360 | 0 | no |
| V-trace | 1 | 9e7 | 4 | 3 | 192.891 | 170.234 | 22.656 | 176.800 | 327,680 | no | 327,680 | no | 194.375 | 178.438 | 198.438 | 176.719 | 21.719 | 159.360 | 0 | no |
| V-trace | 2 | 1e7 | 4 | 3 | 190.469 | 187.734 | 2.734 | 176.800 | 0 | no | 0 | no | 193.203 | 173.438 | 197.109 | 183.828 | 13.281 | 159.360 | 0 | no |
| V-trace | 2 | 3e7 | 4 | 3 | 190.469 | 166.406 | 24.062 | 176.800 | 327,680 | no | 327,680 | no | 195.234 | 173.438 | 195.781 | 183.438 | 12.344 | 159.360 | 0 | no |
| V-trace | 2 | 9e7 | 4 | 3 | 190.469 | 163.750 | 26.719 | 176.800 | 491,520 | no | 327,680 | no | 193.750 | 173.438 | 198.203 | 185.469 | 12.734 | 159.360 | 0 | no |

</details>



<details markdown="1">
<summary>T7. Threshold sensitivity (the November 19 sweep; sections 85, 86, 93, 95, 96, 97 and 98)</summary>

| section | pair | learner | b_stint | budget | runs | holds_both_70% | holds_both_75% | holds_both_80% | holds_both_85% | holds_both_90% |
|---|---|---|---|---|---|---|---|---|---|---|
| 95 | simple (0, 7) | CLEAR | 3e7 | - | 6 | 6 | 6 | 6 | 6 | 6 |
| 95 | simple (0, 7) | V-trace | 3e7 | - | 6 | 6 | 6 | 6 | 6 | 6 |
| 95 | simple (0, 7) | PPO | 3e7 | - | 6 | 5 | 5 | 5 | 5 | 3 |
| 95 | wide (3, 4) | CLEAR | 3e7 | - | 6 | 6 | 6 | 6 | 0 | 0 |
| 95 | wide (3, 4) | V-trace | 3e7 | - | 6 | 6 | 5 | 4 | 0 | 0 |
| 95 | wide (3, 4) | PPO | 3e7 | - | 6 | 6 | 4 | 3 | 3 | 1 |
| 95 | wide (0, 4) | CLEAR | 3e7 | - | 6 | 0 | 0 | 0 | 0 | 0 |
| 95 | wide (0, 4) | V-trace | 3e7 | - | 6 | 0 | 0 | 0 | 0 | 0 |
| 95 | wide (0, 4) | PPO | 3e7 | - | 6 | 0 | 0 | 0 | 0 | 0 |
| 97 | simple (0, 7) | EWC | 3e7 | - | 6 | 6 | 6 | 6 | 6 | 6 |
| 97 | simple (0, 7) | V-trace (control) | 3e7 | - | 6 | 6 | 6 | 6 | 6 | 5 |
| 97 | wide (3, 4) | EWC | 3e7 | - | 6 | 6 | 6 | 6 | 2 | 0 |
| 97 | wide (3, 4) | V-trace (control) | 3e7 | - | 6 | 6 | 6 | 5 | 1 | 0 |
| 97 | wide (0, 4) | EWC | 3e7 | - | 6 | 0 | 0 | 0 | 0 | 0 |
| 97 | wide (0, 4) | V-trace (control) | 3e7 | - | 6 | 0 | 0 | 0 | 0 | 0 |
| 96 | wide (4, 3, 4) | CLEAR | 1e7 | - | 3 | 3 | 3 | 3 | 0 | 0 |
| 96 | wide (4, 3, 4) | CLEAR | 3e7 | - | 3 | 3 | 3 | 2 | 0 | 0 |
| 96 | wide (4, 3, 4) | CLEAR | 9e7 | - | 3 | 3 | 3 | 3 | 0 | 0 |
| 96 | wide (4, 3, 4) | V-trace | 1e7 | - | 3 | 3 | 3 | 3 | 0 | 0 |
| 96 | wide (4, 3, 4) | V-trace | 3e7 | - | 3 | 3 | 3 | 2 | 0 | 0 |
| 96 | wide (4, 3, 4) | V-trace | 9e7 | - | 3 | 3 | 2 | 1 | 0 | 0 |
| 98 | wide (1, 9) | CLEAR | 3e7 | - | 6 | 6 | 5 | 4 | 2 | 2 |
| 98 | wide (1, 9) | V-trace | 3e7 | - | 6 | 5 | 5 | 3 | 0 | 0 |
| 93 | simple (0, 7) | joint (PPO) | - | 3e7 | 3 | 3 | 3 | 3 | 3 | 3 |
| 93 | simple (0, 7) | joint (PPO) | - | 6e7 | 3 | 3 | 3 | 3 | 3 | 3 |
| 93 | simple (0, 7) | joint (PPO) | - | 9e7 | 3 | 3 | 3 | 3 | 3 | 3 |
| 93 | wide (3, 4) | joint (PPO) | - | 3e7 | 3 | 3 | 3 | 3 | 2 | 0 |
| 93 | wide (3, 4) | joint (PPO) | - | 6e7 | 3 | 3 | 3 | 3 | 3 | 0 |
| 93 | wide (3, 4) | joint (PPO) | - | 9e7 | 3 | 3 | 3 | 3 | 3 | 0 |
| 85 | wide (0, 4) | joint (PPO) | - | 3e7 | 3 | 1 | 0 | 0 | 0 | 0 |
| 85 | wide (0, 4) | joint (PPO) | - | 6e7 | 3 | 3 | 2 | 1 | 0 | 0 |
| 85 | wide (0, 4) | joint (PPO) | - | 9e7 | 3 | 3 | 2 | 1 | 0 | 0 |
| 98 | wide (1, 9) | joint (PPO) | - | 3e7 | 3 | 3 | 3 | 3 | 3 | 3 |
| 98 | wide (1, 9) | joint (PPO) | - | 6e7 | 3 | 3 | 3 | 3 | 3 | 3 |
| 98 | wide (1, 9) | joint (PPO) | - | 9e7 | 3 | 3 | 3 | 3 | 3 | 3 |

</details>



<details markdown="1">
<summary>T8. Costs (every complete record)</summary>

| section | learner | variant | runs | env_turns_per_run | fisher_turns_per_run | updates_per_run | gradient_steps_per_run | hours_per_run | env_turns_total | fisher_turns_total | interaction_turns_total | updates_total | gradient_steps_total | gradient_sequences_total | seconds_total | stored_replay_bytes_max | ewc_statistics_bytes | boundaries | ewc_boundaries_given |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 84 | sequential_unannounced | - | 6 | 89,948,160 | 0 | 2,745 | 43,920 | 3.31–3.44 | 539,688,960 | 0 | 539,688,960 | 16,470 | 263,520 | - | 72,967 | - | - | unannounced | - |
| 85 | joint_unannounced | - | 3 | 89,948,160 | 0 | 2,745 | 43,920 | 3.36–3.45 | 269,844,480 | 0 | 269,844,480 | 8,235 | 131,760 | - | 36,935 | - | - | unannounced | - |
| 86 | clear_unannounced | - | 6 | 89,948,160 | 0 | 2,745 | 10,980 | 2.20–2.25 | 539,688,960 | 0 | 539,688,960 | 16,470 | 65,880 | 8,432,640 | 48,099 | 6,070,547,296 | - | unannounced | - |
| 86 | vtrace_unannounced | - | 6 | 89,948,160 | 0 | 2,745 | 10,980 | 1.82–1.96 | 539,688,960 | 0 | 539,688,960 | 16,470 | 65,880 | 4,216,320 | 40,915 | - | - | unannounced | - |
| 87 | clear_unannounced | stored state and burn-in | 6 | 89,948,160 | 0 | 2,745 | 10,980 | 2.12–2.15 | 539,688,960 | 0 | 539,688,960 | 16,470 | 65,880 | 10,343,160 | 46,016 | 6,110,546,784 | - | unannounced | - |
| 88 | sequential_unannounced | - | 6 | 89,948,160 | 0 | 2,745 | 43,920 | 6.68–6.70 | 539,688,960 | 0 | 539,688,960 | 16,470 | 263,520 | - | 144,545 | - | - | unannounced | - |
| 89 | sequential_unannounced | - | 24 | 89,948,160 | 0 | 2,745 | 43,920 | 6.33–6.80 | 2,158,755,840 | 0 | 2,158,755,840 | 65,880 | 1,054,080 | - | 567,106 | - | - | unannounced | - |
| 93 | joint_unannounced | - | 15 | 89,948,160 | 0 | 2,745 | 43,920 | 3.66–6.36 | 1,349,222,400 | 0 | 1,349,222,400 | 41,175 | 658,800 | - | 281,335 | - | - | unannounced | - |
| 94 | sequential_unannounced | - | 12 | 89,948,160 | 0 | 2,745 | 43,920 | 5.63–7.24 | 1,079,377,920 | 0 | 1,079,377,920 | 32,940 | 527,040 | - | 272,057 | - | - | unannounced | - |
| 95 | clear_unannounced | - | 12 | 89,948,160 | 0 | 2,745 | 10,980 | 3.17–4.47 | 1,079,377,920 | 0 | 1,079,377,920 | 32,940 | 131,760 | 16,865,280 | 156,349 | 6,110,546,784 | - | unannounced | - |
| 95 | vtrace_unannounced | - | 12 | 89,948,160 | 0 | 2,745 | 10,980 | 2.60–3.89 | 1,079,377,920 | 0 | 1,079,377,920 | 32,940 | 131,760 | 8,432,640 | 137,411 | - | - | unannounced | - |
| 96 | clear_unannounced | B stint 1e7 | 3 | 69,959,680 | 0 | 2,135 | 8,540 | 3.60–3.82 | 209,879,040 | 0 | 209,879,040 | 6,405 | 25,620 | 3,279,360 | 39,731 | 6,110,546,784 | - | unannounced | - |
| 96 | clear_unannounced | B stint 3e7 | 3 | 89,948,160 | 0 | 2,745 | 10,980 | 4.93–5.23 | 269,844,480 | 0 | 269,844,480 | 8,235 | 32,940 | 4,216,320 | 54,819 | 6,110,546,784 | - | unannounced | - |
| 96 | clear_unannounced | B stint 9e7 | 3 | 149,946,368 | 0 | 4,576 | 18,304 | 7.92–8.78 | 449,839,104 | 0 | 449,839,104 | 13,728 | 54,912 | 7,028,736 | 91,645 | 6,110,546,784 | - | unannounced | - |
| 96 | vtrace_unannounced | B stint 1e7 | 3 | 69,959,680 | 0 | 2,135 | 8,540 | 3.13–3.29 | 209,879,040 | 0 | 209,879,040 | 6,405 | 25,620 | 1,639,680 | 34,386 | - | - | unannounced | - |
| 96 | vtrace_unannounced | B stint 3e7 | 3 | 89,948,160 | 0 | 2,745 | 10,980 | 4.10–4.45 | 269,844,480 | 0 | 269,844,480 | 8,235 | 32,940 | 2,108,160 | 45,560 | - | - | unannounced | - |
| 96 | vtrace_unannounced | B stint 9e7 | 3 | 149,946,368 | 0 | 4,576 | 18,304 | 6.96–7.55 | 449,839,104 | 0 | 449,839,104 | 13,728 | 54,912 | 3,514,368 | 77,450 | - | - | unannounced | - |
| 97 | ewc_switches | development, lambda 1.3 | 1 | 59,965,440 | 131,072 | 1,830 | 7,320 | 2.19 | 59,965,440 | 131,072 | 60,096,512 | 1,830 | 7,320 | 468,480 | 7,923 | - | 2,220,792 | consolidation | consolidation after stint 0 (updates 914); 131,072 turns with the departing partner per switch; lambda 1.3 |
| 97 | ewc_switches | development, lambda 13 | 1 | 59,965,440 | 131,072 | 1,830 | 7,320 | 2.19 | 59,965,440 | 131,072 | 60,096,512 | 1,830 | 7,320 | 468,480 | 7,926 | - | 2,220,792 | consolidation | consolidation after stint 0 (updates 914); 131,072 turns with the departing partner per switch; lambda 13.0 |
| 97 | ewc_switches | development, lambda 134 | 1 | 59,965,440 | 131,072 | 1,830 | 7,320 | 2.20 | 59,965,440 | 131,072 | 60,096,512 | 1,830 | 7,320 | 468,480 | 7,966 | - | 2,220,792 | consolidation | consolidation after stint 0 (updates 914); 131,072 turns with the departing partner per switch; lambda 134.0 |
| 97 | vtrace_unannounced | development, vtrace | 1 | 59,965,440 | 0 | 1,830 | 7,320 | 2.18 | 59,965,440 | 0 | 59,965,440 | 1,830 | 7,320 | 468,480 | 7,857 | - | - | unannounced | - |
| 97 | ewc_switches | - | 18 | 89,948,160 | 262,144 | 2,745 | 10,980 | 1.56–3.29 | 1,619,066,880 | 4,718,592 | 1,623,785,472 | 49,410 | 197,640 | 12,648,960 | 180,145 | - | 2,215,672–2,220,792 | consolidation | consolidation after stints 0, 1 (updates 914, 1829); 131,072 turns with the departing partner per switch; lambda 1.3 |
| 97 | vtrace_unannounced | - | 15 | 89,948,160 | 0 | 2,745 | 10,980 | 2.50–3.30 | 1,349,222,400 | 0 | 1,349,222,400 | 41,175 | 164,700 | 10,540,800 | 159,413 | - | - | unannounced | - |
| 98 | clear_unannounced | - | 6 | 89,948,160 | 0 | 2,745 | 10,980 | 2.38–5.81 | 539,688,960 | 0 | 539,688,960 | 16,470 | 65,880 | 8,432,640 | 109,396 | 6,110,546,784 | - | unannounced | - |
| 98 | joint_unannounced | - | 3 | 89,948,160 | 0 | 2,745 | 43,920 | 5.46–5.84 | 269,844,480 | 0 | 269,844,480 | 8,235 | 131,760 | - | 61,386 | - | - | unannounced | - |
| 98 | vtrace_unannounced | - | 6 | 89,948,160 | 0 | 2,745 | 10,980 | 2.17–5.03 | 539,688,960 | 0 | 539,688,960 | 16,470 | 65,880 | 4,216,320 | 86,458 | - | - | unannounced | - |
| 99 | vtrace_unannounced | four pass | 2 | 99,975,168 | 0 | 3,051 | 48,816 | 0.39–0.40 | 199,950,336 | 0 | 199,950,336 | 6,102 | 97,632 | 6,248,448 | 2,873 | - | - | unannounced | - |
| 99 | vtrace_unannounced | one pass | 2 | 99,975,168 | 0 | 3,051 | 12,204 | 0.17 | 199,950,336 | 0 | 199,950,336 | 6,102 | 24,408 | 1,562,112 | 1,254 | - | - | unannounced | - |
| 100 | ppo_unannounced | alone | 6 | 99,975,168 | 0 | 3,051 | 48,816 | 0.38–0.40 | 599,851,008 | 0 | 599,851,008 | 18,306 | 292,896 | 18,745,344 | 8,385 | - | - | unannounced | - |
| 100 | joint_ppo | joint | 3 | 199,950,336 | 0 | 6,102 | 97,632 | 0.78–0.79 | 599,851,008 | 0 | 599,851,008 | 18,306 | 292,896 | 18,745,344 | 8,497 | - | - | unannounced | - |

</details>



<details markdown="1">
<summary>T9. Hanabi qualification (sections 99 and 100)</summary>

| section | recipe | seed | run | learner | epochs | member | member_name | turns | endpoint | bar | margin | at_bar | score_at_1e8 | first_crossing_turns |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 99 | one pass | 0 | alone_0 | vtrace_unannounced | 1 | 0 | ippo_mlp_s0 | 99,975,168 | 10.447 | 13.909 | -3.462 | no | - | never |
| 99 | one pass | 0 | alone_2 | vtrace_unannounced | 1 | 2 | ippo_mlp_s2 | 99,975,168 | 9.883 | 11.862 | -1.979 | no | - | never |
| 99 | four pass | 0 | alone_0 | vtrace_unannounced | 4 | 0 | ippo_mlp_s0 | 99,975,168 | 5.030 | 13.909 | -8.879 | no | - | never |
| 99 | four pass | 0 | alone_2 | vtrace_unannounced | 4 | 2 | ippo_mlp_s2 | 99,975,168 | 10.095 | 11.862 | -1.767 | no | - | never |
| 100 | ppo | 0 | alone_0 | ppo_unannounced | 4 | 0 | ippo_mlp_s0 | 99,975,168 | 13.832 | 13.909 | -0.077 | no | - | never |
| 100 | ppo | 0 | alone_2 | ppo_unannounced | 4 | 2 | ippo_mlp_s2 | 99,975,168 | 13.367 | 11.862 | 1.505 | yes | - | 21,364,736 |
| 100 | ppo | 0 | joint | joint_ppo | 4 | 0 | ippo_mlp_s0 | 199,950,336 | 15.621 | 13.909 | 1.712 | yes | 14.318 | - |
| 100 | ppo | 0 | joint | joint_ppo | 4 | 2 | ippo_mlp_s2 | 199,950,336 | 14.164 | 11.862 | 2.302 | yes | 13.173 | - |
| 100 | ppo | 1 | alone_0 | ppo_unannounced | 4 | 0 | ippo_mlp_s0 | 99,975,168 | 14.500 | 13.909 | 0.591 | yes | - | 56,459,264 |
| 100 | ppo | 1 | alone_2 | ppo_unannounced | 4 | 2 | ippo_mlp_s2 | 99,975,168 | 13.639 | 11.862 | 1.777 | yes | - | 19,005,440 |
| 100 | ppo | 1 | joint | joint_ppo | 4 | 0 | ippo_mlp_s0 | 199,950,336 | 15.670 | 13.909 | 1.761 | yes | 14.492 | - |
| 100 | ppo | 1 | joint | joint_ppo | 4 | 2 | ippo_mlp_s2 | 199,950,336 | 14.334 | 11.862 | 2.472 | yes | 13.149 | - |
| 100 | ppo | 2 | alone_0 | ppo_unannounced | 4 | 0 | ippo_mlp_s0 | 99,975,168 | 14.528 | 13.909 | 0.619 | yes | - | 53,051,392 |
| 100 | ppo | 2 | alone_2 | ppo_unannounced | 4 | 2 | ippo_mlp_s2 | 99,975,168 | 13.487 | 11.862 | 1.626 | yes | - | 20,447,232 |
| 100 | ppo | 2 | joint | joint_ppo | 4 | 0 | ippo_mlp_s0 | 199,950,336 | 15.658 | 13.909 | 1.749 | yes | 14.786 | - |
| 100 | ppo | 2 | joint | joint_ppo | 4 | 2 | ippo_mlp_s2 | 199,950,336 | 14.284 | 11.862 | 2.422 | yes | 13.362 | - |

</details>

## The later practice experiment

On wide (1, 7) we matched total practice with A and B and the final stretch with B. PPO trained for a requested 150 million steps, with a letter of practice lasting 7.5 million. Six arm pairs cover both orders and three seeds. The average difference at A’s return was +0.2 in one order and +2.3 in the other, below the declared 30-point threshold.

| A, B | Seed | A after B, blocked | A after B, reunions | Return gain | Drop gain |
|---|---:|---:|---:|---:|---:|
| 1, 7 | 0 | 22.4 | 43.8 | +21.3 | +20.9 |
| 1, 7 | 1 | 39.2 | 56.2 | +17.0 | +15.0 |
| 1, 7 | 2 | 54.5 | 16.7 | −37.7 | −25.9 |
| **1, 7 mean** | | | | **+0.2** | **+3.4** |
| 7, 1 | 0 | 24.5 | 48.0 | +23.5 | +24.8 |
| 7, 1 | 1 | 18.2 | 7.7 | −10.5 | −8.0 |
| 7, 1 | 2 | 23.4 | 17.3 | −6.0 | −4.3 |
| **7, 1 mean** | | | | **+2.3** | **+4.1** |

### Sources and further reading

[Schulman et al., Proximal Policy Optimization](https://arxiv.org/abs/1707.06347) · [Espeholt et al., V-trace](https://proceedings.mlr.press/v80/espeholt18a.html) · [Rolnick et al., CLEAR](https://papers.nips.cc/paper_files/paper/2019/file/fa7cdfad1a5aaf8370ebeda47a1ff1c3-Paper.pdf) · [Kirkpatrick et al., EWC](https://doi.org/10.1073/pnas.1611835114). [Read the chapter on training with B](/blog/returning-partners/two-ways-to-remember/).
