---
layout: post
title: "The broader October kitchen comparison"
permalink: /blog/returning-partners/october-training-tables/
---

Most of the October experiments used the same four questions. What could a new cook do with this partner? What changed when that same partner came back? Would carrying the memory help equally with a newcomer at the same position? What did a substitute lose by arriving after someone else? Keeping the questions fixed let us see which part changed when we changed the training.

The October 24 Friday comparison below includes the scripted reference, the informed reference, PLASTIC-style policy selection, recurrent policies, partner-prediction models and in-context learners. “Seen” and “held-out” refer to partner behaviors during training. Each test averaged 32 evaluation draws. The specialist chapter breaks the cast out by name. Here each training seed and regime keeps its own row.



<details markdown="1">
<summary>Friday comparison · Asymmetric advantages</summary>

| agent | regime | seed | held-out: first meeting | familiarity gain | return gain | carried - erased (return) | carried - erased (new partner) | seen: first meeting | familiarity gain | return gain |
|---|---|---|---|---|---|---|---|---|---|---|
| PLASTIC-Policy (scripted responses) | library_filter | 0 | 198.9 | +3.2 | +2.0 | +5.2 | +3.2 | 196.0 | +6.1 | +7.3 |
| PLASTIC-Policy (scripted responses, identity cue) | library_filter_cue | 0 | 195.7 | +4.2 | +2.8 | +2.8 | +0.0 | 198.8 | +4.4 | +4.4 |
| PLASTIC-Policy (trained responses) | library_filter_trained | 0 | 138.4 | +2.2 | +1.7 | -0.2 | -1.9 | 152.7 | +0.9 | +0.9 |
| PLASTIC-Policy (trained responses, identity cue) | library_filter_cue_trained | 0 | 140.3 | -0.2 | -0.8 | -0.8 | +0.0 | 151.8 | +2.7 | +2.7 |
| PLASTIC-Policy, own type model (scripted responses) | library_filter_view | 0 | 192.0 | +6.0 | +9.2 | +0.3 | -8.9 | 190.3 | +5.2 | +6.2 |
| PLASTIC-Policy, own type model (scripted responses, identity cue) | library_filter_view_cue | 0 | 201.0 | +4.4 | +3.1 | +3.1 | +0.0 | 193.9 | +8.1 | +8.1 |
| PLASTIC-Policy, own type model (trained responses) | library_filter_view_trained | 0 | 139.8 | +1.1 | +1.5 | -0.4 | -1.9 | 150.8 | +3.0 | +2.7 |
| PLASTIC-Policy, own type model (trained responses, identity cue) | library_filter_view_cue_trained | 0 | 141.7 | -0.1 | -0.8 | -0.8 | +0.0 | 150.5 | +3.2 | +3.2 |
| in-context gru | streams | 0 | 127.7 | -2.2 | -1.1 | -7.2 | -6.0 | 180.4 | +7.0 | -2.0 |
| in-context gru | streams | 1 | 123.8 | -1.9 | +1.8 | -5.6 | -7.4 | 171.0 | +8.6 | +7.5 |
| in-context gru | streams | 2 | 129.4 | -0.5 | -0.7 | +4.1 | +4.8 | 179.7 | +3.4 | -4.5 |
| in-context transformer | streams | 0 | 113.6 | +13.3 | +13.4 | -10.1 | -23.5 | 172.7 | -1.1 | +1.0 |
| in-context transformer | streams | 1 | 101.5 | +13.8 | +22.2 | -5.1 | -27.3 | 159.5 | +3.7 | +8.3 |
| in-context transformer | streams | 2 | 109.6 | +10.5 | +15.5 | +3.0 | -12.5 | 166.7 | +1.7 | +12.0 |
| random floor | library_random | 0 | 10.5 | +0.0 | +0.0 | +0.0 | +0.0 | 90.8 | +0.0 | +0.0 |
| rl2 | blocked | 0 | 70.0 | +0.1 | +0.2 | -20.5 | -20.7 | 126.9 | -0.1 | -0.4 |
| rl2 | streams | 0 | 105.7 | +2.1 | +0.3 | -4.5 | -4.8 | 135.6 | +1.1 | +0.5 |
| rl2 | streams | 1 | 112.2 | +0.5 | +0.1 | -0.4 | -0.5 | 133.0 | +1.9 | -0.9 |
| rl2 | streams | 2 | 102.1 | -0.1 | -0.0 | -0.5 | -0.5 | 129.5 | +0.5 | -1.4 |
| rl2 | streams_cue | 0 | 106.4 | +1.8 | -0.2 | -2.0 | -1.7 | 133.5 | +0.6 | +1.4 |
| rl2 100M | streams | 0 | 139.2 | -1.2 | -0.5 | +0.5 | +1.0 | 146.3 | -0.8 | -0.6 |
| rl2 aux | streams | 0 | 110.8 | +0.4 | -0.4 | -1.8 | -1.4 | 135.2 | +0.6 | +0.7 |
| rl2 aux | streams | 1 | 110.2 | +0.0 | -0.2 | -0.5 | -0.3 | 136.2 | -2.9 | -0.3 |
| rl2 aux | streams | 2 | 109.4 | -0.6 | +0.2 | +1.3 | +1.1 | 137.0 | -1.9 | -0.8 |
| rl2 matched | aabaa | 0 | 130.5 | +0.3 | -0.4 | +9.8 | +10.2 | 135.4 | +0.9 | +0.6 |
| rl2 matched | aabaa_cue | 0 | 132.2 | -0.4 | +0.5 | +2.1 | +1.6 | 141.6 | -0.2 | +0.0 |
| rl2 matched | streams | 0 | 128.6 | -0.8 | -0.2 | +7.9 | +8.1 | 139.1 | -1.5 | +0.0 |
| rl2 matched | streams | 1 | 129.8 | +0.4 | +0.3 | +1.4 | +1.1 | 146.5 | -1.1 | -1.9 |
| rl2 matched | streams | 2 | 128.8 | -0.7 | -0.6 | -6.0 | -5.4 | 143.5 | -2.2 | -2.9 |
| rl2 matched + meliba | streams | 0 | 158.9 | +10.2 | +1.7 | +2.9 | +1.2 | 154.5 | +1.1 | +0.1 |
| rl2 matched + meliba | streams | 1 | 144.9 | +1.0 | -0.3 | +0.4 | +0.7 | 147.6 | +0.4 | +0.2 |
| rl2 matched + meliba | streams | 2 | 142.6 | +3.1 | +0.4 | -0.5 | -0.9 | 146.0 | +0.0 | +1.0 |
| rl2 matched + meliba frozen-belief | streams | 0 | 128.6 | -0.4 | +0.1 | +18.7 | +18.6 | 129.8 | +2.0 | +0.2 |
| rl2 matched + meliba frozen-belief | streams | 1 | 127.0 | -0.6 | +0.4 | -0.9 | -1.3 | 143.6 | -2.5 | -0.2 |
| rl2 matched + meliba frozen-belief | streams | 2 | 125.6 | -0.9 | -1.1 | -1.8 | -0.7 | 139.8 | -1.1 | +0.9 |
| rl2 matched + meliba no-gru | streams | 0 | 144.6 | +1.9 | +0.8 | -1.5 | -2.2 | 145.5 | +0.7 | -3.4 |
| rl2 matched + meliba no-gru | streams | 1 | 148.0 | -0.1 | +0.0 | -1.0 | -1.0 | 146.0 | +0.5 | +0.8 |
| rl2 matched + meliba no-gru | streams | 2 | 146.1 | +1.1 | +1.0 | +0.3 | -0.7 | 148.0 | -1.2 | -1.3 |
| rl2 matched + meliba no-shaping | single | 0 | 130.1 | +13.4 | +15.5 | +10.9 | -4.6 | 136.6 | +6.7 | +9.7 |
| rl2 matched + meliba no-shaping | single | 1 | 136.5 | +6.5 | +7.0 | -0.9 | -7.9 | 144.3 | +2.3 | +1.5 |
| rl2 matched + meliba no-shaping | single | 2 | 139.2 | +5.8 | +5.5 | -2.1 | -7.6 | 144.4 | +4.4 | +4.2 |
| rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | 138.6 | +0.4 | -1.2 | -1.6 | -0.3 | 134.7 | +0.2 | +2.1 |
| rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | 147.5 | -0.0 | -0.2 | +0.2 | +0.3 | 148.8 | +0.5 | +0.4 |
| rl2 matched guided all_rounder | streams | 0 | 263.6 | +2.3 | +0.5 | +5.7 | +5.2 | 247.0 | -0.2 | -0.2 |
| rl2 matched guided all_rounder | streams | 1 | 258.0 | +0.7 | +1.0 | +17.1 | +16.2 | 240.3 | -0.5 | -0.2 |
| rl2 matched guided all_rounder | streams | 2 | 269.8 | -0.5 | +0.2 | +14.3 | +14.1 | 226.4 | +0.4 | +0.1 |
| rl2 matched guided class | streams | 0 | 265.5 | +0.8 | +0.6 | +1.9 | +1.3 | 259.1 | -0.5 | -1.0 |
| rl2 matched guided class | streams | 1 | 266.3 | +0.2 | +0.2 | +6.5 | +6.3 | 258.7 | +0.7 | +0.9 |
| rl2 matched guided class | streams | 2 | 274.0 | +0.9 | +0.7 | +12.7 | +12.0 | 260.4 | +0.3 | +0.5 |
| rl2 matched guided class | streams_cue | 0 | 263.2 | +1.4 | -0.1 | +4.9 | +5.0 | 248.8 | +1.7 | +0.2 |
| rl2 matched guided class | streams_cue | 1 | 265.0 | +1.1 | +0.5 | +3.5 | +2.9 | 259.6 | -1.2 | +0.2 |
| rl2 matched guided class | streams_cue | 2 | 274.8 | +0.2 | +0.0 | +7.2 | +7.2 | 264.3 | +0.7 | +0.2 |
| rl2 matched guided class + meliba | streams | 0 | 283.7 | +0.5 | -0.3 | +0.0 | +0.3 | 274.8 | +0.2 | +0.0 |
| rl2 matched guided class + meliba | streams | 1 | 283.1 | +0.5 | +0.6 | +0.3 | -0.3 | 276.0 | -0.3 | +0.0 |
| rl2 matched guided class + meliba | streams | 2 | 282.7 | +0.2 | +0.2 | +0.8 | +0.6 | 273.5 | -1.1 | +0.4 |
| rl2 matched guided class indexed | streams_cue | 0 | 260.9 | +1.0 | +1.5 | +1.5 | -0.0 | 251.6 | +5.4 | +5.4 |
| rl2 matched guided class indexed | streams_cue | 1 | 260.4 | +0.1 | +0.2 | +0.0 | -0.2 | 236.2 | +5.5 | +5.8 |
| rl2 matched guided class indexed | streams_cue | 2 | 263.8 | +0.0 | +0.2 | +0.2 | +0.0 | 236.9 | +3.6 | +2.7 |
| rl2 matched guided class indexed encounter-reset | streams_cue | 0 | 271.8 | +0.0 | -0.0 | +0.1 | +0.1 | 265.1 | -0.2 | +0.0 |
| rl2 matched guided class indexed encounter-reset | streams_cue | 1 | 262.0 | +0.2 | +0.0 | -0.0 | -0.0 | 260.1 | +0.1 | +0.2 |
| rl2 matched guided class indexed encounter-reset | streams_cue | 2 | 272.1 | -0.0 | +0.0 | +0.0 | -0.0 | 262.9 | -0.3 | -0.1 |
| rl2 matched no-shaping | single | 0 | 129.3 | -1.0 | -2.2 | +3.9 | +6.1 | 136.6 | -2.0 | +1.3 |
| rl2 matched no-shaping fixed partner all_rounder | single | 0 | 134.8 | -0.4 | -0.1 | -1.7 | -1.6 | 132.9 | +0.1 | +0.2 |
| rl2 matched no-shaping fixed partner onion_bot | single | 0 | 147.6 | -0.1 | +0.0 | +0.3 | +0.3 | 106.1 | +0.0 | +0.5 |
| rl2 matched transformer | streams | 0 | 146.1 | +0.2 | -0.3 | -1.4 | -1.1 | 142.0 | +1.7 | +0.7 |
| rl2 matched transformer guided class | streams | 0 | 256.6 | +1.9 | +2.1 | +3.2 | +1.1 | 216.9 | +2.6 | +1.2 |
| rl2 matched transformer guided class | streams | 1 | 260.8 | -0.0 | -0.3 | +0.3 | +0.6 | 218.1 | -2.4 | -1.7 |
| rl2 matched transformer guided class | streams | 2 | 262.1 | +0.5 | +0.7 | +2.9 | +2.2 | 221.7 | -0.4 | -1.7 |
| rppo | aabaa | 0 | 125.0 | +0.7 | +0.0 | -1.9 | -2.0 | 137.3 | -2.7 | -3.1 |
| rppo | aabaa_cue | 0 | 117.0 | +2.2 | -0.7 | +1.9 | +2.6 | 132.0 | -0.9 | -0.7 |
| rppo | blocked | 0 | 129.2 | +3.8 | +0.7 | -5.8 | -6.5 | 135.3 | +2.6 | +0.5 |
| rppo | streams | 0 | 127.8 | -0.8 | +0.2 | -1.8 | -2.0 | 141.2 | -1.6 | -0.5 |
| rppo | streams | 1 | 126.6 | -0.3 | +0.0 | -4.2 | -4.3 | 139.4 | +0.0 | +0.0 |
| rppo | streams | 2 | 125.6 | +1.6 | +0.4 | -0.8 | -1.2 | 137.3 | +0.2 | +1.2 |
| rppo | streams_cue | 0 | 127.1 | +0.4 | +0.3 | +6.0 | +5.8 | 133.5 | +2.7 | +0.5 |
| rppo guided all_rounder | streams | 0 | 263.1 | -0.8 | -0.1 | +8.2 | +8.2 | 226.6 | -0.5 | -0.5 |
| rppo guided all_rounder | streams | 1 | 260.6 | +1.0 | +0.4 | +16.7 | +16.3 | 244.4 | -0.2 | -0.2 |
| rppo guided all_rounder | streams | 2 | 262.3 | +0.2 | +0.5 | +14.4 | +13.8 | 243.7 | +0.2 | -0.9 |
| rppo guided class | streams | 0 | 263.5 | +0.5 | +0.5 | +9.1 | +8.6 | 244.4 | +1.0 | -0.1 |
| rppo guided class | streams | 1 | 267.2 | -0.8 | -0.9 | +10.2 | +11.1 | 253.4 | +0.6 | +1.0 |
| rppo guided class | streams | 2 | 272.0 | +0.2 | -0.0 | +11.1 | +11.1 | 255.5 | -0.2 | -0.5 |
| rppo no-shaping | single | 0 | 123.7 | -2.0 | -1.2 | +9.2 | +10.3 | 129.0 | +0.9 | +0.6 |
| rppo no-shaping fixed partner all_rounder | single | 0 | 135.5 | +2.2 | -0.0 | -3.2 | -3.2 | 133.4 | -0.9 | -2.2 |
| rppo no-shaping fixed partner onion_bot | single | 0 | 147.8 | +0.1 | +0.0 | -0.0 | -0.0 | 132.4 | +0.0 | +0.0 |
| told the partner (scripted response) | library_told | 0 | 216.5 | +0.0 | +0.0 | +0.0 | +0.0 | 202.9 | +0.0 | +0.0 |
| told the partner (trained response) | library_told_trained | 0 | 142.7 | +0.0 | +0.0 | +0.0 | +0.0 | 154.5 | +0.0 | +0.0 |

</details>



<details markdown="1">
<summary>Friday comparison · Cramped room</summary>

