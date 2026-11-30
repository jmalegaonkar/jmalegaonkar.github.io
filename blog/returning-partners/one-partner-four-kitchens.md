---
layout: post
title: "One partner, four kitchens, eleven visitors"
permalink: /blog/returning-partners/one-partner-four-kitchens/
---

One question Eugene asked in October was what a cook would do if it had trained with just one other person its whole life. Suppose that person always fills the pots. A cook who learns to fetch plates and deliver soup can have a terrific reunion just by walking straight back to the plate rack. We wanted to see what happened on the shift in between.

We trained one set of cooks with **onion_bot**, the ingredient specialist. We trained a second set with **all_rounder**, who could do the whole job. Each cook spent its entire training run in one kitchen with one partner. Then we froze its weights and invited each of eleven partners in for a shift. The two training partners are among those eleven. This gave us a way to look at an entire row of a cook’s working relationships before trying to explain one reunion.

## What each cook learned from

The kitchen reset every 400 steps. Recurrent memory survived across the nine games in a training lifetime and cleared at the end. The cook saw two cells in each direction. Its team earned 20 points for a correct delivery and lost 20 for a wrong one. Nobody demonstrated the job or rewarded intermediate actions.

All three models had a convolutional encoder, a 128-unit recurrent policy and policy and value heads. Recurrent PPO saw the current observation. RL² also saw its preceding action, the reward and an episode-start flag. Our MeLIBA variant added a 64-unit recurrent model with a 32-dimensional latent representation trained to predict the partner’s actions. Its belief about what the partner would do was an extra input to the policy.

Each fit requested **35 million environment steps**. With 256 parallel kitchens and 128-step rollouts, 1,068 updates gave 34,996,224 actual steps. PPO used four epochs, four minibatches, learning rate 0.00025, discount 0.99, GAE 0.95, clip 0.2, entropy coefficient 0.01 and gradient-norm cap 0.25. Four layouts, two training partners and three models gave **24 fits**, all at training seed 0. The 32 evaluation draws per cell measure variation in playing the game. A ranking across independent training seeds would require more fits.

## Who came to the kitchen?

| Test partner | Routine |
| --- | --- |
| onion_bot | Fills pots with ingredients |
| deliver_bot | Plates and delivers cooked soup |
| all_rounder | Can do the whole job |
| lefty | Prefers the left side |
| righty | Prefers the right side |
| hoarder | Leaves ingredients on counters |
| plater | Leaves plates on counters |
| soup_snatcher | Holds finished soup |
| shadow | Stays close to our cook |
| loner | Keeps its distance |
| passer | Passes items across counters |

## Every first meeting

Each cell is mean team points over 32 fresh 400-step games, with memory empty at the start. Read across one row to see how differently trained cooks did with the same visitor. The left three learned alongside onion_bot and the next three alongside all_rounder. The last column is the best scripted response in the reference library for that visitor. A learned cook can exceed it.

### Asymmetric advantages

| Visitor | Onion PPO | Onion RL² | Onion MeLIBA | Rounder PPO | Rounder RL² | Rounder MeLIBA | Scripted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| onion_bot | 431.9 | 428.8 | 431.2 | 396.2 | 381.9 | 396.9 | 403.8 |
| deliver_bot | 28.1 | 30.6 | 29.4 | 31.9 | 32.5 | 31.2 | 208.8 |
| all_rounder | 195.6 | 190.0 | 201.9 | 201.9 | 200.6 | 207.5 | 222.5 |
| lefty | 155.0 | 98.8 | 185.6 | 144.4 | 136.9 | 148.1 | 190.0 |
| righty | 193.8 | 161.9 | 208.8 | 186.9 | 190.0 | 192.5 | 205.0 |
| hoarder | 188.8 | 188.8 | 184.4 | 194.4 | 201.2 | 201.2 | 249.4 |
| plater | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 128.1 |
| soup_snatcher | 2.5 | 5.6 | 0.0 | 5.6 | 4.4 | 5.0 | 118.1 |
| shadow | 106.2 | 42.5 | 168.8 | 102.5 | 103.1 | 119.4 | 178.1 |
| loner | 202.5 | 178.8 | 242.5 | 196.9 | 203.8 | 188.1 | 230.0 |
| passer | 10.6 | 19.4 | 3.8 | 23.1 | 10.6 | 26.9 | 133.8 |