| agent | regime | seed | held-out: first meeting | familiarity gain | return gain | carried - erased (return) | carried - erased (new partner) | seen: first meeting | familiarity gain | return gain |
|---|---|---|---|---|---|---|---|---|---|---|
| PLASTIC-Policy (scripted responses) | library_filter | 0 | 67.1 | +0.6 | +0.6 | +0.1 | -0.5 | 88.2 | +2.7 | +2.7 |
| PLASTIC-Policy (scripted responses, identity cue) | library_filter_cue | 0 | 67.6 | +0.5 | +0.5 | +0.5 | +0.0 | 88.8 | +1.6 | +1.6 |
| PLASTIC-Policy (trained responses) | library_filter_trained | 0 | 87.9 | +1.6 | +1.4 | +0.0 | -1.3 | 179.4 | +0.8 | +0.8 |
| PLASTIC-Policy (trained responses, identity cue) | library_filter_cue_trained | 0 | 89.2 | +0.7 | +0.2 | +0.2 | +0.0 | 179.1 | +0.6 | +0.6 |
| PLASTIC-Policy, own type model (scripted responses) | library_filter_view | 0 | 69.0 | +0.6 | -0.2 | -0.2 | +0.0 | 87.0 | +2.5 | +2.5 |
| PLASTIC-Policy, own type model (scripted responses, identity cue) | library_filter_view_cue | 0 | 69.0 | +0.2 | -0.3 | -0.3 | +0.0 | 88.9 | +1.5 | +1.6 |
| PLASTIC-Policy, own type model (trained responses) | library_filter_view_trained | 0 | 89.7 | +0.7 | +0.6 | -0.2 | -0.8 | 179.1 | +0.2 | +0.2 |
| PLASTIC-Policy, own type model (trained responses, identity cue) | library_filter_view_cue_trained | 0 | 90.4 | +0.5 | +1.0 | +1.0 | +0.0 | 178.4 | +1.2 | +1.2 |
| in-context gru | streams | 0 | 55.3 | -3.3 | -2.4 | -4.6 | -2.2 | 66.3 | +1.5 | +2.4 |
| in-context transformer | streams | 0 | 51.4 | +1.6 | +2.6 | +3.4 | +0.8 | 64.5 | +4.1 | +4.1 |
| random floor | library_random | 0 | 8.1 | +0.0 | +0.0 | +0.0 | +0.0 | 17.3 | +0.0 | +0.0 |
| rl2 | blocked | 0 | 45.5 | +0.1 | +1.4 | -16.9 | -18.3 | 67.1 | +1.2 | +1.4 |
| rl2 | streams | 0 | 87.8 | +2.5 | +0.1 | -0.9 | -1.0 | 131.5 | -3.3 | -4.5 |
| rl2 | streams | 1 | 74.0 | +3.5 | +1.1 | +1.8 | +0.7 | 107.7 | +0.1 | +0.2 |
| rl2 | streams | 2 | 93.9 | -0.8 | -1.2 | +7.8 | +9.0 | 115.6 | +3.8 | +1.4 |
| rl2 | streams_cue | 0 | 83.4 | +0.4 | -0.7 | -2.6 | -1.9 | 128.0 | -0.9 | -1.1 |
| rl2 aux | streams | 0 | 62.3 | +1.2 | -0.4 | +1.9 | +2.3 | 99.1 | -0.1 | +1.0 |
| rl2 aux | streams | 1 | 67.3 | +0.3 | -0.8 | -1.3 | -0.5 | 101.2 | +1.1 | +1.3 |
| rl2 aux | streams | 2 | 65.0 | -0.1 | -0.5 | +0.8 | +1.3 | 101.6 | -0.3 | +1.2 |
| rl2 matched | aabaa | 0 | 122.2 | +0.2 | +0.2 | +5.0 | +4.8 | 151.3 | -1.2 | -1.1 |
| rl2 matched | aabaa_cue | 0 | 120.8 | +0.7 | -0.5 | -1.6 | -1.0 | 152.0 | +3.1 | +0.8 |
| rl2 matched | streams | 0 | 116.3 | -1.5 | -2.3 | +3.0 | +5.3 | 149.8 | -3.0 | +0.5 |
| rl2 matched | streams | 1 | 121.1 | -0.6 | +0.1 | +8.5 | +8.3 | 152.9 | -4.4 | -2.3 |
| rl2 matched | streams | 2 | 131.7 | -0.7 | -0.0 | +10.3 | +10.3 | 156.5 | +2.2 | -1.9 |
| rl2 matched + meliba | streams | 0 | 112.6 | +4.5 | +0.9 | +1.0 | +0.2 | 154.1 | -1.6 | -0.2 |
| rl2 matched + meliba | streams | 1 | 114.8 | +2.2 | -2.2 | -2.3 | -0.0 | 161.2 | +0.2 | +0.9 |
| rl2 matched + meliba | streams | 2 | 117.6 | +4.3 | -0.2 | +2.4 | +2.6 | 158.4 | +1.3 | +0.6 |
| rl2 matched + meliba episode-reset | streams | 0 | 99.8 | +10.8 | -2.8 | -20.7 | -18.0 | 136.0 | +13.0 | +5.3 |
| rl2 matched + meliba frozen-belief | streams | 0 | 121.9 | +2.1 | -0.8 | +13.2 | +14.0 | 151.2 | +2.5 | +2.5 |
| rl2 matched + meliba frozen-belief | streams | 1 | 136.7 | -0.9 | +3.5 | +14.3 | +10.8 | 154.5 | +3.3 | +1.2 |
| rl2 matched + meliba frozen-belief | streams | 2 | 113.0 | +0.1 | +0.3 | +19.1 | +18.8 | 148.7 | +0.9 | +3.8 |
| rl2 matched + meliba no-gru | streams | 0 | 145.5 | -0.8 | -1.5 | -0.0 | +1.5 | 168.0 | -0.9 | +0.6 |
| rl2 matched + meliba no-gru | streams | 1 | 143.2 | +0.9 | -0.5 | -0.5 | +0.0 | 169.8 | -1.3 | -0.5 |
| rl2 matched + meliba no-gru | streams | 2 | 146.6 | +0.8 | +0.3 | +0.3 | -0.0 | 164.2 | -1.6 | +0.5 |
| rl2 matched + meliba no-shaping | single | 0 | 89.9 | +7.3 | +13.8 | +11.5 | -2.3 | 131.3 | +15.4 | +17.8 |
| rl2 matched + meliba no-shaping | single | 1 | 84.3 | +7.0 | +20.9 | +24.9 | +4.0 | 132.0 | +3.7 | +12.7 |
| rl2 matched + meliba no-shaping | single | 2 | 91.0 | +7.2 | +11.2 | +16.9 | +5.7 | 124.2 | +18.6 | +21.4 |
| rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | 78.2 | +0.2 | +0.3 | -0.2 | -0.5 | 147.5 | +0.1 | +0.2 |
| rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | 72.2 | -0.0 | -0.0 | +0.1 | +0.1 | 105.1 | +1.7 | +1.2 |
| rl2 matched guided class | streams | 0 | 138.5 | +0.6 | -1.3 | +8.7 | +10.0 | 175.5 | -2.7 | -1.8 |
| rl2 matched guided class | streams | 1 | 134.7 | -0.7 | +0.5 | +5.2 | +4.8 | 162.8 | +4.8 | +3.8 |
| rl2 matched guided class | streams | 2 | 146.2 | +2.3 | -0.4 | +0.5 | +0.8 | 174.8 | -2.2 | -0.3 |
| rl2 matched guided class | streams_cue | 0 | 129.3 | +0.1 | +0.3 | +2.0 | +1.6 | 169.4 | +3.4 | -0.4 |
| rl2 matched guided class | streams_cue | 1 | 132.5 | +0.6 | -1.6 | +3.7 | +5.2 | 172.3 | -2.3 | -3.8 |
| rl2 matched guided class | streams_cue | 2 | 130.7 | +1.9 | -0.2 | -1.0 | -0.8 | 172.5 | -0.3 | +1.8 |
| rl2 matched guided class + meliba | streams | 0 | 142.0 | -1.2 | -0.3 | +0.6 | +0.9 | 183.4 | -2.3 | -0.4 |
| rl2 matched guided class + meliba | streams | 1 | 143.8 | -0.6 | +1.6 | +3.2 | +1.6 | 177.7 | +3.0 | -0.7 |
| rl2 matched guided class + meliba | streams | 2 | 137.2 | +0.8 | -1.5 | -3.2 | -1.8 | 178.7 | +5.4 | +0.0 |
| rl2 matched guided class indexed | streams_cue | 0 | 139.6 | +6.5 | +4.6 | +4.0 | -0.6 | 172.8 | +1.5 | +1.6 |
| rl2 matched guided class indexed | streams_cue | 1 | 135.3 | +5.2 | +4.3 | +4.0 | -0.3 | 170.5 | -2.4 | +0.7 |
| rl2 matched guided class indexed | streams_cue | 2 | 133.2 | +4.2 | +3.5 | +2.8 | -0.8 | 165.9 | +4.1 | +2.3 |
| rl2 matched guided class indexed encounter-reset | streams_cue | 0 | 131.2 | -0.3 | +0.1 | -0.3 | -0.3 | 168.4 | +0.9 | -0.2 |
| rl2 matched guided class indexed encounter-reset | streams_cue | 1 | 135.6 | +0.6 | +0.2 | -0.4 | -0.5 | 170.5 | +1.3 | +0.0 |
| rl2 matched guided class indexed encounter-reset | streams_cue | 2 | 137.8 | -0.4 | -0.0 | +0.2 | +0.2 | 175.2 | +0.3 | +0.0 |
| rl2 matched guided deliver_bot | streams | 0 | 153.9 | +0.1 | +0.4 | +5.2 | +4.8 | 167.2 | +4.1 | +2.1 |
| rl2 matched guided deliver_bot | streams | 1 | 148.0 | -1.8 | -1.2 | +2.5 | +3.8 | 159.1 | +0.9 | +0.6 |
| rl2 matched guided deliver_bot | streams | 2 | 146.2 | -0.1 | +1.6 | +6.7 | +5.1 | 159.0 | -0.2 | +1.5 |
| rl2 matched no-shaping | single | 0 | 80.2 | -0.0 | +0.1 | +3.7 | +3.6 | 138.8 | -1.6 | -1.9 |
| rl2 matched no-shaping fixed partner all_rounder | single | 0 | 77.9 | -0.2 | +0.0 | +0.0 | +0.0 | 149.4 | +0.5 | +0.0 |
| rl2 matched no-shaping fixed partner onion_bot | single | 0 | 74.0 | -0.0 | -0.0 | -0.1 | -0.0 | 119.9 | -1.7 | -0.2 |
| rl2 matched transformer | streams | 0 | 146.6 | +0.7 | -0.0 | -1.5 | -1.5 | 162.4 | +1.2 | +2.2 |
| rl2 matched transformer guided class | streams | 0 | 150.2 | +2.8 | +5.8 | +9.6 | +3.8 | 178.0 | +0.5 | +4.1 |
| rl2 matched transformer guided class | streams | 1 | 143.6 | +0.5 | +1.0 | +5.2 | +4.2 | 178.2 | +5.1 | +6.8 |
| rl2 matched transformer guided class | streams | 2 | 147.4 | +3.5 | +2.8 | +5.2 | +2.3 | 187.5 | +0.7 | +0.1 |
| rppo | aabaa | 0 | 94.5 | -0.5 | -1.2 | +11.0 | +12.2 | 140.9 | +2.5 | +0.4 |
| rppo | aabaa_cue | 0 | 91.5 | -0.4 | +0.5 | +7.2 | +6.8 | 136.6 | +0.8 | -2.0 |
| rppo | streams | 0 | 83.0 | +0.6 | +0.3 | +3.2 | +2.8 | 135.8 | -2.2 | -0.3 |
| rppo | streams | 1 | 98.6 | +1.4 | -0.0 | +17.5 | +17.6 | 139.5 | -0.1 | -0.1 |
| rppo | streams | 2 | 105.1 | +0.1 | -1.0 | +3.9 | +5.0 | 143.4 | +4.0 | +2.3 |
| rppo | streams_cue | 0 | 83.6 | +1.1 | -1.2 | +6.0 | +7.2 | 134.4 | -0.8 | +2.0 |
| rppo guided class | streams | 0 | 112.2 | +2.3 | +0.8 | +1.3 | +0.5 | 148.0 | +1.7 | -0.3 |
| rppo guided class | streams | 1 | 129.8 | -0.1 | +0.5 | +6.0 | +5.4 | 151.9 | +3.2 | +2.7 |
| rppo guided class | streams | 2 | 124.0 | +0.9 | +0.2 | +3.2 | +3.1 | 159.2 | +0.6 | -1.5 |
| rppo guided deliver_bot | streams | 0 | 137.5 | +0.8 | +1.2 | +9.5 | +8.3 | 158.5 | +2.7 | +0.3 |
| rppo guided deliver_bot | streams | 1 | 121.8 | +1.0 | -1.4 | +1.5 | +2.9 | 146.6 | -0.6 | +1.2 |
| rppo guided deliver_bot | streams | 2 | 124.7 | +4.9 | +2.2 | -4.9 | -7.1 | 155.7 | -3.6 | -3.1 |
| rppo no-shaping | single | 0 | 80.6 | +2.4 | +5.2 | +10.4 | +5.2 | 135.2 | +3.6 | +3.4 |
| rppo no-shaping fixed partner all_rounder | single | 0 | 77.0 | -0.0 | +0.0 | +0.2 | +0.2 | 147.7 | +0.0 | +0.0 |
| rppo no-shaping fixed partner onion_bot | single | 0 | 73.1 | +0.0 | +0.0 | +0.1 | +0.1 | 108.4 | +0.2 | +0.2 |
| told the partner (scripted response) | library_told | 0 | 65.7 | +0.0 | +0.0 | +0.0 | +0.0 | 90.2 | +0.0 | +0.0 |
| told the partner (trained response) | library_told_trained | 0 | 95.7 | +0.0 | +0.0 | +0.0 | +0.0 | 179.7 | +0.0 | +0.0 |

</details>



<details markdown="1">
<summary>Friday comparison · Coordination ring</summary>

| agent | regime | seed | held-out: first meeting | familiarity gain | return gain | carried - erased (return) | carried - erased (new partner) | seen: first meeting | familiarity gain | return gain |
|---|---|---|---|---|---|---|---|---|---|---|
| PLASTIC-Policy (scripted responses) | library_filter | 0 | 44.2 | +2.6 | +2.9 | +2.0 | -0.9 | 57.8 | -0.9 | -1.3 |
| PLASTIC-Policy (scripted responses, identity cue) | library_filter_cue | 0 | 45.1 | +0.6 | +0.2 | +0.2 | +0.0 | 58.0 | -2.7 | -2.7 |
| PLASTIC-Policy (trained responses) | library_filter_trained | 0 | 89.2 | +1.7 | +2.4 | +1.3 | -1.1 | 146.4 | +3.4 | +3.4 |
| PLASTIC-Policy (trained responses, identity cue) | library_filter_cue_trained | 0 | 90.3 | +0.6 | -0.0 | -0.0 | +0.0 | 144.1 | +5.7 | +5.7 |
| PLASTIC-Policy, own type model (scripted responses) | library_filter_view | 0 | 45.3 | +1.8 | +2.2 | +2.8 | +0.6 | 56.3 | -0.5 | +0.9 |
| PLASTIC-Policy, own type model (scripted responses, identity cue) | library_filter_view_cue | 0 | 44.8 | +2.2 | +2.7 | +2.7 | +0.0 | 58.1 | -1.2 | -1.6 |
| PLASTIC-Policy, own type model (trained responses) | library_filter_view_trained | 0 | 87.3 | +4.2 | +4.5 | +2.5 | -2.0 | 146.2 | +0.7 | +0.6 |
| PLASTIC-Policy, own type model (trained responses, identity cue) | library_filter_view_cue_trained | 0 | 89.3 | +3.2 | +2.6 | +2.6 | +0.0 | 141.9 | +7.7 | +7.7 |
| in-context gru | streams | 0 | 40.6 | +0.4 | +0.5 | +1.0 | +0.5 | 67.7 | -2.1 | +0.9 |
| in-context transformer | streams | 0 | 37.1 | -0.5 | +0.1 | -2.6 | -2.8 | 64.1 | +2.0 | +0.0 |
| random floor | library_random | 0 | 0.2 | +0.0 | +0.0 | +0.0 | +0.0 | 32.8 | +0.0 | +0.0 |
| rl2 | streams | 0 | 8.3 | +0.4 | -0.1 | +0.8 | +0.9 | 56.3 | +0.5 | -0.2 |
| rl2 | streams | 1 | 28.7 | -0.5 | -0.8 | -0.7 | +0.1 | 70.2 | -1.6 | -2.0 |
| rl2 | streams | 2 | 32.7 | -0.3 | -0.1 | +0.2 | +0.3 | 67.8 | +0.3 | +0.3 |
| rl2 | streams_cue | 0 | 3.5 | -0.3 | -0.2 | -0.9 | -0.6 | 53.0 | +2.1 | -0.4 |
| rl2 aux | streams | 0 | 1.3 | +0.1 | -0.3 | -0.3 | +0.0 | 44.1 | +1.6 | +0.1 |
| rl2 aux | streams | 1 | 3.4 | -0.8 | -0.5 | -0.2 | +0.3 | 48.3 | -0.5 | -1.6 |
| rl2 aux | streams | 2 | 16.6 | +0.9 | +1.4 | +1.6 | +0.2 | 57.4 | -1.0 | +0.0 |
| rl2 matched | aabaa | 0 | 80.5 | -0.5 | +1.5 | +1.6 | +0.1 | 129.2 | -5.3 | -2.8 |
| rl2 matched | aabaa_cue | 0 | 84.1 | +1.4 | +0.3 | +8.1 | +7.8 | 129.9 | +0.4 | +0.5 |
| rl2 matched | streams | 0 | 76.6 | +0.7 | +0.7 | +10.0 | +9.3 | 120.5 | -0.1 | -0.5 |
| rl2 matched | streams | 1 | 83.0 | -2.2 | -2.1 | +12.7 | +14.8 | 124.8 | -0.2 | -3.4 |
| rl2 matched | streams | 2 | 85.1 | -1.3 | +0.5 | +5.6 | +5.1 | 127.3 | +3.3 | +1.5 |
| rl2 matched + meliba | streams | 0 | 97.0 | -1.5 | +0.7 | +2.3 | +1.7 | 142.4 | -1.2 | -1.2 |
| rl2 matched + meliba | streams | 1 | 109.8 | +0.7 | +2.0 | +5.3 | +3.4 | 143.4 | -1.2 | +0.6 |
| rl2 matched + meliba | streams | 2 | 99.6 | +1.5 | -2.9 | -1.8 | +1.1 | 142.3 | +0.9 | -0.3 |
| rl2 matched + meliba no-shaping | single | 0 | 44.3 | -0.3 | +0.6 | +0.0 | -0.6 | 74.1 | +2.9 | +4.6 |
| rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | 1.6 | +0.0 | +0.0 | -0.2 | -0.2 | 103.6 | +1.4 | +0.7 |
| rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | 60.3 | +0.2 | +0.1 | +0.3 | +0.2 | 81.4 | +0.3 | +0.0 |
| rl2 matched guided class | streams | 0 | 111.3 | +1.3 | +0.6 | +4.0 | +3.4 | 151.9 | -0.9 | -2.4 |
| rl2 matched guided class | streams | 1 | 111.8 | -3.8 | -0.0 | +2.7 | +2.8 | 149.9 | +1.9 | -0.8 |
| rl2 matched guided class | streams | 2 | 115.1 | +2.9 | +2.0 | +7.3 | +5.3 | 150.3 | +0.4 | -0.8 |
| rl2 matched guided class | streams_cue | 0 | 106.6 | -2.0 | +1.0 | +7.6 | +6.7 | 149.5 | -0.3 | -1.2 |
| rl2 matched guided class + meliba | streams | 0 | 121.0 | +1.4 | +1.5 | -1.7 | -3.1 | 161.1 | -1.4 | -0.8 |
| rl2 matched guided class + meliba | streams | 1 | 120.6 | +0.2 | +1.6 | +3.8 | +2.2 | 161.2 | +0.4 | -1.8 |
| rl2 matched guided class + meliba | streams | 2 | 119.4 | +2.1 | +0.3 | -0.8 | -1.2 | 159.1 | +2.1 | -1.1 |
| rl2 matched guided class indexed | streams_cue | 0 | 105.4 | -1.0 | -1.9 | -1.9 | -0.0 | 151.6 | +0.5 | +1.1 |
| rl2 matched guided class indexed | streams_cue | 1 | 110.1 | -0.4 | -1.2 | -1.5 | -0.3 | 148.0 | +4.8 | +3.4 |
| rl2 matched guided class indexed | streams_cue | 2 | 110.5 | +1.3 | +1.8 | +1.5 | -0.3 | 152.6 | +2.6 | +2.0 |
| rl2 matched guided class indexed encounter-reset | streams_cue | 0 | 100.8 | -0.1 | +0.0 | -0.1 | -0.1 | 150.3 | +0.5 | +0.2 |
| rl2 matched guided deliver_bot | streams | 0 | 117.7 | -1.7 | -1.5 | +13.2 | +14.7 | 146.0 | +2.3 | +0.1 |
| rl2 matched guided deliver_bot | streams | 1 | 125.5 | +1.3 | +0.2 | +2.0 | +1.8 | 149.0 | +0.5 | -1.2 |
| rl2 matched guided deliver_bot | streams | 2 | 124.2 | +0.5 | +1.9 | +4.8 | +2.9 | 151.2 | -0.9 | -0.4 |
| rl2 matched no-shaping | single | 0 | 1.1 | +0.2 | +0.5 | +1.5 | +1.0 | 46.6 | -2.6 | -2.5 |
| rl2 matched no-shaping fixed partner all_rounder | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 70.8 | -1.1 | +0.2 |
| rl2 matched no-shaping fixed partner onion_bot | single | 0 | 55.7 | -0.1 | +0.0 | +0.0 | +0.0 | 83.8 | -0.2 | +0.0 |
| rl2 matched transformer | streams | 0 | 91.6 | -1.4 | +0.2 | +1.3 | +1.1 | 135.9 | -1.4 | -0.9 |
| rl2 matched transformer guided class | streams | 0 | 116.0 | -0.2 | +0.2 | +1.7 | +1.5 | 146.6 | +1.2 | -0.1 |
| rppo | aabaa | 0 | 76.8 | -3.0 | -1.9 | +1.7 | +3.5 | 120.0 | +0.1 | -1.9 |
| rppo | aabaa_cue | 0 | 73.0 | +0.2 | +2.0 | +8.3 | +6.3 | 122.0 | +1.4 | -0.4 |
| rppo | streams | 0 | 79.2 | +0.4 | -0.7 | +8.6 | +9.2 | 120.5 | +2.7 | +2.5 |
| rppo | streams | 1 | 64.4 | +0.1 | -0.2 | +7.4 | +7.6 | 108.2 | +1.0 | +3.1 |
| rppo | streams | 2 | 81.8 | -1.5 | -0.5 | +4.8 | +5.3 | 120.0 | -0.7 | -0.2 |
| rppo | streams_cue | 0 | 79.4 | -1.2 | -0.5 | +8.3 | +8.8 | 124.6 | -2.6 | -0.5 |
| rppo guided class | streams | 0 | 109.3 | +1.7 | +1.4 | +6.8 | +5.5 | 147.6 | +0.2 | +0.9 |
| rppo guided class | streams | 1 | 111.5 | -0.2 | -0.5 | +10.2 | +10.7 | 145.9 | +0.0 | +1.1 |
| rppo guided class | streams | 2 | 119.9 | -0.9 | -0.1 | +5.0 | +5.1 | 153.8 | +0.8 | +2.3 |
| rppo guided deliver_bot | streams | 0 | 116.5 | -1.3 | -0.1 | +9.0 | +9.1 | 144.7 | -0.4 | -0.1 |
| rppo guided deliver_bot | streams | 1 | 101.1 | +0.1 | -0.3 | +8.3 | +8.5 | 129.1 | +1.2 | +0.2 |
| rppo guided deliver_bot | streams | 2 | 125.5 | +0.4 | +0.5 | +7.8 | +7.4 | 147.8 | +1.2 | -0.2 |
| rppo no-shaping | single | 0 | 19.7 | +0.8 | +1.0 | +8.7 | +7.7 | 51.3 | +6.1 | +5.8 |
| rppo no-shaping fixed partner all_rounder | single | 0 | 0.8 | -0.2 | -0.1 | +0.2 | +0.3 | 87.5 | -2.2 | -0.6 |
| rppo no-shaping fixed partner onion_bot | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 0.0 | +0.0 | +0.0 |
| told the partner (scripted response) | library_told | 0 | 47.7 | +0.0 | +0.0 | +0.0 | +0.0 | 57.2 | +0.0 | +0.0 |
| told the partner (trained response) | library_told_trained | 0 | 100.5 | +0.0 | +0.0 | +0.0 | +0.0 | 151.2 | +0.0 | +0.0 |

</details>



<details markdown="1">
<summary>Friday comparison · Counter circuit</summary>

| agent | regime | seed | held-out: first meeting | familiarity gain | return gain | carried - erased (return) | carried - erased (new partner) | seen: first meeting | familiarity gain | return gain |
|---|---|---|---|---|---|---|---|---|---|---|
| PLASTIC-Policy (scripted responses) | library_filter | 0 | 40.4 | -0.6 | -0.5 | -0.2 | +0.3 | 65.9 | +0.5 | +0.5 |
| PLASTIC-Policy (scripted responses, identity cue) | library_filter_cue | 0 | 40.1 | +0.1 | +0.0 | +0.0 | +0.0 | 65.5 | +0.9 | +0.9 |
| PLASTIC-Policy (trained responses) | library_filter_trained | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 39.9 | +0.2 | +0.2 |
| PLASTIC-Policy (trained responses, identity cue) | library_filter_cue_trained | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 40.1 | +0.0 | +0.0 |
| PLASTIC-Policy, own type model (scripted responses) | library_filter_view | 0 | 40.6 | -0.4 | +0.1 | +0.8 | +0.7 | 67.3 | -0.7 | -1.2 |
| PLASTIC-Policy, own type model (scripted responses, identity cue) | library_filter_view_cue | 0 | 40.0 | +0.4 | +0.4 | +0.4 | +0.0 | 67.0 | -0.7 | -0.9 |
| PLASTIC-Policy, own type model (trained responses) | library_filter_view_trained | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 39.5 | +0.5 | +0.5 |
| PLASTIC-Policy, own type model (trained responses, identity cue) | library_filter_view_cue_trained | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 39.8 | +0.3 | +0.3 |
| in-context gru | streams | 0 | 40.2 | +1.1 | +0.5 | +0.2 | -0.3 | 65.4 | +0.8 | -0.1 |
| in-context transformer | streams | 0 | 39.8 | -0.3 | -1.1 | -0.5 | +0.6 | 62.8 | +0.4 | +1.6 |
| random floor | library_random | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 20.9 | +0.0 | +0.0 |
| rl2 | streams | 0 | 0.0 | +0.0 | +0.1 | +0.1 | +0.0 | 28.2 | +0.3 | +0.3 |
| rl2 | streams | 1 | 0.0 | +0.0 | +0.0 | -0.0 | -0.0 | 30.2 | -0.8 | -0.2 |
| rl2 | streams | 2 | 0.0 | +0.0 | -0.0 | +0.0 | +0.0 | 28.5 | +0.6 | +0.2 |
| rl2 | streams_cue | 0 | 0.2 | -0.0 | +0.1 | +0.2 | +0.0 | 30.3 | -0.1 | -0.5 |
| rl2 aux | streams | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 28.0 | +0.5 | +1.2 |
| rl2 aux | streams | 1 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 27.0 | +1.0 | +0.9 |
| rl2 aux | streams | 2 | 0.1 | +0.0 | +0.0 | +0.0 | +0.0 | 28.4 | +0.3 | +0.2 |
| rl2 matched | aabaa | 0 | 92.3 | -0.6 | -1.4 | +7.8 | +9.1 | 109.8 | -3.0 | -1.6 |
| rl2 matched | aabaa_cue | 0 | 93.9 | -1.0 | -0.5 | +2.0 | +2.5 | 113.1 | -0.5 | +0.3 |
| rl2 matched | streams | 0 | 94.3 | +0.6 | +1.0 | +7.4 | +6.3 | 105.9 | -0.5 | -0.9 |
| rl2 matched | streams | 1 | 49.7 | -0.4 | +0.2 | +4.3 | +4.1 | 64.6 | +0.9 | +0.2 |
| rl2 matched | streams | 2 | 71.0 | -1.4 | -0.8 | +2.9 | +3.7 | 81.1 | -0.9 | +0.2 |
| rl2 matched + meliba | streams | 0 | 62.0 | -0.3 | -0.3 | +1.7 | +2.0 | 71.3 | +0.0 | -1.4 |
| rl2 matched + meliba | streams | 1 | 59.2 | -1.0 | +0.8 | +2.1 | +1.3 | 71.4 | +1.0 | -0.4 |
| rl2 matched + meliba | streams | 2 | 24.9 | +0.2 | -0.3 | +2.2 | +2.5 | 48.0 | +1.1 | -1.0 |
| rl2 matched + meliba (pinned stack) | streams | 0 | 57.2 | +0.2 | +0.8 | +1.7 | +0.9 | 70.1 | +0.9 | +1.2 |
| rl2 matched + meliba no-shaping | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 28.0 | +2.3 | +3.0 |
| rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 43.3 | -0.2 | +0.4 |
| rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 1.8 | +0.0 | -0.1 |
| rl2 matched guided class | streams | 0 | 96.0 | -0.1 | -0.1 | +0.8 | +0.9 | 116.9 | -1.2 | +0.0 |
| rl2 matched guided class | streams | 1 | 95.2 | -0.5 | +0.0 | -0.5 | -0.5 | 114.1 | -1.4 | -0.2 |
| rl2 matched guided class | streams | 2 | 95.0 | +0.9 | +0.2 | -0.7 | -0.9 | 115.3 | +0.7 | +0.5 |
| rl2 matched guided class | streams_cue | 0 | 94.0 | +1.2 | -0.4 | +1.6 | +2.0 | 117.0 | -0.7 | -0.2 |
| rl2 matched guided class + meliba | streams | 0 | 100.4 | +0.8 | -0.3 | -1.9 | -1.7 | 120.4 | -1.3 | -1.9 |
| rl2 matched guided class + meliba | streams | 1 | 101.9 | +0.4 | +0.4 | +1.1 | +0.8 | 120.2 | -0.7 | -0.6 |
| rl2 matched guided class + meliba | streams | 2 | 102.0 | -0.8 | -0.1 | +0.8 | +0.9 | 119.5 | +0.6 | +0.2 |
| rl2 matched guided class indexed | streams_cue | 0 | 94.5 | -0.9 | -0.2 | +0.1 | +0.3 | 115.6 | +0.3 | +0.4 |
| rl2 matched guided class indexed | streams_cue | 1 | 95.7 | +0.1 | -0.6 | -1.0 | -0.4 | 116.5 | +0.4 | +0.9 |
| rl2 matched guided class indexed | streams_cue | 2 | 96.0 | -0.8 | -0.9 | -1.0 | -0.1 | 114.8 | -0.7 | +0.5 |
| rl2 matched guided class indexed encounter-reset | streams_cue | 0 | 93.5 | -0.0 | -0.0 | -0.0 | +0.0 | 111.6 | -0.2 | +0.0 |
| rl2 matched guided loner | streams | 0 | 97.4 | -0.5 | +0.4 | +1.8 | +1.4 | 116.1 | +1.1 | +0.3 |
| rl2 matched guided loner | streams | 1 | 93.0 | +0.3 | +0.5 | +1.6 | +1.2 | 115.5 | +0.9 | -0.3 |
| rl2 matched guided loner | streams | 2 | 93.4 | -1.5 | -0.1 | +0.2 | +0.4 | 112.6 | +1.4 | +0.5 |
| rl2 matched no-shaping | single | 0 | 0.1 | +0.0 | -0.1 | +0.0 | +0.1 | 24.8 | +4.1 | +4.9 |
| rl2 matched no-shaping fixed partner all_rounder | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 32.4 | -0.7 | -0.2 |
| rl2 matched no-shaping fixed partner onion_bot | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 4.1 | +0.0 | +0.0 |
| rl2 matched transformer | streams | 0 | 55.2 | -0.0 | +1.3 | +1.5 | +0.2 | 69.8 | -1.7 | -0.6 |
| rl2 matched transformer guided class | streams | 0 | 80.2 | +1.4 | +1.2 | -2.8 | -4.0 | 105.3 | -2.0 | +3.0 |
| rppo | aabaa | 0 | 51.5 | +0.1 | +0.3 | -0.2 | -0.5 | 66.7 | +0.4 | -0.5 |
| rppo | aabaa_cue | 0 | 53.8 | -0.2 | -0.8 | +3.5 | +4.3 | 65.9 | -0.5 | -0.6 |
| rppo | streams | 0 | 51.9 | +0.2 | -1.5 | +2.3 | +3.8 | 64.8 | +1.2 | -1.2 |
| rppo | streams | 1 | 44.1 | +2.1 | +1.4 | -0.9 | -2.2 | 62.7 | +2.0 | +0.6 |
| rppo | streams | 2 | 50.7 | -0.0 | -0.7 | +0.7 | +1.4 | 64.9 | -0.8 | -0.4 |
| rppo | streams_cue | 0 | 54.3 | +2.7 | +2.1 | +3.1 | +1.0 | 67.3 | -0.1 | -0.1 |
| rppo guided class | streams | 0 | 95.0 | -1.0 | -0.1 | +0.6 | +0.7 | 113.2 | +0.8 | +0.9 |
| rppo guided class | streams | 1 | 92.8 | +0.6 | -0.1 | +1.6 | +1.7 | 113.2 | -0.6 | +0.3 |
| rppo guided class | streams | 2 | 97.2 | -0.0 | +0.3 | +0.1 | -0.2 | 115.5 | -0.7 | +0.2 |
| rppo guided loner | streams | 0 | 92.2 | +0.2 | +0.1 | -0.6 | -0.7 | 112.4 | +0.5 | -0.4 |
| rppo guided loner | streams | 1 | 92.9 | +0.9 | +0.9 | +3.2 | +2.2 | 113.8 | +0.8 | -0.2 |
| rppo guided loner | streams | 2 | 95.8 | +0.7 | +0.4 | -0.0 | -0.4 | 112.7 | +1.9 | +0.3 |
| rppo no-shaping | single | 0 | 0.0 | +0.0 | -0.0 | +0.0 | +0.0 | 22.3 | +4.9 | +3.9 |
| rppo no-shaping fixed partner all_rounder | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 37.3 | -0.2 | +0.2 |
| rppo no-shaping fixed partner onion_bot | single | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 1.4 | +0.2 | +0.0 |
| told the partner (scripted response) | library_told | 0 | 41.1 | +0.0 | +0.0 | +0.0 | +0.0 | 66.0 | +0.0 | +0.0 |
| told the partner (trained response) | library_told_trained | 0 | 0.0 | +0.0 | +0.0 | +0.0 | +0.0 | 40.1 | +0.0 | +0.0 |

</details>



<details markdown="1">
<summary>Interrupted shifts · Whole episode</summary>