### Cramped room

| Visitor | Onion PPO | Onion RL² | Onion MeLIBA | Rounder PPO | Rounder RL² | Rounder MeLIBA | Scripted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| onion_bot | 219.4 | 218.8 | 220.0 | 215.0 | 217.5 | 218.1 | 128.1 |
| deliver_bot | 40.6 | 35.6 | 38.1 | 50.0 | 53.1 | 43.8 | 120.6 |
| all_rounder | 153.1 | 161.9 | 153.1 | 214.4 | 213.1 | 214.4 | 114.4 |
| lefty | 217.5 | 215.6 | 216.9 | 214.4 | 211.9 | 211.9 | 128.8 |
| righty | 218.1 | 217.5 | 217.5 | 214.4 | 215.6 | 215.6 | 113.8 |
| hoarder | 39.4 | 55.6 | 13.1 | 68.8 | 70.0 | 80.6 | 37.5 |
| plater | 10.0 | 14.4 | 3.1 | 11.2 | 10.6 | 11.2 | 46.9 |
| soup_snatcher | 20.0 | 20.0 | 20.0 | 9.4 | 21.9 | 5.6 | 29.4 |
| shadow | 128.1 | 165.6 | 128.1 | 201.2 | 197.5 | 201.2 | 124.4 |
| loner | 70.0 | 105.0 | 78.8 | 210.0 | 211.2 | 214.4 | 116.2 |
| passer | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 35.0 |

### Coordination ring

| Visitor | Onion PPO | Onion RL² | Onion MeLIBA | Rounder PPO | Rounder RL² | Rounder MeLIBA | Scripted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| onion_bot | 0.0 | 166.2 | 178.1 | 0.0 | 0.0 | 0.0 | 64.4 |
| deliver_bot | 0.0 | 8.1 | 8.8 | 65.0 | 8.8 | 100.0 | 77.5 |
| all_rounder | 0.0 | 130.0 | 135.6 | 162.5 | 143.1 | 185.6 | 69.4 |
| lefty | 0.0 | 115.6 | 104.4 | 161.9 | 139.4 | 186.2 | 65.6 |
| righty | 0.0 | 178.1 | 195.0 | 18.1 | 20.6 | 24.4 | 75.0 |
| hoarder | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 40.6 |
| plater | 0.0 | 0.0 | 0.0 | 3.1 | 0.0 | 3.8 | 45.6 |
| soup_snatcher | 0.0 | 0.0 | 4.4 | 0.0 | 0.0 | 0.0 | 25.6 |
| shadow | 0.0 | 89.4 | 70.0 | 120.0 | 103.8 | 153.1 | 60.6 |
| loner | 0.0 | 155.6 | 151.2 | 155.6 | 134.4 | 187.5 | 68.8 |
| passer | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 35.6 |

### Counter circuit

| Visitor | Onion PPO | Onion RL² | Onion MeLIBA | Rounder PPO | Rounder RL² | Rounder MeLIBA | Scripted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| onion_bot | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 66.2 |
| deliver_bot | 0.0 | 0.0 | 0.0 | 1.9 | 5.0 | 7.5 | 65.0 |
| all_rounder | 7.5 | 10.6 | 6.2 | 76.9 | 78.8 | 89.4 | 83.8 |
| lefty | 5.0 | 16.9 | 6.2 | 83.8 | 70.0 | 97.5 | 81.2 |
| righty | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 70.0 |
| hoarder | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 49.4 |
| plater | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 20.6 |
| soup_snatcher | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 20.0 |
| shadow | 0.6 | 0.0 | 0.0 | 64.4 | 21.2 | 51.9 | 63.8 |
| loner | 5.6 | 13.8 | 7.5 | 78.1 | 77.5 | 93.8 | 103.8 |
| passer | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 37.5 |

[Download the CSV](/assets/returning-partners/tables/october-specialist-cast.csv) with unrounded means, intervals and early scores.

On the coordination ring, the plain recurrent cook trained with onion_bot earned zero with its own training partner. The two models with feedback learned to get soup out in that same pairing. On the counter circuit all three onion-trained cooks earned zero with onion_bot. On the asymmetric layout even cooks trained with the generalist did well with the onion specialist. These kitchens offered quite different opportunities to learn a division of labor. An average across layouts would bury that difference.