| layout | agent | regime | seed | set | first-meeting score | A A B A carried: episodes 1 to 4 | B fresh | B matched | switch drop vs fresh B [95%] | switch drop vs matched B [95%] | face-value drop, B minus A [95%] | return gain (G) [95%] | adaptation carried - erased at episodes 2 / 5 / 9 [95%] | erased spread |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| asymm_advantages | rl2 | streams | 0 | heldout | 105.7 | 113.2 106.0 135.2 106.0 | 136.9 | 134.2 | -1.7 [-4.3, +1.1] | +1.0 [-0.3, +2.5] | +29.2 [+23.5, +34.7] | +0.3 [-0.2, +0.9] | -3.5 [-6.3, -1.0] / +0.4 [-1.5, +2.5] / -1.0 [-2.2, +0.2] | 3.5 |
| asymm_advantages | rl2 | streams | 0 | seen | 135.6 | 139.4 140.2 123.1 136.1 | 124.5 | 122.8 | -1.4 [-2.9, +0.2] | +0.3 [-0.9, +1.6] | -17.0 [-22.9, -11.0] | +0.5 [-0.5, +1.6] | -5.3 [-8.2, -2.7] / +1.1 [-2.5, +4.7] / -0.9 [-3.8, +1.9] | 3.0 |
| asymm_advantages | rl2 matched + meliba | streams | 0 | heldout | 158.9 | 161.5 166.6 152.6 160.6 | 152.5 | 151.7 | +0.1 [-2.6, +2.8] | +0.9 [-2.3, +4.0] | -14.0 [-18.4, -9.5] | +1.7 [-0.9, +5.1] | +10.0 [+7.1, +13.0] / +8.3 [+6.2, +10.5] / +9.8 [+7.9, +12.0] | 2.7 |
| asymm_advantages | rl2 matched + meliba | streams | 0 | seen | 154.5 | 156.6 156.9 143.4 154.5 | 142.0 | 140.8 | +1.4 [-1.4, +4.1] | +2.6 [-0.1, +5.3] | -13.6 [-17.8, -9.3] | +0.1 [-2.7, +2.9] | -0.2 [-3.4, +3.2] / -0.5 [-3.5, +2.4] / +0.4 [-3.0, +3.6] | 2.8 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 0 | heldout | 130.1 | 135.2 145.5 136.7 145.6 | 143.4 | 136.5 | -6.7 [-10.6, -2.8] | +0.2 [-3.1, +3.0] | -8.8 [-13.6, -4.2] | +15.5 [+12.1, +20.2] | +8.8 [+6.1, +11.7] / +14.4 [+12.0, +16.8] / +11.6 [+8.2, +14.8] | 1.4 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 0 | seen | 136.6 | 144.8 143.8 132.0 146.2 | 133.0 | 118.6 | -0.9 [-5.4, +3.4] | +13.4 [+8.8, +18.1] | -11.8 [-17.0, -6.7] | +9.7 [+3.5, +14.9] | -0.1 [-3.6, +3.4] / +0.5 [-2.8, +4.3] / +0.4 [-3.8, +4.8] | 4.7 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 1 | heldout | 136.5 | 145.0 146.0 140.7 143.5 | 151.8 | 144.9 | -11.1 [-14.3, -7.8] | -4.2 [-7.0, -1.4] | -5.4 [-10.0, -0.2] | +7.0 [+5.7, +8.4] | +1.1 [-0.3, +2.4] / +0.8 [-0.1, +1.6] / +0.1 [-1.2, +1.5] | 2.1 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 1 | seen | 144.3 | 152.3 146.7 136.3 145.8 | 141.2 | 131.6 | -4.9 [-8.2, -1.8] | +4.8 [+2.0, +7.5] | -10.4 [-15.9, -5.0] | +1.5 [-2.6, +5.5] | -0.8 [-2.7, +1.2] / +0.2 [-2.6, +3.0] / -1.6 [-5.2, +1.8] | 3.0 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 2 | heldout | 139.2 | 148.2 148.0 139.1 144.6 | 147.4 | 144.6 | -8.3 [-11.3, -5.2] | -5.5 [-8.6, -2.2] | -8.9 [-12.6, -5.2] | +5.5 [+3.5, +7.7] | -0.4 [-1.4, +0.7] / +0.3 [-0.5, +1.2] / -0.5 [-1.7, +0.8] | 1.2 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 2 | seen | 144.4 | 146.1 147.7 135.6 148.6 | 136.0 | 133.0 | -0.5 [-2.7, +1.7] | +2.6 [-0.6, +5.7] | -12.1 [-16.3, -8.0] | +4.2 [+0.6, +8.5] | -0.5 [-3.6, +2.4] / +2.0 [-1.6, +6.2] / +3.4 [-0.1, +7.1] | 4.0 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | heldout | 138.6 | 140.5 140.3 134.6 137.4 | 134.2 | 134.6 | +0.4 [-2.0, +3.3] | -0.0 [-3.3, +3.0] | -5.7 [-11.3, -0.2] | -1.2 [-3.5, +0.3] | +1.4 [-1.0, +4.9] / +0.1 [-1.3, +1.5] / +0.1 [-1.1, +1.4] | 1.5 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | seen | 134.7 | 134.0 135.1 133.4 136.8 | 132.1 | 131.8 | +1.3 [-1.4, +3.9] | +1.6 [-1.4, +4.7] | -1.6 [-10.4, +6.3] | +2.1 [-1.2, +5.6] | +2.6 [-2.8, +8.0] / -1.6 [-5.5, +2.0] / +1.2 [-3.8, +6.3] | 6.7 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | heldout | 147.5 | 147.7 148.5 146.8 147.4 | 147.1 | 146.5 | -0.3 [-1.8, +1.1] | +0.3 [-0.3, +0.8] | -1.7 [-5.3, +2.0] | -0.2 [-0.4, +0.0] | +0.0 [-0.3, +0.4] / -0.0 [-0.4, +0.3] / +0.1 [-0.5, +0.6] | 0.7 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | seen | 148.8 | 149.4 147.7 135.7 149.1 | 136.1 | 135.5 | -0.4 [-1.4, +0.5] | +0.2 [-0.6, +1.2] | -12.0 [-16.3, -7.7] | +0.4 [+0.0, +1.1] | +1.6 [+0.2, +3.1] / +3.4 [+1.5, +5.5] / +3.5 [+2.0, +5.3] | 4.1 |
| asymm_advantages | rl2 matched guided class + meliba | streams | 0 | heldout | 283.7 | 281.8 284.1 274.6 283.4 | 275.0 | 274.4 | -0.4 [-2.6, +2.0] | +0.2 [-1.9, +2.6] | -9.5 [-12.7, -6.1] | -0.3 [-1.0, +0.3] | +1.5 [+0.1, +2.8] / +1.4 [+0.0, +2.7] / +1.7 [+0.8, +2.7] | 1.1 |
| asymm_advantages | rl2 matched guided class + meliba | streams | 0 | seen | 274.8 | 273.7 273.7 262.4 274.8 | 265.0 | 264.5 | -2.6 [-5.5, +0.2] | -2.0 [-4.8, +0.8] | -11.2 [-15.1, -7.5] | +0.0 [-1.7, +1.9] | +2.3 [-1.0, +6.2] / -1.2 [-4.2, +2.0] / -0.7 [-3.8, +2.4] | 2.5 |
| asymm_advantages | rl2 matched no-shaping | single | 0 | heldout | 129.3 | 123.9 117.5 137.8 127.1 | 130.2 | 137.0 | +7.6 [+2.8, +12.1] | +0.7 [-2.2, +3.9] | +20.3 [+14.5, +26.2] | -2.2 [-4.5, -0.0] | -6.6 [-10.0, -3.5] / +3.6 [+1.8, +5.5] / +6.7 [+3.5, +11.0] | 3.3 |
| asymm_advantages | rl2 matched no-shaping | single | 0 | seen | 136.6 | 131.6 128.6 129.7 137.9 | 122.3 | 125.6 | +7.3 [+1.8, +13.1] | +4.1 [+1.6, +6.7] | +1.1 [-5.7, +7.5] | +1.3 [-0.7, +3.6] | -2.0 [-6.1, +1.9] / +9.0 [+3.8, +13.8] / +4.6 [+0.0, +9.5] | 5.8 |
| asymm_advantages | rl2 matched no-shaping fixed partner all_rounder | single | 0 | heldout | 134.8 | 135.2 135.0 135.5 134.7 | 135.7 | 136.4 | -0.2 [-3.3, +2.8] | -0.9 [-3.5, +1.7] | +0.5 [-5.7, +7.0] | -0.1 [-0.5, +0.3] | -1.9 [-3.9, +0.3] / -0.2 [-1.9, +1.4] / +2.3 [-2.1, +9.5] | 5.5 |
| asymm_advantages | rl2 matched no-shaping fixed partner all_rounder | single | 0 | seen | 132.9 | 135.6 135.3 131.9 133.1 | 131.5 | 133.8 | +0.4 [-3.0, +3.8] | -1.9 [-4.0, +0.2] | -3.4 [-10.1, +3.4] | +0.2 [-1.6, +2.2] | +2.7 [-0.8, +6.1] / +1.7 [-3.1, +6.2] / +2.4 [-2.0, +7.1] | 4.6 |
| asymm_advantages | rl2 matched no-shaping fixed partner onion_bot | single | 0 | heldout | 147.6 | 148.0 147.8 114.1 147.6 | 113.0 | 114.6 | +1.0 [-0.5, +2.6] | -0.5 [-1.3, +0.3] | -33.8 [-37.9, -29.5] | +0.0 [+0.0, +0.0] | +0.1 [-0.1, +0.3] / -0.0 [-0.3, +0.2] / +0.3 [+0.0, +0.7] | 0.8 |
| asymm_advantages | rl2 matched no-shaping fixed partner onion_bot | single | 0 | seen | 106.1 | 111.3 107.3 116.7 106.6 | 115.7 | 116.7 | +1.0 [-0.9, +2.9] | +0.0 [-1.4, +1.6] | +9.5 [+3.1, +15.6] | +0.5 [-0.1, +1.2] | -0.2 [-2.0, +1.3] / +0.0 [-2.2, +2.0] / +0.3 [-1.5, +2.3] | 4.6 |
| asymm_advantages | rppo | streams | 0 | heldout | 127.8 | 127.1 128.3 140.4 128.0 | 144.2 | 141.3 | -3.8 [-7.8, +0.4] | -0.9 [-3.2, +1.6] | +12.1 [+7.7, +16.3] | +0.2 [-0.2, +0.6] | -2.2 [-4.0, -0.2] / +1.2 [-1.0, +3.3] / -0.4 [-2.5, +1.8] | 1.5 |
| asymm_advantages | rppo | streams | 0 | seen | 141.2 | 147.0 144.5 128.6 140.8 | 132.3 | 128.6 | -3.7 [-8.7, +1.2] | +0.0 [-2.5, +2.5] | -15.9 [-21.6, -10.2] | -0.5 [-1.5, +0.6] | -1.9 [-5.5, +1.8] / -0.5 [-5.1, +4.1] / -3.0 [-8.0, +2.0] | 4.4 |
| asymm_advantages | rppo no-shaping | single | 0 | heldout | 123.7 | 115.3 113.8 134.0 122.5 | 130.1 | 132.5 | +3.9 [-0.6, +8.3] | +1.6 [-1.1, +4.0] | +20.3 [+13.7, +27.8] | -1.2 [-2.5, +0.2] | -0.9 [-3.2, +1.2] / +9.2 [+6.1, +12.0] / +6.2 [+0.1, +10.7] | 2.2 |
| asymm_advantages | rppo no-shaping | single | 0 | seen | 129.0 | 136.2 132.7 127.3 129.6 | 124.3 | 127.7 | +3.0 [-1.3, +7.6] | -0.3 [-3.2, +2.5] | -5.4 [-11.2, +0.4] | +0.6 [-1.5, +2.9] | +2.7 [-3.3, +8.6] / +5.2 [-1.0, +11.2] / -4.5 [-10.4, +1.5] | 5.6 |
| asymm_advantages | rppo no-shaping fixed partner all_rounder | single | 0 | heldout | 135.5 | 137.8 139.1 135.7 135.5 | 132.8 | 136.1 | +3.0 [+0.6, +5.3] | -0.4 [-3.1, +2.6] | -3.4 [-9.0, +2.4] | -0.0 [-0.8, +0.8] | +1.3 [-0.3, +2.9] / +0.0 [-1.9, +2.1] / +0.8 [-1.1, +2.5] | 2.3 |
| asymm_advantages | rppo no-shaping fixed partner all_rounder | single | 0 | seen | 133.4 | 129.4 132.7 131.2 131.2 | 130.2 | 131.7 | +1.0 [-3.0, +4.8] | -0.5 [-2.8, +1.6] | -1.5 [-8.7, +6.6] | -2.2 [-4.2, -0.5] | +0.9 [-4.5, +5.9] / +3.6 [-3.0, +10.0] / +3.2 [-0.0, +6.3] | 7.3 |
| asymm_advantages | rppo no-shaping fixed partner onion_bot | single | 0 | heldout | 147.8 | 148.7 149.0 127.2 147.8 | 127.2 | 127.8 | +0.0 [-2.0, +2.1] | -0.5 [-1.3, +0.1] | -21.7 [-27.5, -15.5] | +0.0 [+0.0, +0.0] | +0.0 [-0.1, +0.2] / +0.0 [-0.5, +0.5] / +0.2 [-0.2, +0.5] | 0.7 |
| asymm_advantages | rppo no-shaping fixed partner onion_bot | single | 0 | seen | 132.4 | 132.5 130.8 122.9 132.4 | 124.8 | 123.2 | -1.9 [-4.1, -0.2] | -0.3 [-1.2, +0.4] | -7.9 [-15.1, -0.9] | +0.0 [+0.0, +0.0] | +2.3 [+0.6, +4.1] / +3.2 [+0.7, +5.7] / +0.4 [-1.4, +2.1] | 6.1 |
| coord_ring | rl2 | streams | 0 | heldout | 8.3 | 9.5 10.3 58.3 8.2 | 58.2 | 55.9 | +0.2 [-2.0, +2.3] | +2.4 [-0.0, +4.8] | +48.0 [+46.0, +50.1] | -0.1 [-0.9, +0.7] | -0.7 [-1.9, +0.4] / +0.5 [-0.7, +1.6] / -0.0 [-1.2, +1.2] | 0.5 |
| coord_ring | rl2 | streams | 0 | seen | 56.3 | 58.4 56.1 39.6 56.2 | 43.9 | 40.6 | -4.3 [-7.8, -1.0] | -1.0 [-4.6, +2.3] | -16.5 [-19.5, -13.5] | -0.2 [-2.7, +2.1] | +2.1 [-0.9, +5.3] / +1.2 [-1.5, +4.0] / -0.4 [-3.6, +2.5] | 1.9 |
| coord_ring | rl2 matched + meliba no-shaping | single | 0 | heldout | 44.3 | 45.8 45.5 60.5 44.9 | 65.9 | 62.6 | -5.5 [-7.0, -4.0] | -2.2 [-3.8, -0.5] | +15.0 [+13.9, +16.2] | +0.6 [-0.2, +1.4] | +0.0 [-0.8, +0.9] / +0.1 [-0.7, +0.9] / +1.2 [+0.0, +2.4] | 0.8 |
| coord_ring | rl2 matched + meliba no-shaping | single | 0 | seen | 74.1 | 77.5 78.7 67.8 78.8 | 69.2 | 65.9 | -1.4 [-3.3, +0.5] | +2.0 [-0.3, +4.3] | -10.9 [-12.8, -9.0] | +4.6 [+2.3, +6.9] | +0.8 [-0.9, +2.7] / +1.2 [-0.5, +2.9] / +0.7 [-1.3, +2.7] | 0.9 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | heldout | 1.6 | 2.2 2.1 104.0 1.7 | 105.3 | 103.9 | -1.3 [-3.3, +0.7] | +0.1 [-1.1, +1.3] | +101.8 [+100.4, +103.1] | +0.0 [-0.3, +0.4] | +0.1 [-0.5, +0.8] / +0.0 [-0.5, +0.5] / +0.0 [-0.6, +0.6] | 0.5 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | seen | 103.6 | 103.9 102.3 77.2 104.3 | 76.8 | 75.0 | +0.4 [-1.6, +2.3] | +2.2 [+0.7, +3.8] | -25.1 [-28.0, -22.0] | +0.7 [-0.3, +1.6] | -1.2 [-3.9, +1.4] / -0.5 [-2.4, +1.6] / +0.2 [-1.6, +2.0] | 1.7 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | heldout | 60.3 | 59.5 59.6 72.1 60.4 | 72.2 | 72.0 | -0.1 [-1.6, +1.4] | +0.2 [-0.5, +0.9] | +12.5 [+11.0, +14.0] | +0.1 [+0.0, +0.3] | -0.2 [-0.7, +0.4] / -0.1 [-0.6, +0.4] / -0.5 [-1.1, +0.1] | 0.5 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | seen | 81.4 | 83.0 83.1 86.6 81.4 | 86.6 | 86.6 | +0.1 [-1.2, +1.4] | +0.1 [-0.5, +0.6] | +3.5 [+1.2, +5.9] | +0.0 [-0.2, +0.2] | -0.5 [-3.0, +1.7] / +3.0 [+0.9, +5.2] / -1.6 [-4.1, +0.9] | 1.5 |
| coord_ring | rl2 matched guided class + meliba | streams | 0 | heldout | 121.0 | 122.2 123.7 159.1 122.4 | 156.0 | 162.7 | +3.1 [-0.8, +6.8] | -3.6 [-6.8, -0.2] | +35.5 [+31.1, +39.8] | +1.5 [-1.2, +4.1] | +2.4 [-0.5, +5.3] / +1.2 [-2.3, +4.7] / +1.5 [-1.9, +4.7] | 2.6 |
| coord_ring | rl2 matched guided class + meliba | streams | 0 | seen | 161.1 | 157.1 162.6 159.1 160.3 | 157.2 | 161.2 | +1.9 [-2.9, +6.7] | -2.2 [-5.9, +1.6] | -3.5 [-8.0, +0.8] | -0.8 [-3.5, +2.0] | +0.9 [-2.0, +3.9] / +3.9 [+0.7, +7.1] / +1.6 [-1.2, +4.4] | 4.6 |
| coord_ring | rl2 matched no-shaping | single | 0 | heldout | 1.1 | 0.3 0.8 43.1 1.6 | 40.2 | 40.2 | +2.8 [+1.0, +4.5] | +2.9 [+1.7, +4.0] | +42.3 [+40.9, +43.7] | +0.5 [-0.0, +1.0] | +0.3 [-0.2, +0.8] / +1.6 [+0.8, +2.5] / +1.7 [+1.1, +2.2] | 0.4 |
| coord_ring | rl2 matched no-shaping | single | 0 | seen | 46.6 | 42.0 39.1 25.9 44.1 | 24.6 | 25.5 | +1.2 [-0.5, +3.0] | +0.3 [-1.5, +2.2] | -13.2 [-15.2, -11.4] | -2.5 [-4.7, -0.3] | -1.2 [-3.4, +1.1] / +4.2 [+2.0, +6.4] / +1.2 [-1.2, +3.8] | 1.9 |
| coord_ring | rl2 matched no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 66.1 0.0 | 67.1 | 65.9 | -1.0 [-2.5, +0.5] | +0.2 [-1.1, +1.6] | +66.1 [+64.8, +67.4] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| coord_ring | rl2 matched no-shaping fixed partner all_rounder | single | 0 | seen | 70.8 | 70.9 71.9 42.8 70.9 | 43.5 | 42.5 | -0.7 [-2.4, +0.9] | +0.3 [-1.3, +2.0] | -29.1 [-31.6, -26.6] | +0.2 [-0.6, +1.0] | +1.3 [-0.2, +2.9] / -0.7 [-2.3, +0.9] / -0.6 [-1.4, +0.2] | 2.2 |
| coord_ring | rl2 matched no-shaping fixed partner onion_bot | single | 0 | heldout | 55.7 | 55.8 55.5 73.0 55.7 | 73.6 | 73.0 | -0.6 [-1.5, +0.0] | +0.0 [-0.7, +0.8] | +17.5 [+15.4, +19.3] | +0.0 [+0.0, +0.0] | +0.0 [-0.2, +0.3] / +0.0 [-0.1, +0.3] / +0.0 [-0.1, +0.1] | 0.7 |
| coord_ring | rl2 matched no-shaping fixed partner onion_bot | single | 0 | seen | 83.8 | 84.5 86.0 81.6 83.8 | 82.2 | 81.6 | -0.5 [-1.2, -0.1] | +0.1 [-0.6, +0.7] | -4.4 [-6.2, -2.6] | +0.0 [+0.0, +0.0] | +0.2 [-0.5, +1.1] / -0.2 [-0.5, +0.0] / -0.5 [-1.2, -0.1] | 1.7 |
| coord_ring | rppo | streams | 0 | heldout | 79.2 | 72.0 80.5 120.5 78.6 | 109.9 | 120.1 | +10.6 [+6.1, +15.0] | +0.3 [-2.0, +2.7] | +40.0 [+36.9, +43.1] | -0.7 [-2.6, +1.2] | +7.1 [+3.5, +10.3] / +6.5 [+4.1, +9.0] / +12.7 [+9.5, +15.9] | 1.7 |
| coord_ring | rppo | streams | 0 | seen | 120.5 | 116.7 120.6 116.8 123.0 | 107.0 | 118.1 | +9.8 [+5.6, +13.8] | -1.3 [-5.4, +2.7] | -3.8 [-9.3, +1.4] | +2.5 [-0.9, +6.3] | +2.8 [-1.2, +6.9] / +6.2 [+1.4, +10.9] / +9.1 [+4.3, +13.9] | 2.7 |
| coord_ring | rppo no-shaping | single | 0 | heldout | 19.7 | 12.4 18.5 48.7 20.7 | 47.5 | 50.8 | +1.2 [-1.7, +3.9] | -2.1 [-4.0, -0.3] | +30.1 [+28.2, +32.2] | +1.0 [-0.5, +2.5] | +7.2 [+5.3, +8.9] / +8.3 [+6.6, +9.8] / +8.2 [+6.2, +10.3] | 1.6 |
| coord_ring | rppo no-shaping | single | 0 | seen | 51.3 | 51.0 58.2 38.0 57.1 | 35.3 | 37.1 | +2.7 [-1.7, +7.2] | +0.9 [-1.8, +4.0] | -20.2 [-23.5, -16.7] | +5.8 [+2.9, +8.6] | +8.8 [+6.2, +11.3] / +6.7 [+3.5, +10.3] / +6.9 [+4.4, +9.4] | 2.4 |
| coord_ring | rppo no-shaping fixed partner all_rounder | single | 0 | heldout | 0.8 | 0.9 1.3 86.5 0.8 | 87.8 | 86.7 | -1.3 [-3.6, +0.7] | -0.1 [-1.4, +1.3] | +85.2 [+83.2, +87.2] | -0.1 [-0.5, +0.2] | +0.1 [-0.2, +0.5] / +0.0 [-0.2, +0.3] / +0.1 [-0.2, +0.4] | 0.4 |
| coord_ring | rppo no-shaping fixed partner all_rounder | single | 0 | seen | 87.5 | 87.3 85.9 62.5 86.9 | 62.0 | 62.7 | +0.5 [-1.2, +2.2] | -0.2 [-1.8, +1.3] | -23.4 [-26.5, -20.2] | -0.6 [-2.0, +0.7] | +0.5 [-2.1, +3.3] / +0.1 [-1.6, +1.8] / -1.1 [-3.4, +1.2] | 2.0 |
| coord_ring | rppo no-shaping fixed partner onion_bot | single | 0 | heldout | 0.0 | 0.0 0.0 0.0 0.0 | 0.0 | 0.0 | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| coord_ring | rppo no-shaping fixed partner onion_bot | single | 0 | seen | 0.0 | 0.1 0.0 0.0 0.0 | 0.0 | 0.0 | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / -0.2 [-0.9, +0.0] / +0.0 [+0.0, +0.0] | 0.3 |
| counter_circuit | rl2 | streams | 0 | heldout | 0.0 | 0.0 0.0 29.6 0.1 | 29.5 | 29.3 | +0.1 [-0.9, +1.3] | +0.3 [-0.3, +1.0] | +29.6 [+29.0, +30.3] | +0.1 [+0.0, +0.2] | +0.1 [+0.0, +0.3] / +0.0 [+0.0, +0.1] / -0.0 [-0.3, +0.1] | 0.1 |
| counter_circuit | rl2 | streams | 0 | seen | 28.2 | 28.4 29.4 17.1 28.5 | 16.9 | 17.0 | +0.2 [-0.5, +1.0] | +0.2 [-0.5, +0.8] | -12.3 [-13.6, -11.0] | +0.3 [-0.9, +1.6] | -0.4 [-1.7, +0.9] / -0.2 [-1.6, +1.1] / -0.2 [-1.6, +1.1] | 0.6 |
| counter_circuit | rl2 matched + meliba no-shaping | single | 0 | heldout | 0.0 | 0.0 0.0 27.2 0.0 | 30.2 | 27.9 | -3.0 [-4.2, -1.8] | -0.7 [-1.5, +0.2] | +27.2 [+26.4, +28.0] | +0.0 [+0.0, +0.0] | +0.0 [-0.1, +0.1] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched + meliba no-shaping | single | 0 | seen | 28.0 | 31.1 31.6 16.6 30.9 | 17.0 | 15.4 | -0.3 [-1.0, +0.4] | +1.2 [+0.3, +2.2] | -15.0 [-16.2, -13.7] | +3.0 [+1.3, +4.7] | +1.4 [-0.2, +3.0] / +2.0 [+0.6, +3.4] / +0.5 [-0.9, +2.1] | 1.0 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 42.1 0.0 | 42.0 | 42.4 | +0.2 [-1.6, +2.0] | -0.3 [-1.7, +1.0] | +42.1 [+40.9, +43.3] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | seen | 43.3 | 41.3 43.5 23.4 43.7 | 23.7 | 23.2 | -0.2 [-1.8, +1.2] | +0.2 [-1.0, +1.5] | -20.1 [-21.7, -18.3] | +0.4 [-0.6, +1.4] | +1.4 [-0.2, +3.0] / +1.6 [-0.4, +3.6] / +0.8 [-1.4, +3.0] | 1.7 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | heldout | 0.0 | 0.0 0.0 2.0 0.0 | 2.0 | 2.3 | +0.0 [-0.5, +0.8] | -0.3 [-0.8, +0.0] | +2.0 [+0.8, +3.5] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | seen | 1.8 | 2.5 1.8 1.8 1.7 | 1.4 | 1.9 | +0.4 [-0.1, +1.1] | -0.1 [-0.2, +0.0] | +0.0 [-1.6, +1.6] | -0.1 [-0.3, +0.0] | +0.1 [-0.5, +0.6] / +0.1 [-0.7, +0.9] / +0.7 [-0.2, +2.0] | 0.9 |
| counter_circuit | rl2 matched guided class + meliba | streams | 0 | heldout | 100.4 | 98.3 101.0 118.5 100.1 | 118.2 | 118.3 | +0.3 [-1.5, +2.0] | +0.2 [-1.1, +1.6] | +17.5 [+15.4, +19.6] | -0.3 [-1.8, +1.3] | -0.4 [-2.1, +1.3] / -1.2 [-3.5, +1.2] / +0.7 [-1.2, +2.5] | 1.5 |
| counter_circuit | rl2 matched guided class + meliba | streams | 0 | seen | 120.4 | 118.4 119.3 118.3 118.5 | 118.3 | 117.6 | +0.0 [-2.3, +2.3] | +0.7 [-0.5, +2.0] | -1.0 [-3.7, +1.4] | -1.9 [-3.8, -0.1] | +0.5 [-1.1, +2.2] / +0.4 [-1.5, +2.4] / +3.2 [+1.3, +5.1] | 1.6 |
| counter_circuit | rl2 matched no-shaping | single | 0 | heldout | 0.1 | 0.0 0.0 29.0 0.0 | 28.4 | 29.0 | +0.5 [-0.4, +1.4] | -0.0 [-0.9, +0.8] | +29.0 [+28.2, +29.7] | -0.1 [-0.3, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.1] / +0.1 [+0.0, +0.4] | 0.0 |
| counter_circuit | rl2 matched no-shaping | single | 0 | seen | 24.8 | 26.6 26.9 17.4 29.8 | 17.9 | 17.1 | -0.5 [-1.2, +0.2] | +0.3 [-0.6, +1.2] | -9.5 [-10.5, -8.4] | +4.9 [+3.7, +6.2] | +0.2 [-0.6, +1.1] / +1.6 [-0.2, +3.4] / +3.7 [+2.7, +4.6] | 0.6 |
| counter_circuit | rl2 matched no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 31.3 0.0 | 31.3 | 31.5 | +0.0 [-0.6, +0.7] | -0.2 [-0.7, +0.3] | +31.3 [+30.6, +31.9] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched no-shaping fixed partner all_rounder | single | 0 | seen | 32.4 | 31.2 31.6 19.5 32.2 | 19.3 | 19.9 | +0.2 [-0.2, +0.5] | -0.5 [-1.2, +0.2] | -12.1 [-13.4, -10.9] | -0.2 [-0.9, +0.5] | +0.0 [-0.9, +0.8] / -1.3 [-2.4, -0.4] / -0.4 [-1.6, +0.8] | 0.9 |
| counter_circuit | rl2 matched no-shaping fixed partner onion_bot | single | 0 | heldout | 0.0 | 0.0 0.0 4.9 0.0 | 5.3 | 5.3 | -0.4 [-1.1, +0.1] | -0.4 [-0.9, +0.0] | +4.9 [+4.0, +5.8] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched no-shaping fixed partner onion_bot | single | 0 | seen | 4.1 | 5.0 4.7 3.2 4.1 | 3.1 | 3.3 | +0.1 [-0.5, +0.5] | -0.1 [-0.4, +0.2] | -1.5 [-2.8, -0.2] | +0.0 [+0.0, +0.0] | -0.2 [-0.5, +0.2] / +0.0 [-0.2, +0.2] / +0.2 [-0.3, +0.9] | 0.3 |
| counter_circuit | rppo | streams | 0 | heldout | 51.9 | 49.7 54.4 66.7 50.4 | 66.0 | 66.0 | +0.7 [-2.1, +3.5] | +0.8 [-0.7, +2.1] | +12.3 [+10.7, +13.8] | -1.5 [-3.9, +1.0] | +2.8 [-0.1, +5.8] / +4.0 [+1.0, +7.0] / +4.2 [+1.5, +6.7] | 1.3 |
| counter_circuit | rppo | streams | 0 | seen | 64.8 | 65.4 65.7 63.5 63.7 | 63.1 | 62.3 | +0.4 [-1.8, +2.8] | +1.2 [-0.3, +2.8] | -2.2 [-4.1, -0.1] | -1.2 [-2.6, +0.2] | +2.8 [+0.5, +5.3] / +2.0 [+0.0, +4.2] / +2.4 [+0.0, +4.9] | 1.2 |
| counter_circuit | rppo no-shaping | single | 0 | heldout | 0.0 | 0.0 0.0 26.1 0.0 | 24.0 | 26.8 | +2.1 [+0.8, +3.4] | -0.8 [-1.6, +0.1] | +26.1 [+25.3, +26.8] | -0.0 [-0.1, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rppo no-shaping | single | 0 | seen | 22.3 | 23.6 24.2 15.9 26.2 | 14.6 | 14.9 | +1.2 [+0.3, +2.2] | +0.9 [-0.2, +2.2] | -8.4 [-9.8, -7.0] | +3.9 [+2.4, +5.2] | +0.9 [-0.5, +2.3] / +4.0 [+2.8, +5.0] / +5.5 [+4.4, +6.5] | 0.7 |
| counter_circuit | rppo no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 35.6 0.0 | 36.3 | 36.3 | -0.7 [-1.5, +0.0] | -0.7 [-1.4, +0.0] | +35.6 [+34.9, +36.3] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rppo no-shaping fixed partner all_rounder | single | 0 | seen | 37.3 | 38.8 37.6 19.5 37.5 | 20.0 | 19.6 | -0.5 [-1.2, +0.2] | -0.1 [-0.9, +0.7] | -18.0 [-19.1, -17.0] | +0.2 [-0.5, +0.9] | -0.2 [-0.9, +0.7] / +0.8 [-0.4, +1.8] / +0.5 [-0.5, +1.6] | 0.6 |
| counter_circuit | rppo no-shaping fixed partner onion_bot | single | 0 | heldout | 0.0 | 0.0 0.0 2.0 0.0 | 2.1 | 2.0 | -0.2 [-0.8, +0.6] | -0.0 [-0.5, +0.3] | +2.0 [+0.8, +3.2] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rppo no-shaping fixed partner onion_bot | single | 0 | seen | 1.4 | 1.9 0.9 1.5 1.4 | 1.6 | 1.5 | -0.1 [-0.7, +0.5] | +0.0 [-0.6, +0.5] | +0.5 [-0.5, +1.6] | +0.0 [+0.0, +0.0] | -0.2 [-0.4, +0.0] / +0.0 [-0.2, +0.2] / +0.0 [-0.3, +0.3] | 0.8 |
| cramped_room | rl2 | streams | 0 | heldout | 87.8 | 89.1 91.3 119.4 87.8 | 123.1 | 121.1 | -3.7 [-8.3, +1.0] | -1.8 [-4.9, +1.3] | +28.1 [+23.7, +32.5] | +0.1 [-1.5, +1.8] | +3.1 [+0.6, +5.9] / +4.0 [+1.3, +6.8] / +1.5 [-0.8, +3.8] | 1.6 |
| cramped_room | rl2 | streams | 0 | seen | 131.5 | 128.6 130.3 118.1 126.9 | 118.4 | 119.1 | -0.3 [-4.3, +4.0] | -1.0 [-4.5, +2.3] | -12.3 [-18.6, -6.1] | -4.5 [-7.6, -1.4] | +2.3 [-2.5, +7.1] / -1.2 [-5.1, +2.7] / +3.3 [-0.7, +7.3] | 5.0 |
| cramped_room | rl2 matched + meliba | streams | 0 | heldout | 112.6 | 109.4 117.7 148.5 113.5 | 147.8 | 148.7 | +0.7 [-5.0, +6.1] | -0.2 [-4.0, +3.3] | +30.9 [+26.8, +35.0] | +0.9 [-2.0, +3.9] | +5.8 [+1.3, +10.1] / +5.9 [+2.1, +9.5] / +8.5 [+4.2, +12.6] | 4.2 |
| cramped_room | rl2 matched + meliba | streams | 0 | seen | 154.1 | 154.4 153.7 146.1 153.9 | 141.6 | 142.3 | +4.5 [-0.8, +9.6] | +3.8 [+0.1, +7.4] | -7.6 [-12.1, -3.1] | -0.2 [-4.2, +4.2] | +1.5 [-2.0, +5.1] / +4.8 [+0.9, +8.4] / +3.0 [-2.5, +8.5] | 4.1 |
| cramped_room | rl2 matched + meliba no-shaping | single | 0 | heldout | 89.9 | 91.7 103.2 120.5 103.7 | 133.1 | 124.3 | -12.7 [-17.7, -7.6] | -3.8 [-8.0, +0.1] | +17.2 [+12.7, +21.8] | +13.8 [+11.1, +16.6] | +13.0 [+9.1, +16.8] / +14.9 [+12.0, +18.0] / +15.5 [+11.9, +18.8] | 2.6 |
| cramped_room | rl2 matched + meliba no-shaping | single | 0 | seen | 131.3 | 142.6 148.1 125.3 149.1 | 126.6 | 114.3 | -1.3 [-5.7, +3.3] | +11.0 [+7.0, +15.0] | -22.8 [-27.1, -18.3] | +17.8 [+12.4, +24.2] | +5.9 [+0.8, +11.0] / +4.6 [+0.6, +9.1] / +7.1 [+2.7, +11.5] | 2.5 |
| cramped_room | rl2 matched + meliba no-shaping | single | 1 | heldout | 84.3 | 80.9 98.8 100.2 105.2 | 129.0 | 114.6 | -28.8 [-33.6, -23.5] | -14.4 [-19.3, -9.3] | +1.3 [-3.5, +5.8] | +20.9 [+18.0, +23.8] | +18.2 [+15.0, +21.5] / +23.5 [+20.4, +26.2] / +24.7 [+21.9, +27.2] | 1.0 |
| cramped_room | rl2 matched + meliba no-shaping | single | 1 | seen | 132.0 | 135.9 145.2 119.3 144.8 | 119.9 | 98.6 | -0.6 [-4.8, +3.7] | +20.7 [+16.0, +25.5] | -25.9 [-30.4, -21.5] | +12.7 [+7.5, +17.7] | +10.5 [+6.6, +14.3] / +9.8 [+6.4, +13.3] / +6.7 [+3.0, +10.5] | 2.9 |
| cramped_room | rl2 matched + meliba no-shaping | single | 2 | heldout | 91.0 | 86.4 100.7 113.6 102.2 | 129.4 | 121.5 | -15.8 [-20.7, -11.1] | -8.0 [-13.5, -2.6] | +12.9 [+7.4, +18.5] | +11.2 [+8.6, +13.8] | +15.0 [+12.0, +18.3] / +14.6 [+11.4, +17.7] / +17.9 [+15.1, +20.7] | 1.2 |
| cramped_room | rl2 matched + meliba no-shaping | single | 2 | seen | 124.2 | 140.0 146.6 126.8 145.6 | 124.1 | 109.1 | +2.7 [-2.1, +7.5] | +17.7 [+12.0, +23.1] | -19.8 [-24.8, -14.5] | +21.4 [+14.9, +27.7] | +5.7 [+0.6, +10.6] / +8.3 [+3.4, +13.0] / +7.8 [+3.5, +12.4] | 1.9 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | heldout | 78.2 | 78.3 78.7 136.6 78.5 | 137.4 | 136.5 | -0.8 [-1.7, +0.0] | +0.1 [-0.4, +0.6] | +57.9 [+55.9, +59.8] | +0.3 [+0.1, +0.5] | +0.1 [-0.2, +0.4] / -0.4 [-1.0, +0.2] / +0.1 [-0.3, +0.5] | 1.3 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | seen | 147.5 | 146.0 147.9 126.8 147.7 | 127.9 | 126.8 | -1.1 [-2.4, +0.2] | +0.0 [-0.7, +0.7] | -21.1 [-23.9, -18.0] | +0.2 [-0.5, +0.8] | -0.9 [-1.6, -0.2] / -1.0 [-2.0, +0.1] / -0.1 [-1.2, +1.0] | 2.6 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | heldout | 72.2 | 71.8 72.2 95.8 72.1 | 96.7 | 95.8 | -1.0 [-3.5, +1.4] | +0.0 [-2.6, +2.7] | +23.5 [+20.3, +26.9] | -0.0 [-0.1, +0.0] | +0.2 [+0.0, +0.4] / +0.0 [-0.3, +0.5] / +0.0 [-0.1, +0.1] | 0.3 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | seen | 105.1 | 107.3 107.8 95.9 106.2 | 98.1 | 97.5 | -2.3 [-5.4, +0.5] | -1.6 [-5.2, +1.6] | -12.0 [-18.0, -6.0] | +1.2 [+0.0, +2.5] | -0.2 [-1.2, +0.9] / -0.6 [-4.9, +4.6] / +1.6 [-1.5, +4.9] | 2.8 |
| cramped_room | rl2 matched guided class + meliba | streams | 0 | heldout | 142.0 | 141.0 147.2 178.0 141.8 | 176.7 | 176.8 | +1.3 [-3.1, +6.1] | +1.2 [-2.2, +5.0] | +30.8 [+26.2, +35.2] | -0.3 [-2.8, +2.2] | -2.7 [-5.7, +0.2] / -0.8 [-4.4, +3.0] / +0.7 [-2.7, +4.2] | 2.2 |
| cramped_room | rl2 matched guided class + meliba | streams | 0 | seen | 183.4 | 181.7 180.9 176.8 183.0 | 178.0 | 178.0 | -1.2 [-5.6, +3.3] | -1.2 [-4.9, +2.7] | -4.1 [-8.8, +0.5] | -0.4 [-2.8, +2.3] | +2.6 [-0.3, +5.9] / -3.2 [-7.1, +0.2] / -3.1 [-6.2, +0.3] | 2.4 |
| cramped_room | rl2 matched no-shaping | single | 0 | heldout | 80.2 | 75.9 78.8 126.7 80.3 | 125.0 | 128.5 | +1.6 [-1.9, +5.3] | -1.9 [-4.4, +0.8] | +47.8 [+43.9, +51.4] | +0.1 [-0.7, +0.9] | +2.0 [+0.6, +3.5] / +7.3 [+5.4, +9.4] / +5.9 [+3.7, +8.0] | 1.4 |
| cramped_room | rl2 matched no-shaping | single | 0 | seen | 138.8 | 127.8 137.9 123.1 136.9 | 118.5 | 122.0 | +4.6 [+0.7, +8.8] | +1.1 [-2.0, +4.6] | -14.8 [-19.8, -9.6] | -1.9 [-5.8, +1.4] | +6.2 [+1.2, +11.4] / +7.9 [+2.4, +13.7] / +2.1 [-3.4, +7.4] | 3.5 |
| cramped_room | rl2 matched no-shaping fixed partner all_rounder | single | 0 | heldout | 77.9 | 78.2 78.5 136.9 77.9 | 136.9 | 136.6 | -0.0 [-1.4, +1.2] | +0.3 [-0.6, +1.3] | +58.4 [+56.5, +60.3] | +0.0 [+0.0, +0.0] | +0.2 [-0.0, +0.5] / +0.4 [-0.1, +1.0] / +0.2 [-0.3, +0.6] | 0.6 |
| cramped_room | rl2 matched no-shaping fixed partner all_rounder | single | 0 | seen | 149.4 | 148.1 148.1 130.2 149.4 | 129.5 | 129.8 | +0.7 [-0.5, +1.9] | +0.3 [-0.2, +0.9] | -17.9 [-21.2, -14.5] | +0.0 [+0.0, +0.0] | +0.7 [-0.6, +2.1] / -0.3 [-1.0, +0.3] / +0.5 [-0.9, +1.9] | 2.1 |
| cramped_room | rl2 matched no-shaping fixed partner onion_bot | single | 0 | heldout | 74.0 | 74.0 73.8 109.2 74.0 | 111.5 | 110.9 | -2.3 [-5.6, +0.5] | -1.7 [-3.5, -0.0] | +35.5 [+30.2, +40.8] | -0.0 [-0.1, +0.0] | -0.2 [-0.5, +0.2] / +0.2 [+0.0, +0.5] / -0.1 [-0.3, +0.1] | 0.4 |
| cramped_room | rl2 matched no-shaping fixed partner onion_bot | single | 0 | seen | 119.9 | 117.3 120.6 106.2 119.8 | 107.9 | 109.2 | -1.6 [-3.7, +0.2] | -3.0 [-5.9, -0.2] | -14.3 [-22.0, -6.3] | -0.2 [-0.5, +0.0] | -2.3 [-4.8, +0.0] / +2.7 [+0.2, +5.2] / -0.6 [-3.9, +2.5] | 3.9 |
| cramped_room | rppo | streams | 0 | heldout | 83.0 | 79.6 83.5 127.5 83.4 | 121.0 | 126.4 | +6.5 [+1.5, +11.2] | +1.1 [-2.0, +4.2] | +44.0 [+40.9, +46.9] | +0.3 [-1.2, +1.9] | +4.5 [+1.8, +7.3] / +1.8 [-0.6, +4.2] / +1.1 [-1.6, +3.9] | 1.7 |
| cramped_room | rppo | streams | 0 | seen | 135.8 | 131.3 138.1 122.3 135.5 | 114.8 | 120.2 | +7.4 [+3.3, +11.7] | +2.0 [-1.5, +5.7] | -15.8 [-20.3, -11.2] | -0.3 [-3.2, +2.6] | +5.4 [+0.5, +9.8] / +5.7 [+1.9, +9.5] / +5.1 [+0.5, +9.3] | 1.7 |
| cramped_room | rppo no-shaping | single | 0 | heldout | 80.6 | 75.5 80.8 124.2 85.8 | 122.6 | 128.0 | +1.5 [-2.4, +6.0] | -3.8 [-6.7, -1.1] | +43.3 [+40.4, +46.2] | +5.2 [+3.9, +6.6] | +5.6 [+3.5, +7.7] / +15.5 [+12.8, +18.3] / +9.5 [+7.5, +11.4] | 1.5 |
| cramped_room | rppo no-shaping | single | 0 | seen | 135.2 | 128.3 136.9 119.1 138.6 | 117.3 | 120.0 | +1.9 [-1.7, +5.5] | -0.9 [-4.1, +2.3] | -17.8 [-21.8, -14.1] | +3.4 [-0.8, +7.0] | +9.9 [+6.2, +14.0] / +13.5 [+8.5, +18.6] / +7.9 [+2.6, +13.6] | 2.4 |
| cramped_room | rppo no-shaping fixed partner all_rounder | single | 0 | heldout | 77.0 | 77.0 77.6 134.2 77.0 | 134.5 | 134.5 | -0.3 [-1.1, +0.7] | -0.2 [-0.8, +0.3] | +56.6 [+54.7, +58.4] | +0.0 [+0.0, +0.0] | +0.1 [-0.3, +0.4] / +0.2 [-0.2, +0.6] / +0.1 [-0.3, +0.5] | 1.1 |
| cramped_room | rppo no-shaping fixed partner all_rounder | single | 0 | seen | 147.7 | 145.5 147.0 127.3 147.7 | 127.3 | 127.6 | +0.0 [-0.9, +0.9] | -0.2 [-0.9, +0.3] | -19.7 [-22.1, -17.3] | +0.0 [+0.0, +0.0] | +0.4 [+0.0, +0.8] / -0.1 [-0.9, +0.7] / +0.9 [+0.4, +1.3] | 1.7 |
| cramped_room | rppo no-shaping fixed partner onion_bot | single | 0 | heldout | 73.1 | 73.4 73.3 99.7 73.1 | 102.0 | 101.1 | -2.3 [-4.5, -0.0] | -1.4 [-3.0, +0.1] | +26.4 [+22.5, +30.4] | +0.0 [+0.0, +0.0] | -0.0 [-0.4, +0.4] / -0.3 [-0.7, -0.0] / +0.0 [-0.1, +0.2] | 0.7 |
| cramped_room | rppo no-shaping fixed partner onion_bot | single | 0 | seen | 108.4 | 113.2 115.8 101.5 108.6 | 102.0 | 101.4 | -0.5 [-2.3, +1.6] | +0.1 [-2.2, +2.5] | -14.3 [-20.5, -8.0] | +0.2 [+0.0, +0.5] | +0.9 [-2.2, +3.8] / +0.9 [-1.1, +3.2] / +0.5 [-2.1, +3.1] | 3.3 |

</details>



<details markdown="1">
<summary>Interrupted shifts · First 100 steps</summary>

| layout | agent | regime | seed | set | first-meeting score | A A B A carried: episodes 1 to 4 | B fresh | B matched | switch drop vs fresh B [95%] | switch drop vs matched B [95%] | face-value drop, B minus A [95%] | return gain (G) [95%] | adaptation carried - erased at episodes 2 / 5 / 9 [95%] | erased spread |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| asymm_advantages | rl2 | streams | 0 | heldout | 16.4 | 19.3 16.1 20.1 16.5 | 20.1 | 20.2 | -0.0 [-0.7, +0.8] | -0.1 [-0.4, +0.1] | +4.0 [+2.1, +5.9] | +0.1 [+0.0, +0.3] | -0.5 [-1.3, +0.2] / +0.1 [-0.5, +0.7] / +0.2 [-0.3, +0.8] | 1.4 |
| asymm_advantages | rl2 | streams | 0 | seen | 22.4 | 23.0 23.2 19.9 22.5 | 19.9 | 19.8 | +0.0 [-0.5, +0.5] | +0.2 [-0.3, +0.6] | -3.3 [-5.4, -1.2] | +0.1 [-0.2, +0.3] | -0.5 [-1.3, +0.2] / -0.2 [-1.1, +0.6] / +0.2 [-0.5, +0.9] | 1.7 |
| asymm_advantages | rl2 matched + meliba | streams | 0 | heldout | 21.8 | 23.5 24.5 22.0 22.4 | 21.8 | 21.5 | +0.2 [-0.8, +1.2] | +0.5 [-0.4, +1.5] | -2.5 [-4.5, -0.5] | +0.7 [-0.6, +2.0] | +3.5 [+2.1, +5.0] / +2.1 [+1.2, +3.0] / +2.7 [+0.8, +4.6] | 1.0 |
| asymm_advantages | rl2 matched + meliba | streams | 0 | seen | 24.6 | 24.0 24.8 21.4 24.8 | 21.4 | 19.9 | +0.0 [-0.9, +0.9] | +1.5 [+0.5, +2.5] | -3.4 [-5.5, -1.3] | +0.2 [-0.4, +0.9] | +0.4 [-0.5, +1.2] / +0.7 [-0.2, +1.6] / +0.3 [-0.6, +1.2] | 1.1 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 0 | heldout | 20.2 | 18.5 23.9 20.7 23.9 | 21.8 | 21.8 | -1.1 [-2.0, -0.3] | -1.1 [-1.8, -0.5] | -3.2 [-4.8, -1.6] | +3.7 [+2.5, +5.0] | +4.7 [+3.0, +6.5] / +6.4 [+4.9, +7.9] / +6.6 [+4.7, +8.5] | 0.9 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 0 | seen | 23.9 | 26.3 25.2 21.5 25.2 | 22.1 | 20.2 | -0.6 [-1.6, +0.4] | +1.2 [+0.5, +2.0] | -3.7 [-5.8, -1.6] | +1.3 [+0.2, +2.6] | +0.5 [-0.2, +1.3] / +0.0 [-1.0, +1.0] / +0.9 [+0.0, +1.7] | 1.8 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 1 | heldout | 22.8 | 24.2 25.2 20.6 24.0 | 22.1 | 22.3 | -1.5 [-2.3, -0.7] | -1.7 [-2.5, -1.0] | -4.6 [-6.3, -2.8] | +1.2 [+0.5, +1.8] | +1.3 [+0.6, +2.1] / +0.8 [+0.3, +1.4] / -0.5 [-1.2, +0.3] | 1.2 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 1 | seen | 24.5 | 26.8 25.6 21.7 25.3 | 22.4 | 20.9 | -0.7 [-1.5, +0.0] | +0.9 [+0.1, +1.6] | -3.9 [-5.9, -2.0] | +0.8 [-0.2, +1.7] | +0.3 [-0.2, +0.9] / -0.3 [-1.0, +0.4] / -0.5 [-1.3, +0.2] | 1.6 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 2 | heldout | 22.6 | 26.1 26.1 21.0 23.8 | 20.4 | 21.7 | +0.6 [-0.1, +1.3] | -0.7 [-1.3, -0.1] | -5.2 [-6.6, -3.7] | +1.1 [+0.5, +1.8] | +0.2 [-0.2, +0.6] / -0.0 [-0.6, +0.5] / -0.2 [-0.8, +0.4] | 1.5 |
| asymm_advantages | rl2 matched + meliba no-shaping | single | 2 | seen | 23.8 | 25.2 24.1 21.6 24.1 | 20.5 | 21.2 | +1.1 [+0.4, +1.8] | +0.5 [-0.3, +1.2] | -2.4 [-4.0, -1.0] | +0.3 [-0.5, +1.2] | -0.3 [-1.1, +0.5] / +0.4 [-0.2, +1.1] / +0.7 [-0.2, +1.5] | 1.5 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | heldout | 24.5 | 25.5 26.0 23.2 24.1 | 22.8 | 23.0 | +0.4 [-0.2, +1.0] | +0.2 [-0.3, +0.8] | -2.9 [-4.7, -1.0] | -0.3 [-0.8, +0.0] | +0.1 [-0.4, +0.9] / +0.0 [-0.4, +0.5] / +0.0 [-0.6, +0.5] | 0.9 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | seen | 25.6 | 27.0 27.4 23.2 25.9 | 23.7 | 23.2 | -0.5 [-1.1, +0.1] | +0.0 [-0.6, +0.6] | -4.2 [-6.1, -2.2] | +0.2 [-0.3, +0.8] | +0.5 [-0.2, +1.2] / -0.5 [-1.2, +0.3] / -0.4 [-1.2, +0.4] | 1.3 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | heldout | 26.1 | 27.2 27.2 21.5 26.1 | 21.8 | 21.6 | -0.3 [-0.7, +0.0] | -0.1 [-0.3, +0.1] | -5.7 [-7.0, -4.4] | +0.0 [-0.1, +0.1] | +0.0 [-0.1, +0.1] / +0.0 [+0.0, +0.1] / +0.4 [+0.1, +0.8] | 0.8 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | seen | 24.8 | 26.6 25.5 21.2 24.8 | 21.7 | 21.2 | -0.5 [-0.9, -0.2] | +0.0 [-0.2, +0.2] | -4.2 [-6.0, -2.4] | +0.1 [+0.0, +0.2] | +0.2 [-0.2, +0.5] / -0.3 [-0.8, +0.1] / -0.2 [-0.5, +0.2] | 1.4 |
| asymm_advantages | rl2 matched guided class + meliba | streams | 0 | heldout | 45.8 | 46.2 45.1 49.8 45.8 | 49.8 | 49.4 | +0.0 [-1.0, +1.0] | +0.4 [-0.4, +1.3] | +4.7 [+3.3, +6.2] | +0.0 [-0.3, +0.3] | +0.1 [-0.5, +0.8] / +0.5 [+0.0, +1.2] / -0.1 [-0.7, +0.4] | 1.0 |
| asymm_advantages | rl2 matched guided class + meliba | streams | 0 | seen | 52.0 | 52.0 52.8 47.3 52.0 | 47.4 | 47.2 | -0.2 [-1.2, +0.9] | +0.1 [-0.9, +1.0] | -5.5 [-7.6, -3.6] | +0.1 [-0.5, +0.8] | +0.4 [-0.5, +1.3] / -0.4 [-1.2, +0.5] / +0.5 [-0.5, +1.6] | 1.1 |
| asymm_advantages | rl2 matched no-shaping | single | 0 | heldout | 20.6 | 20.7 17.9 21.4 19.8 | 21.4 | 21.2 | +0.0 [-0.9, +1.0] | +0.2 [-0.5, +0.8] | +3.5 [+1.5, +5.7] | -0.8 [-1.6, +0.2] | -3.2 [-5.2, -1.2] / -0.4 [-1.5, +0.7] / +0.7 [-0.7, +2.1] | 1.4 |
| asymm_advantages | rl2 matched no-shaping | single | 0 | seen | 24.3 | 25.3 24.6 21.6 24.1 | 20.9 | 21.0 | +0.6 [-0.8, +2.0] | +0.5 [-0.2, +1.2] | -3.0 [-4.8, -1.3] | -0.2 [-0.9, +0.3] | +0.0 [-1.3, +1.2] / +0.3 [-0.9, +1.6] / -0.5 [-1.3, +0.2] | 1.4 |
| asymm_advantages | rl2 matched no-shaping fixed partner all_rounder | single | 0 | heldout | 23.7 | 24.8 25.4 23.0 23.7 | 24.0 | 23.1 | -1.0 [-1.7, -0.3] | -0.0 [-0.5, +0.4] | -2.4 [-4.2, -0.6] | +0.0 [-0.1, +0.1] | -0.1 [-1.1, +1.1] / -0.1 [-0.8, +0.5] / +0.8 [-0.5, +2.2] | 1.3 |
| asymm_advantages | rl2 matched no-shaping fixed partner all_rounder | single | 0 | seen | 25.3 | 27.9 26.8 23.8 25.4 | 25.4 | 24.3 | -1.6 [-2.6, -0.7] | -0.5 [-1.2, +0.1] | -3.0 [-5.0, -1.2] | +0.1 [-0.5, +0.6] | -0.2 [-0.9, +0.5] / +0.1 [-0.8, +0.9] / -0.5 [-1.3, +0.4] | 1.5 |
| asymm_advantages | rl2 matched no-shaping fixed partner onion_bot | single | 0 | heldout | 26.2 | 27.1 27.3 21.3 26.1 | 21.6 | 21.5 | -0.3 [-0.7, +0.2] | -0.1 [-0.4, +0.1] | -6.0 [-7.5, -4.4] | -0.0 [-0.1, +0.0] | +0.1 [-0.1, +0.3] / +0.1 [+0.0, +0.3] / +0.2 [+0.0, +0.4] | 0.9 |
| asymm_advantages | rl2 matched no-shaping fixed partner onion_bot | single | 0 | seen | 24.2 | 25.9 24.8 22.6 24.2 | 22.7 | 22.7 | -0.2 [-0.5, +0.3] | -0.1 [-0.4, +0.2] | -2.3 [-4.4, -0.2] | +0.0 [+0.0, +0.0] | -0.2 [-0.5, +0.2] / -0.3 [-0.9, +0.2] / -0.5 [-0.9, +0.0] | 1.3 |
| asymm_advantages | rppo | streams | 0 | heldout | 20.5 | 21.5 21.1 21.2 20.3 | 21.1 | 21.3 | +0.1 [-0.7, +1.0] | -0.1 [-0.6, +0.3] | +0.2 [-1.5, +1.7] | -0.2 [-0.5, +0.0] | -0.7 [-1.5, +0.1] / -1.0 [-2.2, +0.1] / -1.5 [-2.4, -0.6] | 1.4 |
| asymm_advantages | rppo | streams | 0 | seen | 23.6 | 24.4 23.8 21.1 23.0 | 21.3 | 21.5 | -0.2 [-1.0, +0.5] | -0.4 [-0.8, +0.0] | -2.7 [-4.8, -0.6] | -0.5 [-1.0, -0.1] | +0.1 [-1.0, +1.2] / +0.5 [-0.5, +1.5] / +0.1 [-0.9, +1.0] | 1.3 |
| asymm_advantages | rppo no-shaping | single | 0 | heldout | 19.6 | 19.2 17.4 20.7 19.1 | 21.2 | 20.1 | -0.5 [-1.5, +0.5] | +0.5 [-0.1, +1.3] | +3.2 [+1.3, +5.1] | -0.5 [-1.0, +0.0] | -1.3 [-2.8, +0.2] / +3.0 [+1.7, +4.3] / +1.5 [-0.3, +3.0] | 1.0 |
| asymm_advantages | rppo no-shaping | single | 0 | seen | 23.7 | 25.5 23.9 20.6 23.5 | 21.3 | 21.1 | -0.7 [-1.8, +0.5] | -0.5 [-1.1, +0.2] | -3.3 [-5.1, -1.4] | -0.2 [-0.9, +0.5] | -0.2 [-1.5, +0.9] / -0.2 [-1.2, +0.9] / -0.1 [-1.2, +1.1] | 2.3 |
| asymm_advantages | rppo no-shaping fixed partner all_rounder | single | 0 | heldout | 23.3 | 25.0 25.6 23.1 23.2 | 23.2 | 23.0 | -0.1 [-0.8, +0.5] | +0.1 [-0.3, +0.5] | -2.5 [-4.1, -0.8] | -0.1 [-0.4, +0.2] | +0.5 [-0.0, +1.1] / +0.3 [-0.4, +1.2] / +0.4 [-0.5, +1.4] | 1.2 |
| asymm_advantages | rppo no-shaping fixed partner all_rounder | single | 0 | seen | 26.6 | 27.0 26.6 23.9 26.6 | 24.8 | 23.9 | -0.9 [-1.5, -0.4] | +0.0 [-0.6, +0.7] | -2.7 [-4.9, -0.3] | +0.0 [-0.5, +0.5] | +0.1 [-0.9, +0.9] / -0.8 [-1.6, +0.2] / -0.2 [-0.9, +0.7] | 1.6 |
| asymm_advantages | rppo no-shaping fixed partner onion_bot | single | 0 | heldout | 26.2 | 27.3 27.4 20.3 26.2 | 20.7 | 20.2 | -0.3 [-0.9, +0.1] | +0.1 [-0.1, +0.3] | -7.0 [-8.5, -5.7] | +0.0 [+0.0, +0.0] | -0.1 [-0.3, +0.1] / -0.2 [-0.6, +0.1] / +0.1 [-0.1, +0.3] | 0.9 |
| asymm_advantages | rppo no-shaping fixed partner onion_bot | single | 0 | seen | 23.4 | 25.1 24.3 20.5 23.4 | 20.9 | 20.4 | -0.5 [-1.0, +0.1] | +0.1 [+0.0, +0.2] | -3.8 [-5.5, -2.1] | +0.0 [+0.0, +0.0] | -0.5 [-1.1, +0.1] / +0.0 [-0.6, +0.5] / -0.1 [-0.5, +0.3] | 1.3 |
| coord_ring | rl2 | streams | 0 | heldout | 0.0 | 0.2 0.0 7.1 0.0 | 7.3 | 7.2 | -0.2 [-1.0, +0.5] | -0.1 [-1.0, +0.7] | +7.0 [+6.2, +7.8] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.1 |
| coord_ring | rl2 | streams | 0 | seen | 6.0 | 7.7 7.3 3.8 6.3 | 3.8 | 3.7 | +0.0 [-0.6, +0.6] | +0.2 [-0.7, +1.0] | -3.4 [-4.5, -2.3] | +0.3 [-0.0, +0.7] | +0.2 [-0.9, +1.3] / -0.7 [-1.7, +0.3] / +0.4 [-0.6, +1.4] | 0.7 |
| coord_ring | rl2 matched + meliba no-shaping | single | 0 | heldout | 6.1 | 5.6 6.3 7.9 6.2 | 9.3 | 9.0 | -1.4 [-2.3, -0.3] | -1.0 [-1.9, -0.1] | +1.6 [+0.8, +2.4] | +0.2 [+0.0, +0.4] | +0.4 [+0.0, +0.8] / +0.6 [+0.3, +0.9] / +0.4 [-0.1, +0.9] | 0.3 |
| coord_ring | rl2 matched + meliba no-shaping | single | 0 | seen | 10.8 | 11.2 11.7 9.4 11.6 | 9.0 | 8.0 | +0.4 [-0.3, +1.2] | +1.3 [+0.5, +2.2] | -2.3 [-3.2, -1.5] | +0.8 [-0.1, +1.6] | +0.3 [-0.5, +1.2] / +1.3 [+0.2, +2.6] / +0.4 [-0.5, +1.3] | 0.6 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 18.0 0.0 | 19.9 | 18.5 | -2.0 [-3.2, -1.0] | -0.6 [-1.5, +0.3] | +18.0 [+16.7, +19.1] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | seen | 18.5 | 19.0 18.0 13.4 18.4 | 14.2 | 13.5 | -0.9 [-1.6, -0.2] | -0.2 [-0.7, +0.4] | -4.7 [-6.4, -3.1] | -0.1 [-0.5, +0.3] | -0.5 [-1.2, +0.2] / -1.0 [-1.9, -0.2] / -1.2 [-2.3, -0.2] | 1.0 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | heldout | 7.2 | 7.8 7.1 10.8 7.2 | 11.0 | 10.8 | -0.1 [-0.7, +0.4] | +0.0 [-0.2, +0.3] | +3.8 [+3.0, +4.5] | +0.0 [+0.0, +0.0] | +0.2 [-0.2, +0.5] / +0.2 [-0.1, +0.5] / +0.3 [+0.0, +0.6] | 0.7 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | seen | 12.2 | 12.5 13.1 10.4 12.2 | 10.5 | 10.2 | -0.2 [-0.7, +0.3] | +0.2 [-0.2, +0.5] | -2.7 [-3.2, -2.1] | +0.0 [-0.2, +0.2] | +0.2 [+0.0, +0.4] / +0.4 [-0.1, +0.9] / +0.1 [-0.7, +1.0] | 0.7 |
| coord_ring | rl2 matched guided class + meliba | streams | 0 | heldout | 20.4 | 20.5 20.7 25.7 20.2 | 25.2 | 25.3 | +0.5 [-0.8, +1.7] | +0.4 [-0.5, +1.3] | +5.0 [+3.7, +6.3] | -0.2 [-0.8, +0.3] | +0.1 [-1.0, +1.1] / -0.2 [-1.3, +0.8] / +0.5 [-0.8, +1.9] | 1.5 |
| coord_ring | rl2 matched guided class + meliba | streams | 0 | seen | 26.8 | 26.9 27.7 25.6 26.8 | 25.9 | 26.2 | -0.3 [-1.6, +0.9] | -0.5 [-2.0, +0.9] | -2.1 [-4.0, -0.3] | +0.0 [-0.9, +0.9] | +1.2 [-0.1, +2.6] / +1.9 [+0.4, +3.4] / +1.5 [+0.2, +2.9] | 1.1 |
| coord_ring | rl2 matched no-shaping | single | 0 | heldout | 0.0 | 0.0 0.0 5.8 0.0 | 5.8 | 4.7 | -0.0 [-0.9, +0.8] | +1.1 [+0.3, +1.8] | +5.8 [+4.9, +6.6] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.1] / +0.0 [+0.0, +0.0] | 0.0 |
| coord_ring | rl2 matched no-shaping | single | 0 | seen | 6.9 | 5.9 4.9 2.3 6.6 | 3.0 | 3.4 | -0.7 [-1.6, +0.2] | -1.0 [-1.7, -0.3] | -2.6 [-3.8, -1.2] | -0.2 [-1.0, +0.5] | -1.6 [-3.1, +0.0] / -0.5 [-1.9, +0.8] / +0.0 [-0.9, +0.9] | 0.5 |
| coord_ring | rl2 matched no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 7.2 0.0 | 8.0 | 7.5 | -0.8 [-1.6, -0.0] | -0.3 [-1.1, +0.4] | +7.2 [+6.3, +8.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| coord_ring | rl2 matched no-shaping fixed partner all_rounder | single | 0 | seen | 8.0 | 8.3 9.1 4.8 8.3 | 5.1 | 4.4 | -0.3 [-0.8, +0.2] | +0.4 [-0.2, +1.0] | -4.4 [-5.5, -3.2] | +0.2 [-0.2, +0.6] | +0.1 [-0.7, +1.0] / -0.1 [-0.9, +0.8] / +0.0 [-0.5, +0.5] | 0.6 |
| coord_ring | rl2 matched no-shaping fixed partner onion_bot | single | 0 | heldout | 6.4 | 6.5 6.9 9.8 6.4 | 9.9 | 9.8 | -0.2 [-0.4, +0.0] | +0.0 [-0.2, +0.2] | +2.9 [+2.1, +3.6] | +0.0 [+0.0, +0.0] | -0.0 [-0.1, +0.0] / +0.0 [+0.0, +0.0] / -0.1 [-0.3, +0.0] | 0.4 |
| coord_ring | rl2 matched no-shaping fixed partner onion_bot | single | 0 | seen | 10.9 | 11.5 12.0 9.9 10.9 | 10.0 | 9.8 | -0.1 [-0.2, +0.0] | +0.1 [+0.0, +0.2] | -2.1 [-3.2, -1.0] | +0.0 [+0.0, +0.0] | -0.2 [-0.5, +0.0] / +0.1 [+0.0, +0.2] / -0.1 [-0.2, +0.0] | 0.9 |
| coord_ring | rppo | streams | 0 | heldout | 13.1 | 10.7 12.6 20.8 12.5 | 18.6 | 20.7 | +2.2 [+0.8, +3.6] | +0.2 [-0.8, +1.1] | +8.2 [+6.7, +9.9] | -0.6 [-1.6, +0.3] | +2.8 [+1.7, +3.9] / +1.2 [-0.1, +2.5] / +3.7 [+2.4, +4.8] | 0.8 |
| coord_ring | rppo | streams | 0 | seen | 20.5 | 19.0 19.7 21.7 21.0 | 17.3 | 20.3 | +4.4 [+2.4, +6.5] | +1.4 [+0.2, +2.5] | +2.0 [+0.2, +4.0] | +0.5 [-0.7, +1.7] | +2.9 [+1.6, +4.3] / +1.6 [-0.2, +3.4] / +3.9 [+2.4, +5.5] | 1.9 |
| coord_ring | rppo no-shaping | single | 0 | heldout | 0.4 | 0.0 0.2 4.5 0.3 | 5.2 | 6.6 | -0.7 [-1.9, +0.6] | -2.1 [-3.1, -1.3] | +4.3 [+3.3, +5.3] | -0.1 [-0.3, +0.1] | +0.2 [+0.0, +0.4] / +0.2 [-0.2, +0.5] / +0.5 [+0.2, +0.9] | 0.1 |
| coord_ring | rppo no-shaping | single | 0 | seen | 5.8 | 5.2 7.5 3.6 7.2 | 2.7 | 2.4 | +0.9 [-0.3, +2.0] | +1.2 [+0.5, +1.9] | -3.9 [-5.2, -2.7] | +1.4 [+0.3, +2.6] | +2.7 [+1.4, +4.1] / +1.7 [+0.3, +3.0] / +1.4 [+0.0, +2.8] | 0.8 |
| coord_ring | rppo no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 10.1 0.0 | 10.6 | 9.8 | -0.5 [-1.5, +0.3] | +0.3 [-0.5, +1.1] | +10.1 [+9.3, +10.9] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| coord_ring | rppo no-shaping fixed partner all_rounder | single | 0 | seen | 11.5 | 11.9 11.8 6.2 11.8 | 6.8 | 6.2 | -0.6 [-1.5, +0.2] | -0.1 [-0.5, +0.5] | -5.6 [-6.6, -4.6] | +0.3 [-0.3, +0.9] | +0.2 [-0.8, +1.2] / +0.2 [-0.9, +1.2] / -1.2 [-2.2, -0.4] | 0.9 |
| coord_ring | rppo no-shaping fixed partner onion_bot | single | 0 | heldout | 0.0 | 0.0 0.0 0.0 0.0 | 0.0 | 0.0 | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| coord_ring | rppo no-shaping fixed partner onion_bot | single | 0 | seen | 0.0 | 0.0 0.0 0.0 0.0 | 0.0 | 0.0 | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 | streams | 0 | heldout | 0.0 | 0.0 0.0 4.0 0.0 | 3.9 | 4.1 | +0.0 [-0.4, +0.5] | -0.1 [-0.5, +0.2] | +4.0 [+3.1, +4.7] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 | streams | 0 | seen | 3.3 | 3.4 4.4 1.9 3.4 | 1.6 | 1.6 | +0.3 [+0.0, +0.7] | +0.3 [-0.1, +0.8] | -2.6 [-3.3, -1.9] | +0.2 [-0.2, +0.5] | -0.1 [-0.8, +0.6] / +0.2 [-0.5, +0.9] / +0.5 [-0.1, +1.0] | 0.6 |
| counter_circuit | rl2 matched + meliba no-shaping | single | 0 | heldout | 0.0 | 0.0 0.0 3.0 0.0 | 5.0 | 3.7 | -2.0 [-2.8, -1.0] | -0.7 [-1.3, -0.0] | +3.0 [+2.3, +3.8] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched + meliba no-shaping | single | 0 | seen | 2.8 | 3.7 4.4 2.2 3.5 | 2.3 | 1.8 | -0.2 [-0.8, +0.5] | +0.4 [-0.2, +0.9] | -2.2 [-3.0, -1.4] | +0.7 [-0.2, +1.7] | +0.5 [-0.3, +1.2] / -0.1 [-0.9, +0.7] / +0.1 [-0.5, +0.7] | 0.8 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 4.2 0.0 | 3.9 | 4.1 | +0.3 [-0.2, +0.8] | +0.0 [-0.6, +0.7] | +4.2 [+3.6, +4.8] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | seen | 3.9 | 3.8 4.5 1.1 4.1 | 1.2 | 1.8 | -0.2 [-0.5, +0.2] | -0.7 [-1.2, -0.2] | -3.4 [-4.4, -2.6] | +0.2 [-0.2, +0.8] | +0.3 [-0.4, +1.0] / +0.1 [-0.6, +0.9] / -0.6 [-1.2, -0.1] | 0.3 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | heldout | 0.0 | 0.0 0.0 0.9 0.0 | 0.8 | 0.9 | +0.0 [-0.1, +0.3] | -0.0 [-0.1, +0.0] | +0.9 [+0.3, +1.6] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | seen | 0.9 | 1.6 0.9 0.5 0.9 | 0.4 | 0.5 | +0.1 [+0.0, +0.2] | +0.0 [+0.0, +0.0] | -0.4 [-1.2, +0.3] | +0.0 [+0.0, +0.0] | -0.1 [-0.2, +0.0] / +0.2 [-0.2, +0.6] / +0.4 [-0.1, +0.9] | 0.9 |
| counter_circuit | rl2 matched guided class + meliba | streams | 0 | heldout | 17.2 | 16.7 16.9 21.5 17.1 | 21.7 | 21.9 | -0.2 [-0.9, +0.6] | -0.4 [-1.0, +0.3] | +4.7 [+3.1, +6.2] | -0.1 [-0.7, +0.5] | +0.5 [-0.2, +1.3] / +0.6 [-0.2, +1.5] / -0.6 [-1.3, +0.1] | 1.7 |
| counter_circuit | rl2 matched guided class + meliba | streams | 0 | seen | 20.9 | 21.6 21.2 21.1 20.3 | 21.7 | 21.4 | -0.6 [-1.7, +0.5] | -0.3 [-1.2, +0.5] | -0.1 [-1.6, +1.4] | -0.5 [-1.4, +0.3] | -0.8 [-1.9, +0.2] / -0.3 [-1.3, +0.6] / -1.1 [-2.0, -0.2] | 0.8 |
| counter_circuit | rl2 matched no-shaping | single | 0 | heldout | 0.0 | 0.0 0.0 4.3 0.0 | 4.6 | 4.2 | -0.2 [-1.0, +0.5] | +0.2 [-0.4, +0.7] | +4.3 [+3.6, +5.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched no-shaping | single | 0 | seen | 2.3 | 3.9 4.3 2.3 3.4 | 2.3 | 1.9 | +0.1 [-0.5, +0.7] | +0.5 [+0.0, +0.9] | -2.0 [-2.8, -1.0] | +1.0 [+0.2, +1.7] | -0.2 [-0.7, +0.3] / +0.2 [-0.5, +1.0] / +0.0 [-0.8, +0.9] | 0.5 |
| counter_circuit | rl2 matched no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 3.6 0.0 | 4.4 | 4.0 | -0.8 [-1.4, -0.3] | -0.4 [-0.8, +0.0] | +3.6 [+2.9, +4.3] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched no-shaping fixed partner all_rounder | single | 0 | seen | 3.4 | 3.4 4.3 2.1 3.6 | 2.0 | 1.7 | +0.1 [-0.5, +0.7] | +0.4 [-0.1, +0.9] | -2.2 [-2.8, -1.5] | +0.2 [-0.1, +0.5] | +0.4 [-0.2, +1.0] / +0.5 [-0.2, +1.0] / +0.5 [+0.0, +1.2] | 0.6 |
| counter_circuit | rl2 matched no-shaping fixed partner onion_bot | single | 0 | heldout | 0.0 | 0.0 0.0 3.9 0.0 | 4.2 | 4.0 | -0.2 [-0.8, +0.2] | -0.1 [-0.4, +0.2] | +3.9 [+3.0, +4.8] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rl2 matched no-shaping fixed partner onion_bot | single | 0 | seen | 2.6 | 2.8 3.1 2.1 2.5 | 2.3 | 2.3 | -0.2 [-0.5, +0.0] | -0.2 [-0.4, +0.0] | -1.0 [-2.0, +0.0] | -0.1 [-0.2, +0.0] | -0.2 [-0.4, +0.0] / +0.2 [+0.0, +0.4] / +0.2 [-0.5, +0.9] | 0.9 |
| counter_circuit | rppo | streams | 0 | heldout | 5.6 | 6.1 7.2 8.0 6.3 | 8.6 | 7.8 | -0.6 [-1.7, +0.5] | +0.3 [-0.3, +0.9] | +0.8 [-0.2, +1.8] | +0.7 [+0.0, +1.3] | +1.1 [+0.0, +2.1] / +0.7 [-0.3, +1.8] / +1.0 [-0.1, +1.9] | 1.1 |
| counter_circuit | rppo | streams | 0 | seen | 8.0 | 7.7 8.3 7.8 7.7 | 8.2 | 8.0 | -0.4 [-1.4, +0.7] | -0.2 [-1.0, +0.8] | -0.5 [-1.7, +0.6] | -0.3 [-1.1, +0.5] | -0.3 [-0.9, +0.3] / +0.5 [-0.4, +1.6] / +0.1 [-0.5, +0.7] | 0.6 |
| counter_circuit | rppo no-shaping | single | 0 | heldout | 0.0 | 0.0 0.0 3.3 0.0 | 4.2 | 3.8 | -1.0 [-1.6, -0.3] | -0.5 [-0.9, -0.1] | +3.3 [+2.5, +4.2] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rppo no-shaping | single | 0 | seen | 2.7 | 3.8 4.4 2.1 3.9 | 2.2 | 1.6 | -0.1 [-0.5, +0.3] | +0.5 [-0.1, +1.0] | -2.3 [-2.9, -1.6] | +1.2 [+0.5, +1.8] | +0.4 [+0.1, +0.8] / -0.2 [-0.7, +0.2] / -0.1 [-0.3, +0.2] | 0.6 |
| counter_circuit | rppo no-shaping fixed partner all_rounder | single | 0 | heldout | 0.0 | 0.0 0.0 3.2 0.0 | 3.8 | 3.7 | -0.6 [-1.1, -0.0] | -0.5 [-0.9, -0.1] | +3.2 [+2.5, +3.9] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rppo no-shaping fixed partner all_rounder | single | 0 | seen | 3.5 | 3.9 4.1 0.9 3.6 | 1.4 | 0.9 | -0.5 [-1.1, -0.1] | -0.1 [-0.5, +0.3] | -3.3 [-4.2, -2.3] | +0.1 [-0.5, +0.6] | +0.6 [+0.0, +1.2] / -0.4 [-1.2, +0.5] / -0.6 [-1.3, +0.1] | 0.5 |
| counter_circuit | rppo no-shaping fixed partner onion_bot | single | 0 | heldout | 0.0 | 0.0 0.0 0.5 0.0 | 0.4 | 0.5 | +0.0 [+0.0, +0.1] | -0.0 [-0.3, +0.1] | +0.5 [+0.1, +1.0] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] / +0.0 [+0.0, +0.0] | 0.0 |
| counter_circuit | rppo no-shaping fixed partner onion_bot | single | 0 | seen | 0.4 | 0.4 0.2 0.3 0.4 | 0.2 | 0.3 | +0.1 [+0.0, +0.2] | +0.0 [+0.0, +0.0] | +0.2 [-0.3, +0.5] | +0.0 [+0.0, +0.0] | -0.1 [-0.2, +0.0] / +0.2 [+0.0, +0.6] / +0.1 [-0.2, +0.4] | 0.2 |
| cramped_room | rl2 | streams | 0 | heldout | 18.0 | 17.0 19.3 24.6 17.5 | 25.7 | 24.5 | -1.0 [-2.5, +0.3] | +0.1 [-0.7, +1.0] | +5.3 [+3.7, +6.9] | -0.4 [-1.1, +0.2] | +0.8 [+0.0, +1.6] / +1.1 [+0.2, +2.0] / +1.3 [+0.3, +2.3] | 0.6 |
| cramped_room | rl2 | streams | 0 | seen | 28.0 | 25.1 27.5 24.6 27.8 | 24.9 | 24.5 | -0.3 [-1.6, +1.2] | +0.1 [-0.9, +1.1] | -2.9 [-4.5, -1.2] | -0.2 [-1.2, +0.6] | +0.8 [-0.5, +2.0] / +1.2 [+0.0, +2.3] / +0.9 [-0.4, +2.1] | 1.0 |
| cramped_room | rl2 matched + meliba | streams | 0 | heldout | 23.8 | 21.8 25.7 32.2 24.5 | 31.5 | 31.0 | +0.8 [-0.7, +2.2] | +1.2 [+0.3, +2.0] | +6.5 [+5.3, +8.0] | +0.7 [-0.1, +1.4] | +3.9 [+3.1, +4.7] / +4.0 [+2.9, +5.2] / +3.8 [+2.6, +4.9] | 0.4 |
| cramped_room | rl2 matched + meliba | streams | 0 | seen | 33.2 | 32.0 33.0 31.5 33.5 | 30.6 | 30.2 | +0.9 [-0.8, +2.6] | +1.3 [+0.0, +2.6] | -1.5 [-3.0, +0.1] | +0.3 [-0.5, +1.2] | +0.2 [-1.1, +1.3] / +2.4 [+1.3, +3.5] / +0.5 [-0.9, +2.0] | 1.3 |
| cramped_room | rl2 matched + meliba no-shaping | single | 0 | heldout | 17.4 | 15.8 20.5 23.9 20.5 | 23.8 | 21.8 | +0.1 [-1.5, +1.6] | +2.2 [+1.5, +2.8] | +3.5 [+2.3, +4.5] | +3.1 [+2.3, +4.0] | +5.3 [+4.0, +6.5] / +5.2 [+4.2, +6.3] / +5.2 [+4.3, +6.0] | 0.5 |
| cramped_room | rl2 matched + meliba no-shaping | single | 0 | seen | 26.6 | 26.3 29.9 23.0 30.4 | 22.7 | 21.6 | +0.3 [-1.2, +1.9] | +1.3 [+0.4, +2.3] | -7.0 [-8.2, -5.7] | +3.8 [+2.7, +4.9] | +3.4 [+2.2, +4.5] / +4.4 [+3.2, +5.6] / +3.2 [+2.0, +4.4] | 0.4 |
| cramped_room | rl2 matched + meliba no-shaping | single | 1 | heldout | 16.3 | 14.2 20.2 20.4 22.9 | 22.4 | 20.9 | -2.0 [-3.2, -0.8] | -0.5 [-1.8, +0.6] | +0.2 [-1.1, +1.6] | +6.6 [+5.7, +7.7] | +6.1 [+5.1, +7.1] / +8.9 [+8.0, +9.7] / +9.5 [+8.6, +10.3] | 0.4 |
| cramped_room | rl2 matched + meliba no-shaping | single | 1 | seen | 28.0 | 26.1 29.1 22.6 30.5 | 20.5 | 19.7 | +2.0 [+0.9, +3.3] | +2.9 [+1.6, +4.1] | -6.5 [-7.6, -5.4] | +2.5 [+1.5, +3.7] | +3.6 [+2.4, +4.8] / +5.0 [+4.1, +5.9] / +5.5 [+4.4, +6.6] | 0.8 |
| cramped_room | rl2 matched + meliba no-shaping | single | 2 | heldout | 17.1 | 14.6 19.2 23.2 20.3 | 22.4 | 22.4 | +0.8 [-0.4, +2.1] | +0.9 [-0.1, +1.8] | +4.0 [+2.9, +5.3] | +3.2 [+2.2, +4.2] | +4.4 [+3.3, +5.5] / +5.3 [+4.4, +6.3] / +5.2 [+4.4, +6.0] | 0.3 |
| cramped_room | rl2 matched + meliba no-shaping | single | 2 | seen | 26.1 | 25.0 28.9 24.9 30.0 | 22.2 | 21.3 | +2.7 [+1.7, +3.8] | +3.6 [+2.4, +4.7] | -4.0 [-4.8, -3.0] | +3.9 [+2.5, +5.4] | +3.1 [+1.9, +4.4] / +5.2 [+4.0, +6.3] / +4.1 [+2.8, +5.3] | 0.9 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | heldout | 14.3 | 14.4 14.3 23.2 14.3 | 23.5 | 23.0 | -0.2 [-0.5, -0.0] | +0.2 [-0.1, +0.5] | +8.9 [+8.0, +10.0] | +0.0 [+0.0, +0.0] | -0.1 [-0.2, +0.0] / -0.1 [-0.2, +0.0] / -0.0 [-0.2, +0.1] | 0.1 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner all_rounder | single | 0 | seen | 26.5 | 26.9 26.5 21.6 26.6 | 22.0 | 21.5 | -0.4 [-0.8, -0.1] | +0.1 [-0.2, +0.4] | -4.9 [-5.9, -3.8] | +0.2 [-0.2, +0.5] | -0.5 [-0.9, -0.2] / -0.1 [-0.6, +0.5] / +0.2 [-0.3, +0.5] | 0.3 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | heldout | 13.3 | 13.2 13.5 22.8 13.3 | 22.7 | 22.7 | +0.1 [+0.0, +0.2] | +0.0 [-0.1, +0.3] | +9.2 [+8.7, +9.9] | +0.0 [+0.0, +0.0] | +0.1 [+0.0, +0.2] / -0.0 [-0.1, +0.0] / -0.0 [-0.1, +0.0] | 0.1 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner onion_bot | single | 0 | seen | 27.0 | 26.9 27.0 22.7 27.0 | 22.6 | 22.5 | +0.1 [+0.0, +0.2] | +0.2 [+0.0, +0.4] | -4.3 [-5.2, -3.3] | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] / -0.2 [-0.5, +0.2] / +0.2 [-0.2, +0.7] | 0.5 |
| cramped_room | rl2 matched guided class + meliba | streams | 0 | heldout | 31.9 | 31.8 32.7 38.1 31.2 | 37.6 | 37.7 | +0.5 [-0.2, +1.1] | +0.4 [-0.0, +0.8] | +5.4 [+4.4, +6.3] | -0.8 [-1.7, +0.1] | +0.2 [-0.8, +1.2] / +0.5 [-0.6, +1.6] / +1.2 [+0.3, +2.2] | 1.0 |
| cramped_room | rl2 matched guided class + meliba | streams | 0 | seen | 37.3 | 37.8 36.9 37.8 37.7 | 37.1 | 37.0 | +0.7 [-0.2, +1.5] | +0.9 [+0.1, +1.7] | +0.9 [+0.1, +1.8] | +0.3 [-0.2, +0.9] | +0.1 [-0.5, +0.7] / -0.1 [-0.9, +0.7] / -0.3 [-0.9, +0.3] | 0.7 |
| cramped_room | rl2 matched no-shaping | single | 0 | heldout | 14.5 | 14.3 14.2 22.0 14.5 | 21.5 | 22.5 | +0.6 [-0.4, +1.5] | -0.5 [-1.0, +0.0] | +7.8 [+7.1, +8.5] | +0.0 [-0.1, +0.1] | -0.1 [-0.5, +0.3] / +0.5 [+0.1, +1.0] / +0.5 [-0.1, +1.2] | 0.2 |
| cramped_room | rl2 matched no-shaping | single | 0 | seen | 25.9 | 25.2 25.8 21.1 25.5 | 19.6 | 21.2 | +1.5 [+0.3, +2.8] | -0.1 [-0.6, +0.5] | -4.7 [-5.8, -3.5] | -0.4 [-0.8, +0.1] | +0.5 [-0.3, +1.3] / -0.3 [-1.1, +0.5] / +0.2 [-1.0, +1.4] | 0.6 |
| cramped_room | rl2 matched no-shaping fixed partner all_rounder | single | 0 | heldout | 13.9 | 13.8 14.2 23.0 13.9 | 23.2 | 23.1 | -0.2 [-0.6, +0.1] | -0.2 [-0.4, +0.0] | +8.8 [+8.0, +9.7] | +0.0 [+0.0, +0.0] | +0.1 [+0.0, +0.3] / +0.1 [+0.0, +0.3] / +0.2 [-0.0, +0.5] | 0.3 |
| cramped_room | rl2 matched no-shaping fixed partner all_rounder | single | 0 | seen | 27.3 | 27.4 27.9 22.7 27.3 | 22.5 | 22.6 | +0.2 [-0.2, +0.6] | +0.2 [-0.3, +0.6] | -5.2 [-6.2, -3.8] | +0.0 [+0.0, +0.0] | +0.0 [-0.3, +0.3] / -0.1 [-0.3, +0.2] / +0.2 [-0.4, +0.8] | 0.6 |
| cramped_room | rl2 matched no-shaping fixed partner onion_bot | single | 0 | heldout | 13.9 | 14.0 14.0 22.5 13.9 | 22.7 | 22.6 | -0.2 [-0.7, +0.1] | -0.1 [-0.3, +0.0] | +8.5 [+8.1, +8.9] | +0.0 [+0.0, +0.0] | -0.0 [-0.1, +0.0] / +0.0 [-0.1, +0.2] / +0.0 [-0.1, +0.1] | 0.2 |
| cramped_room | rl2 matched no-shaping fixed partner onion_bot | single | 0 | seen | 27.1 | 26.9 27.3 22.3 27.1 | 22.6 | 22.4 | -0.3 [-0.9, +0.1] | -0.2 [-0.4, +0.0] | -5.1 [-5.8, -4.4] | +0.0 [+0.0, +0.0] | -0.1 [-0.4, +0.2] / +0.2 [+0.0, +0.4] / +0.2 [+0.0, +0.5] | 0.5 |
| cramped_room | rppo | streams | 0 | heldout | 15.6 | 13.3 15.2 24.6 15.7 | 21.1 | 25.0 | +3.5 [+1.8, +5.2] | -0.4 [-1.2, +0.3] | +9.5 [+8.3, +10.6] | +0.1 [-0.4, +0.7] | +1.5 [+0.5, +2.5] / +1.7 [+0.8, +2.5] / +2.0 [+0.9, +3.2] | 0.4 |
| cramped_room | rppo | streams | 0 | seen | 26.8 | 23.3 27.9 23.7 26.6 | 20.6 | 23.4 | +3.0 [+1.6, +4.4] | +0.3 [-1.0, +1.5] | -4.2 [-6.1, -2.6] | -0.2 [-0.8, +0.5] | +4.1 [+2.6, +5.5] / +5.1 [+3.8, +6.3] / +4.1 [+2.2, +5.9] | 1.5 |
| cramped_room | rppo no-shaping | single | 0 | heldout | 13.8 | 12.4 14.0 21.5 14.2 | 18.8 | 21.6 | +2.7 [+1.7, +3.7] | -0.1 [-0.7, +0.5] | +7.5 [+6.9, +8.2] | +0.5 [+0.1, +0.8] | +1.9 [+1.0, +2.8] / +2.4 [+1.6, +3.3] / +1.2 [+0.4, +2.2] | 0.6 |
| cramped_room | rppo no-shaping | single | 0 | seen | 24.1 | 22.4 24.8 20.3 26.0 | 18.8 | 20.4 | +1.5 [+0.4, +2.5] | -0.1 [-0.8, +0.6] | -4.5 [-5.3, -3.8] | +1.9 [+1.1, +2.7] | +2.9 [+1.7, +4.1] / +3.7 [+2.4, +5.1] / +3.8 [+2.3, +5.2] | 1.0 |
| cramped_room | rppo no-shaping fixed partner all_rounder | single | 0 | heldout | 13.5 | 13.8 13.8 22.2 13.5 | 22.5 | 22.5 | -0.3 [-0.7, +0.0] | -0.2 [-0.6, +0.1] | +8.5 [+7.8, +9.2] | +0.0 [+0.0, +0.0] | +0.0 [-0.2, +0.2] / +0.1 [+0.0, +0.3] / +0.1 [+0.0, +0.3] | 0.3 |
| cramped_room | rppo no-shaping fixed partner all_rounder | single | 0 | seen | 25.9 | 26.0 26.6 21.5 25.9 | 21.5 | 21.4 | +0.0 [+0.0, +0.0] | +0.1 [+0.0, +0.2] | -5.1 [-6.1, -4.0] | +0.0 [+0.0, +0.0] | +0.1 [+0.0, +0.2] / +0.2 [+0.0, +0.4] / +0.2 [-0.2, +0.5] | 0.5 |
| cramped_room | rppo no-shaping fixed partner onion_bot | single | 0 | heldout | 13.4 | 13.5 13.3 22.5 13.4 | 22.4 | 22.5 | +0.0 [-0.1, +0.2] | +0.0 [+0.0, +0.0] | +9.1 [+8.7, +9.6] | +0.0 [+0.0, +0.0] | -0.0 [-0.1, +0.0] / +0.1 [+0.0, +0.2] / +0.0 [-0.1, +0.1] | 0.1 |
| cramped_room | rppo no-shaping fixed partner onion_bot | single | 0 | seen | 26.9 | 27.0 27.1 22.3 27.0 | 22.3 | 22.3 | +0.0 [+0.0, +0.0] | +0.0 [+0.0, +0.0] | -4.8 [-5.7, -4.0] | +0.1 [+0.0, +0.2] | +0.0 [+0.0, +0.0] / +0.1 [-0.2, +0.3] / +0.2 [-0.2, +0.5] | 0.3 |