## What happened on the interrupted shift?

A was the training partner. In each evaluation we played A, A, a designated substitute B, and A again. The cook kept its memory. We also measured B from an empty start, and B at the same position after time spent with another partner. Comparing the interrupted shift with those two controls tells us whether earlier time with A *cost* the substitute anything. All six score columns use whole games.

| Layout | A | Model | A first | A repeat | B after A | A returns | B fresh | B matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Asymmetric advantages | onion_bot | Recurrent PPO | 428.8 | 430.6 | 31.2 | 428.8 | 31.9 | 31.9 |
| Asymmetric advantages | onion_bot | RL² | 427.5 | 428.8 | 31.9 | 426.9 | 31.2 | 31.9 |
| Asymmetric advantages | onion_bot | MeLIBA | 430.0 | 431.9 | 31.2 | 430.0 | 31.2 | 31.2 |
| Asymmetric advantages | all_rounder | Recurrent PPO | 200.6 | 195.0 | 193.1 | 188.8 | 185.6 | 193.8 |
| Asymmetric advantages | all_rounder | RL² | 204.4 | 198.8 | 193.8 | 196.2 | 185.6 | 189.4 |
| Asymmetric advantages | all_rounder | MeLIBA | 200.6 | 204.4 | 190.6 | 196.2 | 192.5 | 197.5 |
| Cramped room | onion_bot | Recurrent PPO | 220.0 | 219.4 | 38.8 | 218.8 | 39.4 | 38.1 |
| Cramped room | onion_bot | RL² | 218.1 | 218.8 | 36.9 | 219.4 | 36.2 | 36.9 |
| Cramped room | onion_bot | MeLIBA | 220.0 | 219.4 | 36.2 | 218.8 | 35.6 | 36.9 |
| Cramped room | all_rounder | Recurrent PPO | 210.0 | 215.0 | 213.8 | 213.8 | 214.4 | 213.8 |
| Cramped room | all_rounder | RL² | 211.9 | 215.6 | 214.4 | 213.8 | 213.8 | 214.4 |
| Cramped room | all_rounder | MeLIBA | 211.2 | 216.9 | 209.4 | 213.1 | 209.4 | 211.2 |
| Coordination ring | onion_bot | Recurrent PPO | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Coordination ring | onion_bot | RL² | 163.8 | 165.6 | 5.6 | 162.5 | 6.2 | 5.6 |
| Coordination ring | onion_bot | MeLIBA | 176.2 | 177.5 | 6.9 | 175.6 | 7.5 | 7.5 |
| Coordination ring | all_rounder | Recurrent PPO | 164.4 | 159.4 | 28.1 | 161.2 | 24.4 | 26.2 |
| Coordination ring | all_rounder | RL² | 146.9 | 147.5 | 25.6 | 145.6 | 25.6 | 23.8 |
| Coordination ring | all_rounder | MeLIBA | 181.2 | 181.2 | 30.6 | 181.9 | 30.0 | 28.8 |
| Counter circuit | onion_bot | Recurrent PPO | 0.0 | 0.0 | 0.0 | 0.0 | 0.6 | 0.6 |
| Counter circuit | onion_bot | RL² | 0.0 | 0.0 | 0.6 | 0.0 | 0.6 | 1.2 |
| Counter circuit | onion_bot | MeLIBA | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Counter circuit | all_rounder | Recurrent PPO | 79.4 | 79.4 | 0.0 | 75.6 | 0.0 | 0.0 |
| Counter circuit | all_rounder | RL² | 75.6 | 78.8 | 0.0 | 75.6 | 0.0 | 0.0 |
| Counter circuit | all_rounder | MeLIBA | 90.6 | 88.8 | 0.0 | 87.5 | 0.0 | 0.0 |

[Download the CSV](/assets/returning-partners/tables/october-specialist-switch.csv)

The asymmetric onion-trained PPO cook went from about 431 on its second shift with A to 31 with B, then back to 429 with A. B also scored about 32 from a fresh start. The spectacular-looking rebound says much more about what the cook could do with each partner than about what it recalled.

### Nine consecutive shifts with A

These games keep A throughout. Each model plays the same draws with memory either carried across games or cleared at each game boundary. The columns give points on visits 1 through 9.

<details markdown="1">
<summary>All 48 repeated-visit curves</summary>

| Layout | A | Model | Memory at boundary | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Asymmetric advantages | onion_bot | Recurrent PPO | keep | 428.8 | 430.6 | 428.8 | 428.8 | 428.1 | 430.0 | 425.0 | 428.8 | 428.1 |
| Asymmetric advantages | onion_bot | Recurrent PPO | wipe | 428.8 | 430.6 | 428.8 | 428.8 | 428.1 | 430.0 | 425.0 | 429.4 | 427.5 |
| Asymmetric advantages | onion_bot | RL² | keep | 427.5 | 428.8 | 426.9 | 426.9 | 427.5 | 427.5 | 423.8 | 428.1 | 428.8 |
| Asymmetric advantages | onion_bot | RL² | wipe | 427.5 | 428.8 | 426.9 | 427.5 | 427.5 | 428.1 | 421.9 | 426.9 | 428.8 |
| Asymmetric advantages | onion_bot | MeLIBA | keep | 430.0 | 431.9 | 429.4 | 430.0 | 427.5 | 429.4 | 424.4 | 429.4 | 428.8 |
| Asymmetric advantages | onion_bot | MeLIBA | wipe | 430.0 | 431.9 | 428.1 | 430.0 | 428.1 | 429.4 | 423.8 | 429.4 | 427.5 |
| Asymmetric advantages | all_rounder | Recurrent PPO | keep | 200.6 | 195.0 | 206.9 | 195.0 | 200.6 | 203.1 | 200.0 | 211.2 | 203.8 |
| Asymmetric advantages | all_rounder | Recurrent PPO | wipe | 200.6 | 196.2 | 204.4 | 192.5 | 200.0 | 202.5 | 198.8 | 199.4 | 194.4 |
| Asymmetric advantages | all_rounder | RL² | keep | 204.4 | 198.8 | 209.4 | 196.2 | 200.6 | 201.9 | 202.5 | 208.1 | 196.2 |
| Asymmetric advantages | all_rounder | RL² | wipe | 204.4 | 197.5 | 208.1 | 193.8 | 199.4 | 205.0 | 195.6 | 206.2 | 199.4 |
| Asymmetric advantages | all_rounder | MeLIBA | keep | 200.6 | 204.4 | 205.0 | 198.1 | 207.5 | 206.2 | 198.8 | 210.6 | 201.2 |
| Asymmetric advantages | all_rounder | MeLIBA | wipe | 200.6 | 205.6 | 208.8 | 201.9 | 208.8 | 199.4 | 200.0 | 211.9 | 201.2 |
| Cramped room | onion_bot | Recurrent PPO | keep | 220.0 | 219.4 | 217.5 | 218.8 | 219.4 | 219.4 | 218.8 | 218.8 | 218.8 |
| Cramped room | onion_bot | Recurrent PPO | wipe | 220.0 | 219.4 | 217.5 | 218.8 | 219.4 | 219.4 | 218.8 | 218.8 | 218.8 |
| Cramped room | onion_bot | RL² | keep | 218.1 | 218.8 | 217.5 | 220.0 | 219.4 | 220.0 | 218.1 | 218.8 | 218.1 |
| Cramped room | onion_bot | RL² | wipe | 218.1 | 218.8 | 217.5 | 220.0 | 219.4 | 220.0 | 218.8 | 218.8 | 218.1 |
| Cramped room | onion_bot | MeLIBA | keep | 220.0 | 219.4 | 218.8 | 218.8 | 219.4 | 219.4 | 217.5 | 220.0 | 219.4 |
| Cramped room | onion_bot | MeLIBA | wipe | 220.0 | 219.4 | 218.8 | 219.4 | 218.8 | 219.4 | 217.5 | 219.4 | 219.4 |
| Cramped room | all_rounder | Recurrent PPO | keep | 210.0 | 215.0 | 210.6 | 213.8 | 211.2 | 208.1 | 210.6 | 209.4 | 211.9 |
| Cramped room | all_rounder | Recurrent PPO | wipe | 210.0 | 213.8 | 211.2 | 213.1 | 212.5 | 208.8 | 210.0 | 209.4 | 210.6 |
| Cramped room | all_rounder | RL² | keep | 211.9 | 215.6 | 208.8 | 213.8 | 213.1 | 208.1 | 213.1 | 211.9 | 213.8 |
| Cramped room | all_rounder | RL² | wipe | 211.9 | 215.6 | 212.5 | 212.5 | 213.1 | 208.8 | 212.5 | 211.2 | 211.9 |
| Cramped room | all_rounder | MeLIBA | keep | 211.2 | 216.9 | 213.1 | 213.1 | 213.8 | 210.6 | 216.9 | 211.2 | 211.9 |
| Cramped room | all_rounder | MeLIBA | wipe | 211.2 | 216.9 | 212.5 | 213.1 | 215.0 | 211.9 | 215.6 | 211.2 | 213.8 |
| Coordination ring | onion_bot | Recurrent PPO | keep | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Coordination ring | onion_bot | Recurrent PPO | wipe | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Coordination ring | onion_bot | RL² | keep | 163.8 | 165.6 | 162.5 | 161.9 | 161.9 | 163.8 | 159.4 | 165.0 | 160.6 |
| Coordination ring | onion_bot | RL² | wipe | 163.8 | 165.0 | 163.1 | 163.1 | 161.9 | 163.1 | 159.4 | 165.6 | 160.6 |
| Coordination ring | onion_bot | MeLIBA | keep | 176.2 | 177.5 | 175.0 | 175.6 | 177.5 | 175.0 | 177.5 | 176.2 | 171.2 |
| Coordination ring | onion_bot | MeLIBA | wipe | 176.2 | 181.2 | 175.0 | 176.9 | 177.5 | 176.2 | 176.2 | 174.4 | 175.6 |
| Coordination ring | all_rounder | Recurrent PPO | keep | 164.4 | 159.4 | 163.8 | 163.1 | 164.4 | 164.4 | 162.5 | 165.6 | 163.1 |
| Coordination ring | all_rounder | Recurrent PPO | wipe | 164.4 | 161.2 | 164.4 | 161.9 | 164.4 | 166.2 | 162.5 | 162.5 | 165.6 |
| Coordination ring | all_rounder | RL² | keep | 146.9 | 147.5 | 144.4 | 146.9 | 149.4 | 147.5 | 150.0 | 148.8 | 149.4 |
| Coordination ring | all_rounder | RL² | wipe | 146.9 | 146.2 | 145.6 | 148.1 | 150.6 | 147.5 | 148.8 | 150.0 | 146.2 |
| Coordination ring | all_rounder | MeLIBA | keep | 181.2 | 181.2 | 184.4 | 182.5 | 182.5 | 180.6 | 182.5 | 182.5 | 183.1 |
| Coordination ring | all_rounder | MeLIBA | wipe | 181.2 | 183.1 | 185.6 | 178.8 | 185.0 | 182.5 | 181.9 | 182.5 | 184.4 |
| Counter circuit | onion_bot | Recurrent PPO | keep | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Counter circuit | onion_bot | Recurrent PPO | wipe | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Counter circuit | onion_bot | RL² | keep | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Counter circuit | onion_bot | RL² | wipe | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Counter circuit | onion_bot | MeLIBA | keep | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Counter circuit | onion_bot | MeLIBA | wipe | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Counter circuit | all_rounder | Recurrent PPO | keep | 79.4 | 79.4 | 78.1 | 78.8 | 77.5 | 78.1 | 78.1 | 76.2 | 78.8 |
| Counter circuit | all_rounder | Recurrent PPO | wipe | 79.4 | 77.5 | 75.6 | 77.5 | 78.8 | 78.1 | 79.4 | 76.9 | 76.2 |
| Counter circuit | all_rounder | RL² | keep | 75.6 | 78.8 | 74.4 | 75.0 | 75.0 | 77.5 | 74.4 | 75.0 | 75.6 |
| Counter circuit | all_rounder | RL² | wipe | 75.6 | 77.5 | 75.0 | 76.2 | 75.0 | 75.6 | 73.8 | 73.8 | 74.4 |
| Counter circuit | all_rounder | MeLIBA | keep | 90.6 | 88.8 | 90.0 | 91.2 | 89.4 | 91.9 | 88.1 | 90.0 | 91.2 |
| Counter circuit | all_rounder | MeLIBA | wipe | 90.6 | 90.0 | 88.1 | 88.8 | 91.9 | 87.5 | 90.0 | 91.2 | 93.1 |