</details>



<details markdown="1">
<summary>Interrupted shifts · The trained partner's own row (whole episode, means)</summary>

| layout | agent | seed | trained partner | A A B A carried: episodes 1 to 4 (A is the trained partner) | B fresh | B matched | A-only carried: episodes 1 / 5 / 9 | A-only erased: 1 / 5 / 9 |
|---|---|---|---|---|---|---|---|---|
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner all_rounder | 0 | all_rounder | 200.6 204.4 190.6 196.2 | 192.5 | 197.5 | 200.6 / 207.5 / 201.2 | 200.6 / 208.8 / 201.2 |
| asymm_advantages | rl2 matched + meliba no-shaping fixed partner onion_bot | 0 | onion_bot | 430.0 431.9 31.2 430.0 | 31.2 | 31.2 | 430.0 / 427.5 / 428.8 | 430.0 / 428.1 / 427.5 |
| asymm_advantages | rl2 matched no-shaping fixed partner all_rounder | 0 | all_rounder | 204.4 198.8 193.8 196.2 | 185.6 | 189.4 | 204.4 / 200.6 / 196.2 | 204.4 / 199.4 / 199.4 |
| asymm_advantages | rl2 matched no-shaping fixed partner onion_bot | 0 | onion_bot | 427.5 428.8 31.9 426.9 | 31.2 | 31.9 | 427.5 / 427.5 / 428.8 | 427.5 / 427.5 / 428.8 |
| asymm_advantages | rppo no-shaping fixed partner all_rounder | 0 | all_rounder | 200.6 195.0 193.1 188.8 | 185.6 | 193.8 | 200.6 / 200.6 / 203.8 | 200.6 / 200.0 / 194.4 |
| asymm_advantages | rppo no-shaping fixed partner onion_bot | 0 | onion_bot | 428.8 430.6 31.2 428.8 | 31.9 | 31.9 | 428.8 / 428.1 / 428.1 | 428.8 / 428.1 / 427.5 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner all_rounder | 0 | all_rounder | 181.2 181.2 30.6 181.9 | 30.0 | 28.8 | 181.2 / 182.5 / 183.1 | 181.2 / 185.0 / 184.4 |
| coord_ring | rl2 matched + meliba no-shaping fixed partner onion_bot | 0 | onion_bot | 176.2 177.5 6.9 175.6 | 7.5 | 7.5 | 176.2 / 177.5 / 171.2 | 176.2 / 177.5 / 175.6 |
| coord_ring | rl2 matched no-shaping fixed partner all_rounder | 0 | all_rounder | 146.9 147.5 25.6 145.6 | 25.6 | 23.8 | 146.9 / 149.4 / 149.4 | 146.9 / 150.6 / 146.2 |
| coord_ring | rl2 matched no-shaping fixed partner onion_bot | 0 | onion_bot | 163.8 165.6 5.6 162.5 | 6.2 | 5.6 | 163.8 / 161.9 / 160.6 | 163.8 / 161.9 / 160.6 |
| coord_ring | rppo no-shaping fixed partner all_rounder | 0 | all_rounder | 164.4 159.4 28.1 161.2 | 24.4 | 26.2 | 164.4 / 164.4 / 163.1 | 164.4 / 164.4 / 165.6 |
| coord_ring | rppo no-shaping fixed partner onion_bot | 0 | onion_bot | 0.0 0.0 0.0 0.0 | 0.0 | 0.0 | 0.0 / 0.0 / 0.0 | 0.0 / 0.0 / 0.0 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner all_rounder | 0 | all_rounder | 90.6 88.8 0.0 87.5 | 0.0 | 0.0 | 90.6 / 89.4 / 91.2 | 90.6 / 91.9 / 93.1 |
| counter_circuit | rl2 matched + meliba no-shaping fixed partner onion_bot | 0 | onion_bot | 0.0 0.0 0.0 0.0 | 0.0 | 0.0 | 0.0 / 0.0 / 0.0 | 0.0 / 0.0 / 0.0 |
| counter_circuit | rl2 matched no-shaping fixed partner all_rounder | 0 | all_rounder | 75.6 78.8 0.0 75.6 | 0.0 | 0.0 | 75.6 / 75.0 / 75.6 | 75.6 / 75.0 / 74.4 |
| counter_circuit | rl2 matched no-shaping fixed partner onion_bot | 0 | onion_bot | 0.0 0.0 0.6 0.0 | 0.6 | 1.2 | 0.0 / 0.0 / 0.0 | 0.0 / 0.0 / 0.0 |
| counter_circuit | rppo no-shaping fixed partner all_rounder | 0 | all_rounder | 79.4 79.4 0.0 75.6 | 0.0 | 0.0 | 79.4 / 77.5 / 78.8 | 79.4 / 78.8 / 76.2 |
| counter_circuit | rppo no-shaping fixed partner onion_bot | 0 | onion_bot | 0.0 0.0 0.0 0.0 | 0.6 | 0.6 | 0.0 / 0.0 / 0.0 | 0.0 / 0.0 / 0.0 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner all_rounder | 0 | all_rounder | 211.2 216.9 209.4 213.1 | 209.4 | 211.2 | 211.2 / 213.8 / 211.9 | 211.2 / 215.0 / 213.8 |
| cramped_room | rl2 matched + meliba no-shaping fixed partner onion_bot | 0 | onion_bot | 220.0 219.4 36.2 218.8 | 35.6 | 36.9 | 220.0 / 219.4 / 219.4 | 220.0 / 218.8 / 219.4 |
| cramped_room | rl2 matched no-shaping fixed partner all_rounder | 0 | all_rounder | 211.9 215.6 214.4 213.8 | 213.8 | 214.4 | 211.9 / 213.1 / 213.8 | 211.9 / 213.1 / 211.9 |
| cramped_room | rl2 matched no-shaping fixed partner onion_bot | 0 | onion_bot | 218.1 218.8 36.9 219.4 | 36.2 | 36.9 | 218.1 / 219.4 / 218.1 | 218.1 / 219.4 / 218.1 |
| cramped_room | rppo no-shaping fixed partner all_rounder | 0 | all_rounder | 210.0 215.0 213.8 213.8 | 214.4 | 213.8 | 210.0 / 211.2 / 211.9 | 210.0 / 212.5 / 210.6 |
| cramped_room | rppo no-shaping fixed partner onion_bot | 0 | onion_bot | 220.0 219.4 38.8 218.8 | 39.4 | 38.1 | 220.0 / 219.4 / 218.8 | 220.0 / 219.4 / 218.8 |