</details>

[Download the CSV](/assets/returning-partners/tables/october-specialist-repeat.csv)

## What if training itself included strangers?

In a sister experiment we drew a partner for each nine-game lifetime. That change let a cook learn that one week’s job might differ from the next. We kept the 35-million-step budget. We tested on held-out partners and compared the benefit of carrying memory on a return with the benefit on an equally late first meeting. A warm start can help either person. In the cramped kitchen, MeLIBA’s extra benefit on returns was 13.8, 20.9 and 11.2 points across three seeds. The substitute also paid for that persistence. The cost ranged from 12.7 to 28.8 points.

The first table covers the seed-0 sweep. In the archive’s notation L is repeat minus first and G is return minus first. The second table adds the replicated MeLIBA fits. Intervals in each row describe evaluation draws for that trained cook.

| layout | agent | first | repeat | return | L | G | carried - erased, return | carried - erased, new partner | drop vs fresh B | adaptation 2 / 5 / 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| cramped_room | recurrent PPO | 80.6 | 83.0 | 85.8 | +2.4 [+1.1, +3.6] | +5.2 [+3.9, +6.6] | +10.4 [+8.5, +12.5] | +5.2 [+3.3, +7.3] | +1.5 [-2.4, +6.0] | +5.6 / +15.5 / +9.5 |
| cramped_room | RL-squared | 80.2 | 80.2 | 80.3 | -0.0 [-1.0, +0.8] | +0.1 [-0.7, +0.9] | +3.7 [+2.2, +5.2] | +3.6 [+2.1, +5.1] | +1.6 [-1.9, +5.3] | +2.0 / +7.3 / +5.9 |
| cramped_room | MeLIBA | 89.9 | 97.2 | 103.7 | +7.3 [+4.8, +9.8] | +13.8 [+11.1, +16.6] | +11.5 [+8.3, +14.3] | -2.3 [-5.4, +0.6] | -12.7 [-17.7, -7.6] | +13.0 / +14.9 / +15.5 |
| asymm_advantages | recurrent PPO | 123.7 | 121.7 | 122.5 | -2.0 [-3.8, -0.0] | -1.2 [-2.5, +0.2] | +9.2 [+6.1, +12.1] | +10.3 [+7.5, +13.2] | +3.9 [-0.6, +8.3] | -0.9 / +9.2 / +6.2 |
| asymm_advantages | RL-squared | 129.3 | 128.3 | 127.1 | -1.0 [-2.8, +0.8] | -2.2 [-4.5, -0.0] | +3.9 [+2.2, +5.5] | +6.1 [+4.1, +8.2] | +7.6 [+2.8, +12.1] | -6.6 / +3.6 / +6.7 |
| asymm_advantages | MeLIBA | 130.1 | 143.5 | 145.6 | +13.4 [+10.5, +16.6] | +15.5 [+12.1, +20.2] | +10.9 [+9.1, +12.8] | -4.6 [-9.5, -0.6] | -6.7 [-10.6, -2.8] | +8.8 / +14.4 / +11.6 |
| coord_ring | recurrent PPO | 19.7 | 20.4 | 20.7 | +0.8 [-1.0, +2.5] | +1.0 [-0.5, +2.5] | +8.7 [+6.9, +10.5] | +7.7 [+5.5, +10.0] | +1.2 [-1.7, +3.9] | +7.2 / +8.3 / +8.2 |
| coord_ring | RL-squared | 1.1 | 1.4 | 1.6 | +0.2 [-0.3, +0.9] | +0.5 [-0.0, +1.0] | +1.5 [+1.0, +1.9] | +1.0 [+0.6, +1.4] | +2.8 [+1.0, +4.5] | +0.3 / +1.6 / +1.7 |
| coord_ring | MeLIBA | 44.3 | 44.0 | 44.9 | -0.3 [-1.3, +0.7] | +0.6 [-0.2, +1.4] | +0.0 [-0.8, +0.8] | -0.6 [-1.4, +0.3] | -5.5 [-7.0, -4.0] | +0.0 / +0.1 / +1.2 |
| counter_circuit | all three | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | +0.5 to +2.1 | 0.0 |

| layout, seed | first | repeat | return | L | G | carried - erased, return | carried - erased, new partner | specific | drop vs fresh B | drop vs matched B | adaptation 2 / 5 / 9 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cramped_room 0 | 89.9 | 97.2 | 103.7 | +7.3 [+4.8, +9.8] | +13.8 [+11.1, +16.6] | +11.5 [+8.3, +14.3] | -2.3 [-5.4, +0.6] | +13.8 | -12.7 [-17.7, -7.6] | -3.8 [-8.0, +0.1] | +13.0 / +14.9 / +15.5 |
| cramped_room 1 | 84.3 | 91.3 | 105.2 | +7.0 [+3.7, +10.5] | +20.9 [+18.0, +23.8] | +24.9 [+21.8, +28.0] | +4.0 [+1.6, +6.5] | +20.9 | -28.8 [-33.6, -23.5] | -14.4 [-19.3, -9.3] | +18.2 / +23.5 / +24.7 |
| cramped_room 2 | 91.0 | 98.2 | 102.2 | +7.2 [+4.7, +9.7] | +11.2 [+8.6, +13.8] | +16.9 [+14.5, +19.4] | +5.7 [+3.1, +8.2] | +11.2 | -15.8 [-20.7, -11.1] | -8.0 [-13.5, -2.6] | +15.0 / +14.6 / +17.9 |
| asymm_advantages 0 | 130.1 | 143.5 | 145.6 | +13.4 [+10.5, +16.6] | +15.5 [+12.1, +20.2] | +10.9 [+9.1, +12.8] | -4.6 [-9.5, -0.6] | +15.5 | -6.7 [-10.6, -2.8] | +0.2 [-3.1, +3.0] | +8.8 / +14.4 / +11.6 |
| asymm_advantages 1 | 136.5 | 143.0 | 143.5 | +6.5 [+4.8, +8.9] | +7.0 [+5.7, +8.4] | -0.9 [-2.9, +0.8] | -7.9 [-10.4, -5.9] | +7.0 | -11.1 [-14.3, -7.8] | -4.2 [-7.0, -1.4] | +1.1 / +0.8 / +0.1 |
| asymm_advantages 2 | 139.2 | 144.9 | 144.6 | +5.8 [+3.6, +8.5] | +5.5 [+3.5, +7.7] | -2.1 [-3.4, -1.0] | -7.6 [-10.1, -5.6] | +5.5 | -8.3 [-11.3, -5.2] | -5.5 [-8.6, -2.2] | -0.4 / +0.3 / -0.5 |