</details>

[Download the CSV](/assets/returning-partners/tables/october-complete-evaluations.csv) for all 3,768 archived evaluation rows across both scoring windows.

[Download the CSV](/assets/returning-partners/tables/october-training-runs.csv) for the 283 full training configurations. Blank fields mean the run configuration uses a different recipe or omits the field. Closed-form and scripted controllers have no policy-training budget.

## What did a different training schedule buy?

We ran three further checks in late October. One put explicit returns into training. Another shortened each training lifetime to three episodes. A third gave the mixed-lifetime MeLIBA cook three times the budget on two layouts, 3,204 PPO updates or 104,988,672 steps per fit. In the cramped kitchen its first-meeting score rose from 89.9 to 144.1 and it still gained 9.6 more from carrying memory on returns than on matched first meetings. More competence made the memory question possible to ask again. It did not guarantee a larger return-specific gain.


<details markdown="1">
<summary>Returns in training and shorter lifetimes · held-out partners</summary>

| layout | agent | training | first meeting | familiarity gain L | return gain G | carried - erased (return) | carried - erased (new partner) | partner-specific part | drop vs fresh B | drop vs matched B | adaptation 2 / 5 / 9 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cramped_room | recurrent PPO | returns in training | 81.8 | +4.1 | +4.0 | +25.3 | +21.3 | +4.0 | +31.0 | +3.6 | +13.7 / +17.7 / +20.8 |
| cramped_room | recurrent PPO | twin (63) | 80.6 | +2.4 | +5.2 | +10.4 | +5.2 | +5.2 | +1.5 | -3.8 | +5.6 / +15.5 / +9.5 |
| cramped_room | RL-squared | returns in training | 75.9 | +1.6 | +1.4 | +10.4 | +9.0 | +1.4 | +15.0 | -7.2 | +13.3 / +14.2 / +15.7 |
| cramped_room | RL-squared | twin (63) | 80.2 | -0.0 | +0.1 | +3.7 | +3.6 | +0.1 | +1.6 | -1.9 | +2.0 / +7.3 / +5.9 |
| cramped_room | MeLIBA | returns in training | 101.2 | +10.0 | +1.4 | -1.2 | -2.6 | +1.4 | -9.2 | -1.3 | +6.5 / +12.7 / +9.5 |
| cramped_room | MeLIBA | twin (63) | 89.9 | +7.3 | +13.8 | +11.5 | -2.3 | +13.8 | -12.7 | -3.8 | +13.0 / +14.9 / +15.5 |
| cramped_room | MeLIBA | 3-episode lifetimes | 101.6 | -5.8 | -0.7 | -6.5 | -5.8 | -0.7 | -47.2 | -10.5 | +0.2 / -5.7 / -12.2 |
| asymm_advantages | recurrent PPO | returns in training | 121.6 | -1.3 | -0.3 | +12.2 | +12.6 | -0.4 | +6.4 | +1.3 | +11.2 / +11.0 / +12.5 |
| asymm_advantages | recurrent PPO | twin (63) | 123.7 | -2.0 | -1.2 | +9.2 | +10.3 | -1.1 | +3.9 | +1.6 | -0.9 / +9.2 / +6.2 |
| asymm_advantages | RL-squared | returns in training | 126.4 | -1.5 | -0.5 | +12.0 | +12.4 | -0.4 | +5.5 | -0.4 | +2.4 / +10.4 / +9.8 |
| asymm_advantages | RL-squared | twin (63) | 129.3 | -1.0 | -2.2 | +3.9 | +6.1 | -2.2 | +7.6 | +0.7 | -6.6 / +3.6 / +6.7 |
| asymm_advantages | MeLIBA | returns in training | 142.0 | +3.5 | +0.7 | -3.0 | -3.7 | +0.7 | -3.8 | +0.4 | -0.9 / -0.2 / -0.2 |
| asymm_advantages | MeLIBA | twin (63) | 130.1 | +13.4 | +15.5 | +10.9 | -4.6 | +15.5 | -6.7 | +0.2 | +8.8 / +14.4 / +11.6 |
| asymm_advantages | MeLIBA | 3-episode lifetimes | 134.7 | -0.3 | +8.9 | -2.6 | -11.5 | +8.9 | -14.6 | -1.8 | +0.0 / -5.5 / -12.4 |

</details>



<details markdown="1">
<summary>Returns in training and shorter lifetimes · seen partners</summary>

| layout | agent | training | first meeting | familiarity gain L | return gain G | carried - erased (return) | carried - erased (new partner) |
|---|---|---|---|---|---|---|---|
| cramped_room | recurrent PPO | returns in training | 135.3 | -2.5 | -3.8 | +32.7 | +36.5 |
| cramped_room | recurrent PPO | twin (63) | 135.2 | +3.6 | +3.4 | | |
| cramped_room | RL-squared | returns in training | 128.4 | -1.1 | -2.2 | +19.3 | +21.5 |
| cramped_room | RL-squared | twin (63) | 138.8 | -1.6 | -1.9 | | |
| cramped_room | MeLIBA | returns in training | 153.3 | -0.9 | -1.3 | +2.3 | +3.6 |
| cramped_room | MeLIBA | twin (63) | 131.3 | +15.4 | +17.8 | | |
| cramped_room | MeLIBA | 3-episode lifetimes | 123.4 | +16.3 | +20.4 | -10.5 | -30.9 |
| asymm_advantages | recurrent PPO | returns in training | 136.0 | +2.0 | +1.2 | +11.3 | +10.1 |
| asymm_advantages | recurrent PPO | twin (63) | 129.0 | +0.9 | +0.6 | | |
| asymm_advantages | RL-squared | returns in training | 134.8 | -1.6 | -0.9 | +7.3 | +8.2 |
| asymm_advantages | RL-squared | twin (63) | 136.6 | -2.0 | +1.3 | | |
| asymm_advantages | MeLIBA | returns in training | 146.9 | +0.9 | -0.2 | -1.1 | -0.9 |
| asymm_advantages | MeLIBA | twin (63) | 136.6 | +6.7 | +9.7 | | |
| asymm_advantages | MeLIBA | 3-episode lifetimes | 132.4 | +7.3 | +11.4 | -6.2 | -17.7 |