The October 29 follow-up changed both exposure and budget. At about 105 million steps the cramped-room MeLIBA cook was much better at first meetings (144.1 against 89.9 at 35 million) and retained a 9.6-point return-specific benefit. Across the month we also tried policies with identity cues, partner-action prediction, response libraries and transformers. The wider comparison preserves their separate scoring windows, controls and training configurations. [October training runs and comparison tables](/blog/returning-partners/october-training-tables/).

By October 30 we had a reason to change the partners themselves. Our scripted partners made their jobs fairly obvious, and several could work with the same response. The next question needed two partners that a cook could learn separately, and a test of whether a single network could still work with both. That sent us to partners trained by reinforcement learning and a much longer interruption.

### Sources and further reading

The three CSVs above come directly from the October 24 payoff and evaluation records. The mixed-lifetime tables are the two reported comparisons from the same experiment. For the training methods, see [Schulman et al., Proximal Policy Optimization](https://arxiv.org/abs/1707.06347) and [Duan et al., RL²](https://arxiv.org/abs/1611.02779) and [Zintgraf et al., Deep Interactive Bayesian Reinforcement Learning via Meta-Learning](https://arxiv.org/abs/2101.03864).

---

[← What if A just misses one shift?](/blog/returning-partners/setting-the-kitchen/) · [Series outline](/blog/returning-partners/) · [Thirty million steps with someone else →](/blog/returning-partners/two-ways-to-remember/)