</details>



<details markdown="1">
<summary>Longer training · held-out partners</summary>

| layout | agent | training | first meeting | familiarity gain L | return gain G | carried - erased (return) | carried - erased (new partner) | partner-specific part | drop vs fresh B | drop vs matched B | adaptation 2 / 5 / 9 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cramped_room | MeLIBA | 105M | 144.1 | +3.3 | +9.6 | +19.0 | +9.4 | +9.6 | -19.2 | +1.2 | +21.5 / +18.7 / +21.4 |
| cramped_room | MeLIBA | twin (63) | 89.9 | +7.3 | +13.8 | +11.5 | -2.3 | +13.8 | -12.7 | -3.8 | +13.0 / +14.9 / +15.5 |
| asymm_advantages | MeLIBA | 105M | 212.7 | +29.7 | +32.2 | +11.7 | -20.5 | +32.2 | -5.3 | -10.6 | +8.6 / +13.5 / +10.7 |
| asymm_advantages | MeLIBA | twin (63) | 130.1 | +13.4 | +15.5 | +10.9 | -4.6 | +15.5 | -6.7 | +0.2 | +8.8 / +14.4 / +11.6 |

</details>



<details markdown="1">
<summary>Longer training · seen partners</summary>

| layout | agent | training | first meeting | familiarity gain L | return gain G | carried - erased (return) | carried - erased (new partner) |
|---|---|---|---|---|---|---|---|
| cramped_room | MeLIBA | 105M | 161.0 | +13.5 | +17.7 | +5.3 | -12.4 |
| cramped_room | MeLIBA | twin (63) | 131.3 | +15.4 | +17.8 | | |
| asymm_advantages | MeLIBA | 105M | 203.8 | +16.3 | +14.2 | +10.5 | -3.7 |
| asymm_advantages | MeLIBA | twin (63) | 136.6 | +6.7 | +9.7 | | |

</details>

### Sources and further reading

October 24 Friday comparison, switch report and complete evaluation export, followed by the October 29 schedule ablations. For policy reuse through a library of teammate models, see [Barrett et al., Making friends on the fly](https://www.cs.utexas.edu/~pstone/Papers/bib2html-links/AIJ16-Barrett.pdf). [The 24 specialist fits and every cast member](/blog/returning-partners/one-partner-four-kitchens/).
