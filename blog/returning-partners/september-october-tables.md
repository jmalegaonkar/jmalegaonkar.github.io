---
layout: post
title: "The September and October experiment tables"
permalink: /blog/returning-partners/september-october-tables/
---

The unit changes as the project moves between kitchens and small games. A kitchen step is one action. A lever pull is one simultaneous choice. A lifetime contains many visits to several people. The tables below keep those units and the original scoring windows.

## September kitchen controls

We evaluated the same delivery-first recurrent PPO checkpoint on 256 new worlds. The comparison changes only the history leading into the final kitchen. External readouts ask what a classifier can decode. Game returns ask what the cook actually earns.


<details markdown="1">
<summary>Returns</summary>

| Final partner | Steps | Relevant AB | Unrelated CB | Erased | Relevant − unrelated [95% interval] | Relevant − erased [95% interval] |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| all | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| all | 50 | 4.18 | 4.21 | 2.97 | -0.03 [-0.33, +0.26] | +1.21 [+0.72, +1.72] |
| all | 100 | 25.99 | 25.85 | 21.43 | +0.14 [-0.56, +0.82] | +4.56 [+3.10, +5.96] |
| all | 200 | 65.61 | 66.00 | 60.26 | -0.39 [-1.68, +0.85] | +5.35 [+2.88, +7.93] |
| onion_bot | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| onion_bot | 50 | 9.77 | 10.04 | 6.88 | -0.27 [-1.13, +0.55] | +2.89 [+1.60, +4.22] |
| onion_bot | 100 | 45.66 | 45.43 | 38.67 | +0.23 [-1.80, +2.11] | +6.99 [+3.55, +10.43] |
| onion_bot | 200 | 116.21 | 117.85 | 105.94 | -1.64 [-5.35, +1.96] | +10.27 [+3.24, +17.19] |
| deliver_bot | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| deliver_bot | 50 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| deliver_bot | 100 | 9.92 | 10.23 | 4.92 | -0.31 [-1.02, +0.39] | +5.00 [+3.71, +6.33] |
| deliver_bot | 200 | 23.91 | 23.87 | 19.92 | +0.04 [-0.66, +0.78] | +3.98 [+2.93, +5.08] |
| all_rounder | 25 | 0.00 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| all_rounder | 50 | 2.77 | 2.58 | 2.03 | +0.20 [-0.12, +0.55] | +0.74 [+0.20, +1.37] |
| all_rounder | 100 | 22.38 | 21.88 | 20.70 | +0.51 [-0.12, +1.13] | +1.68 [+0.35, +2.89] |
| all_rounder | 200 | 56.72 | 56.29 | 54.92 | +0.43 [-0.78, +1.68] | +1.80 [-0.74, +4.26] |

</details>



<details markdown="1">
<summary>External identification readouts</summary>

| Step | Independent-X carry hidden | Independent-X erased hidden | Independent-X carry observation | Matched relevant hidden | Matched unrelated hidden | Matched erased hidden |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 33.3% | 33.3% | 33.3% | 35.9% | 34.0% | 33.3% |
| 1 | 33.3% | 33.3% | 33.3% | 34.7% | 36.7% | 33.3% |
| 5 | 33.2% | 33.3% | 33.3% | 31.6% | 37.4% | 33.3% |
| 10 | 35.3% | 35.9% | 34.4% | 35.7% | 33.5% | 35.9% |
| 25 | 73.3% | 70.8% | 63.1% | 72.9% | 73.0% | 70.8% |
| 50 | 85.4% | 85.9% | 75.3% | 85.5% | 85.1% | 85.9% |
| 100 | 88.6% | 86.6% | 66.3% | 88.7% | 88.6% | 86.6% |
| 199 | 82.9% | 83.9% | 65.9% | 82.4% | 84.2% | 83.9% |

</details>



<details markdown="1">
<summary>Secondary histories</summary>

| Contrast | First100 | Full encounter |
| --- | --- | --- |
| immediate_minus_immediate_erase | +4.44 [+2.96, +5.87] | +5.48 [+2.79, +7.99] |
| aaa_minus_aaa_erase | +4.74 [+3.23, +6.20] | +5.42 [+2.71, +8.10] |

</details>

## Learning when to double-check

Three 32-unit GRUs learned from counts of observed partner actions, with 500 updates of 64 sequences per seed. At evaluation a supplied decision rule priced the choice to check. We matched the most recent visit exactly and exchanged the preceding 31. Of 2,048 candidate lifetimes per cohort, 441 heterogeneous and 475 homogeneous pairs met the matching rule.

| Model seed | Correct history | Swapped older history | Paired gain, 95% normal interval |
| --- | --- | --- | --- |
| 0 | 16.7000 | 12.6395 | 4.0605 [3.6871, 4.4340] |
| 1 | 16.7000 | 12.6365 | 4.0635 [3.6898, 4.4372] |
| 2 | 16.6907 | 12.6395 | 4.0512 [3.6780, 4.4245] |

When both partners came from the same reliability group, the three gains were −0.014, −0.008 and −0.025. Model seeds shared test worlds.

## How quickly a record goes stale

In the drift screen we evaluated decision rules directly. The wall clock advances everyone’s habit after each visit. The departure clock advances the departing partner’s habit. A has three people and 24 visits, B has eight and 64, and C has eight and 256. The d5 and d20 conditions delay feedback for five and twenty rounds. The c conditions price a check. The table labels retain those settings so the rates, gains and check costs can be read together.


<details markdown="1">
<summary>All drift settings and their controls</summary>

Changed sides since the last visit (share of returns), and the best one speed d* per arm

| cell | crossed | d* d5 | d* d20 | d* c0.5 | d* c1 | d* c2 |
|---|---|---|---|---|---|---|
| A-wall-volatile | 0.099 | 0.15 | 0.15 | 0.1 | 0.1 | 0.15 |
| A-wall-steady | 0.031 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 |
| A-departure-volatile | 0.043 | 0.15 | 0.15 | 0.15 | 0.15 | 0.15 |
| A-departure-steady | 0.015 | 0.15 | 0.15 | 0.15 | 0.15 | 0.15 |
| B-wall-volatile | 0.157 | 0.15 | 0.15 | 0.1 | 0.1 | 0.1 |
| B-wall-steady | 0.049 | 0.07 | 0.07 | 0.07 | 0.07 | 0.07 |
| B-departure-volatile | 0.043 | 0.15 | 0.15 | 0.15 | 0.15 | 0.15 |
| B-departure-steady | 0.015 | 0.15 | 0.2 | 0.2 | 0.2 | 0.2 |
| C-wall-volatile | 0.180 | 0.1 | 0.15 | 0.1 | 0.1 | 0.1 |
| C-wall-steady | 0.063 | 0.07 | 0.15 | 0.07 | 0.07 | 0.05 |
| A-wall-steady-jumps | 0.035 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 |
| B-wall-steady-jumps | 0.062 | 0 | 0.07 | 0.07 | 0.07 | 0.07 |

Record: own - none, points per return [95% interval]

| cell | d5 | d20 | c0.5 | c1 | c2 |
|---|---|---|---|---|---|
| A-wall-volatile | +1.58 [+1.56, +1.60] | +5.36 [+5.30, +5.41] | +1.55 [+1.51, +1.58] | +2.01 [+1.97, +2.04] | +2.96 [+2.92, +3.00] |
| A-wall-steady | +2.01 [+2.00, +2.03] | +7.11 [+7.07, +7.15] | +1.91 [+1.88, +1.95] | +2.40 [+2.37, +2.44] | +3.38 [+3.35, +3.42] |
| A-departure-volatile | +1.89 [+1.87, +1.90] | +6.40 [+6.35, +6.45] | +1.88 [+1.85, +1.91] | +2.37 [+2.34, +2.40] | +3.37 [+3.33, +3.40] |
| A-departure-steady | +2.12 [+2.11, +2.13] | +7.49 [+7.45, +7.52] | +2.03 [+2.00, +2.07] | +2.53 [+2.50, +2.56] | +3.52 [+3.49, +3.56] |
| B-wall-volatile | +1.31 [+1.30, +1.33] | +4.49 [+4.45, +4.53] | +1.17 [+1.15, +1.19] | +1.57 [+1.55, +1.60] | +2.45 [+2.42, +2.47] |
| B-wall-steady | +1.91 [+1.90, +1.92] | +6.69 [+6.66, +6.72] | +1.81 [+1.79, +1.83] | +2.28 [+2.25, +2.30] | +3.25 [+3.22, +3.28] |
| B-departure-volatile | +1.89 [+1.87, +1.90] | +6.41 [+6.37, +6.44] | +1.88 [+1.86, +1.90] | +2.36 [+2.34, +2.39] | +3.36 [+3.33, +3.38] |
| B-departure-steady | +2.12 [+2.11, +2.13] | +7.50 [+7.48, +7.52] | +1.98 [+1.96, +2.01] | +2.48 [+2.46, +2.50] | +3.48 [+3.45, +3.50] |
| C-wall-volatile | +1.20 [+1.18, +1.21] | +4.04 [+3.99, +4.09] | +1.12 [+1.10, +1.14] | +1.49 [+1.46, +1.51] | +2.31 [+2.29, +2.34] |
| C-wall-steady | +1.80 [+1.79, +1.82] | +6.21 [+6.16, +6.26] | +1.80 [+1.78, +1.82] | +2.26 [+2.24, +2.28] | +3.20 [+3.17, +3.23] |
| A-wall-steady-jumps | +1.99 [+1.98, +2.01] | +7.05 [+7.00, +7.09] | +1.82 [+1.79, +1.85] | +2.31 [+2.27, +2.34] | +3.29 [+3.26, +3.33] |
| B-wall-steady-jumps | +1.83 [+1.82, +1.84] | +6.51 [+6.47, +6.54] | +1.59 [+1.56, +1.62] | +2.06 [+2.03, +2.09] | +3.03 [+3.00, +3.05] |

Tracking drift: own - one0 (drift-blind), points per return [95% interval]

| cell | d5 | d20 | c0.5 | c1 | c2 |
|---|---|---|---|---|---|
| A-wall-volatile | +0.59 [+0.57, +0.62] | +0.36 [+0.33, +0.39] | +0.44 [+0.42, +0.47] | +0.41 [+0.38, +0.43] | +0.37 [+0.34, +0.40] |
| A-wall-steady | +0.18 [+0.17, +0.20] | +0.10 [+0.09, +0.12] | +0.13 [+0.12, +0.15] | +0.12 [+0.11, +0.14] | +0.10 [+0.09, +0.12] |
| A-departure-volatile | +0.26 [+0.24, +0.28] | +0.17 [+0.15, +0.19] | +0.19 [+0.17, +0.21] | +0.18 [+0.16, +0.20] | +0.18 [+0.16, +0.19] |
| A-departure-steady | +0.09 [+0.08, +0.10] | +0.06 [+0.05, +0.07] | +0.07 [+0.05, +0.08] | +0.06 [+0.05, +0.07] | +0.06 [+0.05, +0.07] |
| B-wall-volatile | +1.07 [+1.05, +1.10] | +0.57 [+0.55, +0.60] | +0.82 [+0.80, +0.85] | +0.73 [+0.71, +0.76] | +0.62 [+0.59, +0.64] |
| B-wall-steady | +0.31 [+0.30, +0.33] | +0.16 [+0.15, +0.18] | +0.23 [+0.22, +0.25] | +0.20 [+0.19, +0.21] | +0.18 [+0.16, +0.19] |
| B-departure-volatile | +0.30 [+0.28, +0.31] | +0.21 [+0.19, +0.22] | +0.23 [+0.21, +0.24] | +0.22 [+0.20, +0.23] | +0.21 [+0.19, +0.22] |
| B-departure-steady | +0.10 [+0.09, +0.11] | +0.06 [+0.06, +0.07] | +0.07 [+0.06, +0.08] | +0.07 [+0.06, +0.08] | +0.06 [+0.06, +0.07] |
| C-wall-volatile | +2.07 [+2.03, +2.10] | +1.41 [+1.38, +1.45] | +1.79 [+1.76, +1.83] | +1.66 [+1.63, +1.70] | +1.49 [+1.46, +1.53] |
| C-wall-steady | +0.70 [+0.67, +0.72] | +0.48 [+0.46, +0.51] | +0.61 [+0.58, +0.64] | +0.57 [+0.55, +0.60] | +0.52 [+0.49, +0.54] |
| A-wall-steady-jumps | +0.01 [+0.01, +0.01] | +0.00 [-0.00, +0.00] | +0.02 [+0.02, +0.03] | +0.01 [+0.01, +0.02] | +0.01 [+0.00, +0.01] |
| B-wall-steady-jumps | +0.02 [+0.01, +0.02] | +0.00 [+0.00, +0.01] | +0.07 [+0.06, +0.08] | +0.04 [+0.04, +0.05] | +0.02 [+0.01, +0.02] |

A person's own speed: own - one<d*>, points per return [95% interval]

| cell | d5 | d20 | c0.5 | c1 | c2 |
|---|---|---|---|---|---|
| A-wall-volatile | +0.02 [+0.02, +0.02] | +0.00 [-0.00, +0.01] | +0.05 [+0.04, +0.06] | +0.04 [+0.03, +0.05] | +0.02 [+0.01, +0.03] |
| A-wall-steady | +0.01 [+0.01, +0.02] | +0.00 [-0.00, +0.01] | +0.02 [+0.01, +0.03] | +0.02 [+0.01, +0.02] | +0.01 [+0.00, +0.01] |
| A-departure-volatile | +0.01 [+0.01, +0.02] | +0.00 [-0.00, +0.01] | +0.01 [+0.01, +0.02] | +0.01 [+0.00, +0.02] | +0.01 [+0.00, +0.01] |
| A-departure-steady | +0.01 [+0.00, +0.01] | +0.00 [+0.00, +0.01] | +0.01 [+0.00, +0.01] | +0.01 [+0.00, +0.01] | +0.00 [-0.00, +0.01] |
| B-wall-volatile | +0.03 [+0.02, +0.03] | +0.00 [-0.00, +0.01] | +0.08 [+0.07, +0.09] | +0.07 [+0.06, +0.07] | +0.02 [+0.02, +0.03] |
| B-wall-steady | +0.03 [+0.03, +0.03] | +0.01 [+0.00, +0.01] | +0.06 [+0.05, +0.06] | +0.04 [+0.03, +0.05] | +0.02 [+0.01, +0.03] |
| B-departure-volatile | +0.01 [+0.01, +0.02] | +0.00 [+0.00, +0.01] | +0.02 [+0.01, +0.02] | +0.02 [+0.01, +0.02] | +0.01 [+0.00, +0.01] |
| B-departure-steady | +0.01 [+0.01, +0.01] | +0.00 [-0.00, +0.00] | +0.01 [+0.00, +0.01] | +0.00 [+0.00, +0.01] | +0.00 [+0.00, +0.01] |
| C-wall-volatile | +0.04 [+0.03, +0.04] | +0.00 [+0.00, +0.01] | +0.16 [+0.15, +0.17] | +0.13 [+0.12, +0.14] | +0.07 [+0.06, +0.08] |
| C-wall-steady | +0.04 [+0.04, +0.05] | +0.01 [+0.01, +0.02] | +0.11 [+0.10, +0.12] | +0.10 [+0.09, +0.11] | +0.05 [+0.04, +0.06] |
| A-wall-steady-jumps | +0.01 [+0.01, +0.01] | -0.00 [-0.00, +0.00] | +0.02 [+0.01, +0.03] | +0.01 [+0.00, +0.02] | +0.00 [-0.00, +0.01] |
| B-wall-steady-jumps | +0.02 [+0.01, +0.02] | +0.00 [-0.00, +0.00] | +0.04 [+0.04, +0.05] | +0.03 [+0.02, +0.04] | +0.01 [+0.01, +0.02] |

Ceiling: told - one<d*>, points per return [95% interval]

| cell | d5 | d20 | c0.5 | c1 | c2 |
|---|---|---|---|---|---|
| A-wall-volatile | +0.04 [+0.03, +0.05] | +0.01 [-0.00, +0.01] | +0.11 [+0.10, +0.13] | +0.09 [+0.08, +0.11] | +0.04 [+0.03, +0.06] |
| A-wall-steady | +0.02 [+0.02, +0.03] | +0.01 [+0.00, +0.01] | +0.04 [+0.03, +0.05] | +0.03 [+0.03, +0.04] | +0.01 [+0.01, +0.02] |
| A-departure-volatile | +0.02 [+0.02, +0.03] | +0.00 [-0.00, +0.01] | +0.03 [+0.02, +0.04] | +0.02 [+0.01, +0.03] | +0.01 [+0.00, +0.02] |
| A-departure-steady | +0.01 [+0.01, +0.01] | +0.00 [+0.00, +0.01] | +0.01 [+0.01, +0.02] | +0.01 [+0.00, +0.01] | +0.00 [+0.00, +0.01] |
| B-wall-volatile | +0.05 [+0.04, +0.05] | +0.01 [+0.00, +0.01] | +0.19 [+0.18, +0.20] | +0.16 [+0.15, +0.18] | +0.09 [+0.08, +0.10] |
| B-wall-steady | +0.05 [+0.04, +0.05] | +0.01 [+0.01, +0.01] | +0.11 [+0.10, +0.12] | +0.09 [+0.08, +0.10] | +0.04 [+0.04, +0.05] |
| B-departure-volatile | +0.03 [+0.02, +0.03] | +0.01 [+0.00, +0.01] | +0.04 [+0.03, +0.04] | +0.03 [+0.03, +0.04] | +0.02 [+0.01, +0.02] |
| B-departure-steady | +0.01 [+0.01, +0.01] | +0.00 [-0.00, +0.00] | +0.01 [+0.01, +0.02] | +0.01 [+0.01, +0.01] | +0.01 [+0.00, +0.01] |
| C-wall-volatile | +0.05 [+0.05, +0.05] | +0.01 [+0.00, +0.01] | +0.21 [+0.20, +0.22] | +0.19 [+0.18, +0.20] | +0.11 [+0.10, +0.12] |
| C-wall-steady | +0.05 [+0.05, +0.06] | +0.01 [+0.01, +0.02] | +0.14 [+0.13, +0.15] | +0.12 [+0.11, +0.13] | +0.06 [+0.06, +0.07] |
| A-wall-steady-jumps | +0.02 [+0.01, +0.02] | +0.00 [-0.00, +0.01] | +0.04 [+0.04, +0.05] | +0.03 [+0.02, +0.04] | +0.01 [+0.00, +0.02] |
| B-wall-steady-jumps | +0.03 [+0.02, +0.03] | +0.00 [+0.00, +0.01] | +0.10 [+0.09, +0.11] | +0.08 [+0.07, +0.09] | +0.04 [+0.03, +0.05] |

Own speed and tracking on unchanged and crossed returns (d20 and c0.5)

| cell | own speed d20 unchanged | crossed | own speed c0.5 unchanged | crossed | tracking d20 unchanged | crossed |
|---|---|---|---|---|---|---|
| A-wall-volatile | +0.00 [-0.00, +0.01] | -0.03 [-0.07, +0.00] | -0.04 [-0.05, -0.03] | +0.66 [+0.58, +0.74] | +0.53 [+0.50, +0.56] | -0.53 [-0.61, -0.46] |
| A-wall-steady | +0.01 [+0.00, +0.01] | -0.08 [-0.13, -0.03] | -0.01 [-0.02, -0.00] | +0.76 [+0.62, +0.89] | +0.15 [+0.14, +0.17] | -0.74 [-0.87, -0.61] |
| A-departure-volatile | +0.01 [+0.00, +0.01] | -0.09 [-0.15, -0.03] | -0.01 [-0.01, +0.00] | +0.36 [+0.26, +0.47] | +0.23 [+0.21, +0.25] | -0.48 [-0.58, -0.38] |
| A-departure-steady | +0.01 [+0.00, +0.01] | -0.00 [-0.10, +0.10] | +0.00 [-0.00, +0.00] | +0.51 [+0.34, +0.69] | +0.08 [+0.07, +0.09] | -0.48 [-0.68, -0.27] |
| B-wall-volatile | +0.00 [-0.00, +0.01] | -0.01 [-0.03, +0.01] | -0.02 [-0.03, -0.01] | +0.45 [+0.40, +0.50] | +0.90 [+0.87, +0.92] | -0.95 [-1.00, -0.89] |
| B-wall-steady | +0.01 [+0.01, +0.01] | -0.02 [-0.06, +0.03] | -0.02 [-0.03, -0.02] | +1.11 [+1.00, +1.24] | +0.24 [+0.22, +0.25] | -0.83 [-0.92, -0.73] |
| B-departure-volatile | +0.01 [+0.01, +0.01] | -0.05 [-0.10, -0.01] | +0.00 [-0.00, +0.00] | +0.32 [+0.25, +0.40] | +0.26 [+0.24, +0.27] | -0.51 [-0.59, -0.42] |
| B-departure-steady | +0.00 [-0.00, +0.00] | -0.01 [-0.09, +0.06] | +0.00 [-0.00, +0.00] | +0.17 [+0.04, +0.29] | +0.08 [+0.07, +0.09] | -0.60 [-0.75, -0.44] |
| C-wall-volatile | +0.01 [+0.00, +0.01] | -0.01 [-0.02, +0.01] | -0.00 [-0.01, +0.01] | +0.78 [+0.73, +0.84] | +2.15 [+2.10, +2.19] | -1.81 [-1.87, -1.75] |
| C-wall-steady | +0.02 [+0.01, +0.02] | -0.05 [-0.10, -0.01] | -0.00 [-0.01, +0.00] | +1.27 [+1.14, +1.40] | +0.64 [+0.61, +0.67] | -1.41 [-1.51, -1.31] |
| A-wall-steady-jumps | +0.00 [-0.00, +0.00] | -0.02 [-0.05, +0.02] | -0.01 [-0.02, -0.01] | +0.54 [+0.44, +0.66] | +0.00 [-0.00, +0.01] | -0.03 [-0.09, +0.02] |
| B-wall-steady-jumps | +0.00 [+0.00, +0.01] | -0.02 [-0.05, +0.00] | -0.01 [-0.02, -0.01] | +0.55 [+0.45, +0.65] | +0.00 [+0.00, +0.01] | -0.02 [-0.05, +0.01] |

B-wall-steady: own speed by speed class, and who checks (share of that class's returns)

| arm | still | slow | medium | fast | own checks | one<d*> checks | told checks |
|---|---|---|---|---|---|---|---|
| d5 | +0.00 [+0.00, +0.00] | +0.01 [+0.01, +0.02] | +0.00 [-0.01, +0.01] | +0.43 [+0.39, +0.47] | | | |
| d20 | +0.00 [+0.00, +0.00] | +0.01 [+0.01, +0.02] | +0.00 [-0.01, +0.02] | +0.07 [+0.02, +0.12] | | | |
| c0.5 | +0.00 [+0.00, +0.01] | +0.02 [+0.01, +0.03] | -0.01 [-0.04, +0.03] | +0.84 [+0.73, +0.95] | 0.00/0.02/0.22/0.51 | 0.00/0.03/0.11/0.12 | 0.00/0.00/0.24/0.82 |
| c1 | +0.00 [-0.00, +0.00] | +0.01 [+0.00, +0.02] | -0.02 [-0.06, +0.01] | +0.68 [+0.57, +0.78] | 0.00/0.01/0.15/0.44 | 0.00/0.01/0.06/0.07 | 0.00/0.00/0.16/0.78 |
| c2 | +0.00 [+0.00, +0.00] | +0.01 [+0.01, +0.02] | -0.00 [-0.03, +0.02] | +0.29 [+0.20, +0.38] | 0.00/0.00/0.06/0.28 | 0.00/0.00/0.02/0.02 | 0.00/0.00/0.07/0.67 |

B-wall-steady: own speed by gap

| arm | 1 | 2-3 | 4-7 | 8-15 | 16+ |
|---|---|---|---|---|---|
| d5 | +0.02 [+0.01, +0.02] | +0.03 [+0.03, +0.04] | +0.04 [+0.03, +0.04] | +0.02 [+0.02, +0.03] | +0.03 [+0.02, +0.04] |
| d20 | +0.01 [+0.00, +0.02] | +0.01 [+0.00, +0.02] | +0.00 [-0.01, +0.01] | +0.01 [+0.00, +0.02] | +0.01 [-0.01, +0.02] |
| c0.5 | +0.02 [+0.01, +0.03] | +0.03 [+0.02, +0.05] | +0.06 [+0.05, +0.08] | +0.08 [+0.06, +0.10] | +0.16 [+0.12, +0.19] |
| c1 | +0.01 [+0.00, +0.02] | +0.02 [+0.01, +0.03] | +0.05 [+0.03, +0.06] | +0.06 [+0.04, +0.08] | +0.08 [+0.05, +0.12] |
| c2 | +0.01 [+0.00, +0.02] | +0.01 [+0.00, +0.02] | +0.01 [-0.00, +0.02] | +0.04 [+0.02, +0.06] | +0.04 [+0.01, +0.07] |

C-wall-steady: own speed by speed class, and who checks (share of that class's returns)

| arm | still | slow | medium | fast | own checks | one<d*> checks | told checks |
|---|---|---|---|---|---|---|---|
| d5 | +0.00 [+0.00, +0.00] | +0.05 [+0.04, +0.06] | +0.01 [-0.00, +0.02] | +0.50 [+0.46, +0.53] | | | |
| d20 | +0.00 [+0.00, +0.00] | +0.05 [+0.04, +0.06] | -0.01 [-0.02, +0.01] | -0.00 [-0.03, +0.02] | | | |
| c0.5 | +0.01 [+0.01, +0.02] | +0.10 [+0.09, +0.12] | +0.02 [-0.01, +0.05] | +1.42 [+1.31, +1.53] | 0.00/0.02/0.29/0.75 | 0.01/0.11/0.14/0.17 | 0.00/0.01/0.29/0.88 |
| c1 | +0.01 [+0.00, +0.01] | +0.09 [+0.08, +0.10] | +0.01 [-0.02, +0.04] | +1.24 [+1.13, +1.35] | 0.00/0.01/0.21/0.69 | 0.00/0.06/0.09/0.10 | 0.00/0.00/0.21/0.84 |
| c2 | +0.00 [+0.00, +0.00] | +0.01 [+0.00, +0.02] | +0.08 [+0.05, +0.11] | +0.70 [+0.59, +0.81] | 0.00/0.00/0.09/0.54 | 0.00/0.00/0.00/0.00 | 0.00/0.00/0.09/0.75 |

C-wall-steady: own speed by gap

| arm | 1 | 2-3 | 4-7 | 8-15 | 16+ |
|---|---|---|---|---|---|
| d5 | +0.02 [+0.02, +0.03] | +0.05 [+0.04, +0.06] | +0.05 [+0.04, +0.06] | +0.04 [+0.04, +0.05] | +0.05 [+0.04, +0.05] |
| d20 | +0.01 [+0.00, +0.01] | +0.02 [+0.01, +0.02] | +0.01 [+0.00, +0.02] | +0.02 [+0.01, +0.02] | +0.01 [-0.00, +0.02] |
| c0.5 | +0.03 [+0.02, +0.04] | +0.06 [+0.05, +0.07] | +0.11 [+0.09, +0.13] | +0.15 [+0.13, +0.17] | +0.24 [+0.21, +0.26] |
| c1 | +0.02 [+0.01, +0.03] | +0.04 [+0.03, +0.06] | +0.10 [+0.09, +0.12] | +0.13 [+0.11, +0.15] | +0.20 [+0.17, +0.22] |
| c2 | +0.01 [+0.00, +0.02] | +0.02 [+0.01, +0.03] | +0.06 [+0.04, +0.07] | +0.07 [+0.06, +0.09] | +0.09 [+0.07, +0.12] |

B-wall-volatile: own speed by speed class, and who checks (share of that class's returns)

| arm | still | slow | medium | fast | own checks | one<d*> checks | told checks |
|---|---|---|---|---|---|---|---|
| d5 | +0.04 [+0.04, +0.05] | +0.08 [+0.08, +0.09] | +0.02 [+0.01, +0.02] | -0.00 [-0.02, +0.01] | | | |
| d20 | +0.00 [+0.00, +0.00] | +0.01 [+0.01, +0.02] | +0.00 [-0.00, +0.01] | -0.01 [-0.03, +0.01] | | | |
| c0.5 | +0.13 [+0.11, +0.15] | +0.13 [+0.11, +0.16] | -0.03 [-0.04, -0.02] | +0.53 [+0.47, +0.59] | 0.01/0.06/0.26/0.52 | 0.06/0.11/0.23/0.27 | 0.00/0.00/0.23/0.83 |
| c1 | +0.10 [+0.08, +0.12] | +0.10 [+0.08, +0.13] | -0.02 [-0.03, -0.01] | +0.44 [+0.37, +0.50] | 0.00/0.04/0.18/0.44 | 0.03/0.07/0.16/0.19 | 0.00/0.00/0.16/0.79 |
| c2 | +0.02 [+0.02, +0.03] | +0.04 [+0.03, +0.06] | -0.01 [-0.02, -0.01] | +0.20 [+0.15, +0.25] | 0.00/0.01/0.07/0.27 | 0.00/0.02/0.06/0.07 | 0.00/0.00/0.06/0.68 |

B-wall-volatile: own speed by gap

| arm | 1 | 2-3 | 4-7 | 8-15 | 16+ |
|---|---|---|---|---|---|
| d5 | +0.01 [+0.01, +0.02] | +0.01 [+0.01, +0.02] | +0.03 [+0.02, +0.03] | +0.05 [+0.04, +0.06] | +0.02 [+0.00, +0.03] |
| d20 | +0.00 [-0.01, +0.01] | +0.00 [-0.01, +0.01] | +0.00 [-0.01, +0.01] | +0.00 [-0.01, +0.02] | -0.01 [-0.03, +0.02] |
| c0.5 | +0.02 [+0.01, +0.03] | +0.04 [+0.03, +0.06] | +0.09 [+0.07, +0.11] | +0.09 [+0.07, +0.12] | +0.22 [+0.16, +0.27] |
| c1 | +0.01 [+0.00, +0.03] | +0.03 [+0.02, +0.05] | +0.07 [+0.05, +0.09] | +0.09 [+0.06, +0.11] | +0.20 [+0.14, +0.25] |
| c2 | +0.00 [-0.00, +0.01] | +0.00 [-0.01, +0.01] | +0.02 [+0.01, +0.04] | +0.04 [+0.02, +0.06] | +0.08 [+0.03, +0.12] |

Credit per return (mean over lifetimes) and own minus the best one speed picked on these lifetimes

| cell | arm | none | one0 | one<d*> | own | told | own - best one here |
|---|---|---|---|---|---|---|---|
| A-wall-volatile | d5 | 14.11 | 15.09 | 15.67 | 15.69 | 15.71 | +0.020 |
| A-wall-volatile | d20 | 10.00 | 15.00 | 15.36 | 15.36 | 15.37 | +0.003 |
| A-wall-volatile | c0.5 | 13.91 | 15.01 | 15.41 | 15.46 | 15.52 | +0.052 |
| A-wall-volatile | c1 | 13.41 | 15.01 | 15.38 | 15.42 | 15.47 | +0.038 |
| A-wall-volatile | c2 | 12.41 | 15.00 | 15.36 | 15.37 | 15.40 | +0.019 |
| A-wall-steady | d5 | 15.23 | 17.06 | 17.22 | 17.24 | 17.25 | +0.014 |
| A-wall-steady | d20 | 10.02 | 17.03 | 17.13 | 17.13 | 17.13 | -0.000 |
| A-wall-steady | c0.5 | 15.25 | 17.03 | 17.14 | 17.17 | 17.19 | +0.022 |
| A-wall-steady | c1 | 14.75 | 17.03 | 17.14 | 17.15 | 17.17 | +0.017 |
| A-wall-steady | c2 | 13.75 | 17.03 | 17.13 | 17.14 | 17.14 | +0.007 |
| A-departure-volatile | d5 | 14.62 | 16.25 | 16.50 | 16.51 | 16.52 | +0.013 |
| A-departure-volatile | d20 | 10.00 | 16.23 | 16.40 | 16.41 | 16.41 | +0.002 |
| A-departure-volatile | c0.5 | 14.54 | 16.23 | 16.41 | 16.42 | 16.44 | +0.012 |
| A-departure-volatile | c1 | 14.04 | 16.23 | 16.40 | 16.42 | 16.43 | +0.011 |
| A-departure-volatile | c2 | 13.04 | 16.23 | 16.40 | 16.41 | 16.42 | +0.006 |
| A-departure-steady | d5 | 15.42 | 17.45 | 17.53 | 17.54 | 17.54 | +0.005 |
| A-departure-steady | d20 | 10.01 | 17.44 | 17.50 | 17.50 | 17.50 | +0.005 |
| A-departure-steady | c0.5 | 15.47 | 17.44 | 17.50 | 17.51 | 17.51 | +0.008 |
| A-departure-steady | c1 | 14.97 | 17.44 | 17.50 | 17.50 | 17.51 | +0.005 |
| A-departure-steady | c2 | 13.97 | 17.44 | 17.50 | 17.50 | 17.50 | +0.003 |
| B-wall-volatile | d5 | 13.84 | 14.08 | 15.13 | 15.15 | 15.18 | +0.026 |
| B-wall-volatile | d20 | 10.00 | 13.91 | 14.48 | 14.49 | 14.49 | +0.002 |
| B-wall-volatile | c0.5 | 13.59 | 13.94 | 14.68 | 14.76 | 14.87 | +0.078 |
| B-wall-volatile | c1 | 13.09 | 13.93 | 14.60 | 14.66 | 14.76 | +0.065 |
| B-wall-volatile | c2 | 12.09 | 13.92 | 14.51 | 14.54 | 14.60 | +0.025 |
| B-wall-steady | d5 | 14.98 | 16.58 | 16.86 | 16.89 | 16.91 | +0.028 |
| B-wall-steady | d20 | 10.00 | 16.52 | 16.68 | 16.69 | 16.69 | +0.005 |
| B-wall-steady | c0.5 | 14.95 | 16.53 | 16.71 | 16.76 | 16.81 | +0.055 |
| B-wall-steady | c1 | 14.45 | 16.53 | 16.69 | 16.73 | 16.78 | +0.038 |
| B-wall-steady | c2 | 13.45 | 16.53 | 16.68 | 16.70 | 16.73 | +0.019 |
| B-departure-volatile | d5 | 14.65 | 16.23 | 16.52 | 16.53 | 16.55 | +0.013 |
| B-departure-volatile | d20 | 10.01 | 16.21 | 16.41 | 16.42 | 16.42 | +0.005 |
| B-departure-volatile | c0.5 | 14.56 | 16.21 | 16.42 | 16.44 | 16.46 | +0.018 |
| B-departure-volatile | c1 | 14.06 | 16.21 | 16.41 | 16.43 | 16.45 | +0.016 |
| B-departure-volatile | c2 | 13.06 | 16.21 | 16.41 | 16.42 | 16.43 | +0.007 |
| B-departure-steady | d5 | 15.43 | 17.44 | 17.54 | 17.55 | 17.55 | +0.007 |
| B-departure-steady | d20 | 10.00 | 17.44 | 17.50 | 17.50 | 17.50 | +0.001 |
| B-departure-steady | c0.5 | 15.53 | 17.44 | 17.50 | 17.51 | 17.52 | +0.006 |
| B-departure-steady | c1 | 15.03 | 17.44 | 17.50 | 17.50 | 17.51 | +0.004 |
| B-departure-steady | c2 | 14.03 | 17.44 | 17.50 | 17.50 | 17.50 | +0.003 |
| C-wall-volatile | d5 | 13.63 | 12.76 | 14.79 | 14.83 | 14.84 | +0.038 |
| C-wall-volatile | d20 | 10.00 | 12.63 | 14.04 | 14.05 | 14.05 | +0.005 |
| C-wall-volatile | c0.5 | 13.32 | 12.65 | 14.29 | 14.44 | 14.50 | +0.156 |
| C-wall-volatile | c1 | 12.82 | 12.65 | 14.18 | 14.31 | 14.37 | +0.128 |
| C-wall-volatile | c2 | 11.82 | 12.64 | 14.07 | 14.14 | 14.18 | +0.069 |
| C-wall-steady | d5 | 14.66 | 15.77 | 16.42 | 16.46 | 16.47 | +0.044 |
| C-wall-steady | d20 | 10.00 | 15.73 | 16.20 | 16.21 | 16.21 | +0.010 |
| C-wall-steady | c0.5 | 14.55 | 15.73 | 16.23 | 16.34 | 16.37 | +0.114 |
| C-wall-steady | c1 | 14.05 | 15.73 | 16.21 | 16.31 | 16.33 | +0.097 |
| C-wall-steady | c2 | 13.05 | 15.73 | 16.20 | 16.25 | 16.26 | +0.049 |
| A-wall-steady-jumps | d5 | 15.23 | 17.21 | 17.21 | 17.23 | 17.23 | +0.010 |
| A-wall-steady-jumps | d20 | 10.02 | 17.06 | 17.06 | 17.06 | 17.07 | -0.001 |
| A-wall-steady-jumps | c0.5 | 15.27 | 17.07 | 17.08 | 17.09 | 17.12 | +0.018 |
| A-wall-steady-jumps | c1 | 14.77 | 17.07 | 17.07 | 17.08 | 17.10 | +0.009 |
| A-wall-steady-jumps | c2 | 13.77 | 17.06 | 17.07 | 17.07 | 17.08 | +0.001 |
| B-wall-steady-jumps | d5 | 15.01 | 16.83 | 16.83 | 16.84 | 16.85 | +0.015 |
| B-wall-steady-jumps | d20 | 10.00 | 16.50 | 16.50 | 16.50 | 16.51 | +0.001 |
| B-wall-steady-jumps | c0.5 | 14.99 | 16.52 | 16.54 | 16.58 | 16.64 | +0.044 |
| B-wall-steady-jumps | c1 | 14.49 | 16.51 | 16.52 | 16.55 | 16.60 | +0.030 |
| B-wall-steady-jumps | c2 | 13.49 | 16.50 | 16.51 | 16.52 | 16.54 | +0.014 |

Admitted (own speed at least .3, interval above 0; steady mix, wall clock): none

</details>

## End-to-end reinforcement learning in the steady game

Indexed and shared 32-unit GRUs each trained with memory carried or cleared, at three training seeds. A run used 600 updates of 256 lifetimes, each with 24 encounters of 20 scored rounds. The policy was rewarded for matching the partner. Reference agents range from starting fresh to knowing the true change rates. “Unchanged” and “changed” describe what happened to the returning person.


<details markdown="1">
<summary>The references, minus NoMemory</summary>

| stratum | oracle (told the true hazards) | hazard record | one-hazard record (h = .11) |
| --- | --- | --- | --- |
| first meetings | +0.000 [+0.000, +0.000] (300) | +0.000 [+0.000, +0.000] (300) | +0.000 [+0.000, +0.000] (300) |
| unchanged returns | +2.097 [+2.059, +2.136] (300) | +2.166 [+2.136, +2.195] (300) | +2.178 [+2.148, +2.208] (300) |
| changed returns | -1.705 [-1.920, -1.477] (163) | -2.645 [-2.817, -2.470] (163) | -2.971 [-3.135, -2.802] (163) |
| all returns | +1.903 [+1.853, +1.954] (300) | +1.869 [+1.811, +1.923] (300) | +1.846 [+1.783, +1.905] (300) |

</details>



<details markdown="1">
<summary>G-RL1: indexed carry minus indexed reset, unchanged returns</summary>

| seed | mean [95% interval] (lifetimes) | lower bound above 0 |
| --- | --- | --- |
| 0 | +2.193 [+2.159, +2.227] (300) | yes |
| 1 | +2.187 [+2.154, +2.220] (300) | yes |
| 2 | +2.190 [+2.046, +2.333] (300) | yes |

</details>



<details markdown="1">
<summary>G-RL2: indexed carry's share of the oracle's unchanged-return gain over NoMemory</summary>

| seed | indexed carry - NoMemory | oracle - NoMemory | ratio of means [interval] |
| --- | --- | --- | --- |
| 0 | +2.166 [+2.135, +2.195] (300) | +2.097 [+2.059, +2.136] (300) | 1.033 [1.022, 1.046] |
| 1 | +2.164 [+2.133, +2.192] (300) | +2.097 [+2.059, +2.136] (300) | 1.032 [1.020, 1.044] |
| 2 | +2.162 [+2.131, +2.192] (300) | +2.097 [+2.059, +2.136] (300) | 1.031 [1.020, 1.044] |

</details>



<details markdown="1">
<summary>G-RL3: indexed carry minus indexed reset, all returns</summary>

| seed | mean [95% interval] (lifetimes) | lower bound above 0 |
| --- | --- | --- |
| 0 | +1.892 [+1.835, +1.946] (300) | yes |
| 1 | +1.890 [+1.834, +1.948] (300) | yes |
| 2 | +1.883 [+1.738, +2.020] (300) | yes |

</details>



<details markdown="1">
<summary>G-RL4: indexed carry's share of the hazard record's all-returns gain over NoMemory</summary>

| seed | indexed carry - NoMemory | hazard record - NoMemory | ratio of means [interval] |
| --- | --- | --- | --- |
| 0 | +1.866 [+1.809, +1.921] (300) | +1.869 [+1.811, +1.923] (300) | 0.999 [0.997, 1.000] |
| 1 | +1.866 [+1.809, +1.921] (300) | +1.869 [+1.811, +1.923] (300) | 0.998 [0.997, 1.000] |
| 2 | +1.865 [+1.808, +1.920] (300) | +1.869 [+1.811, +1.923] (300) | 0.998 [0.996, 1.000] |

</details>



<details markdown="1">
<summary>Flat carry minus flat reset</summary>

| seed | unchanged returns | all returns |
| --- | --- | --- |
| 0 | +2.111 [+2.055, +2.169] (300) | +1.806 [+1.734, +1.877] (300) |
| 1 | +2.168 [+2.135, +2.200] (300) | +1.853 [+1.796, +1.911] (300) |
| 2 | +1.472 [+1.375, +1.569] (300) | +1.255 [+1.152, +1.354] (300) |

</details>



<details markdown="1">
<summary>Every capture ratio</summary>

| condition | oracle, unchanged | oracle, all returns | hazard record, unchanged | hazard record, all returns |
| --- | --- | --- | --- | --- |
| indexed carry | 1.033, 1.032, 1.031; 1.032 | 0.981, 0.980, 0.980; 0.980 | 1.000, 0.999, 0.998; 0.999 | 0.999, 0.998, 0.998; 0.998 |
| indexed reset | -0.013, -0.011, -0.013; -0.012 | -0.013, -0.013, -0.009; -0.012 | -0.012, -0.011, -0.013; -0.012 | -0.014, -0.013, -0.009; -0.012 |
| flat carry | 0.996, 1.031, 0.701; 0.909 | 0.938, 0.971, 0.657; 0.855 | 0.965, 0.998, 0.679; 0.880 | 0.955, 0.989, 0.669; 0.871 |
| flat reset | -0.010, -0.003, -0.001; -0.005 | -0.011, -0.003, -0.003; -0.006 | -0.010, -0.003, -0.001; -0.005 | -0.011, -0.003, -0.003; -0.006 |

</details>



<details markdown="1">
<summary>Every agent minus NoMemory, by stratum</summary>

| agent | first meetings | unchanged returns | changed returns | all returns |
| --- | --- | --- | --- | --- |
| indexed_carry_s0 | +0.089 [-0.068, +0.245] (300) | +2.166 [+2.135, +2.195] (300) | -2.700 [-2.869, -2.532] (163) | +1.866 [+1.809, +1.921] (300) |
| indexed_reset_s0 | +0.074 [-0.016, +0.161] (300) | -0.027 [-0.068, +0.014] (300) | -0.000 [-0.172, +0.172] (163) | -0.026 [-0.064, +0.012] (300) |
| flat_carry_s0 | -0.011 [-0.151, +0.124] (300) | +2.089 [+2.055, +2.121] (300) | -2.793 [-2.972, -2.620] (163) | +1.785 [+1.723, +1.842] (300) |
| flat_reset_s0 | +0.036 [-0.063, +0.139] (300) | -0.022 [-0.086, +0.040] (300) | -0.026 [-0.196, +0.157] (163) | -0.021 [-0.083, +0.039] (300) |
| indexed_carry_s1 | -0.036 [-0.161, +0.087] (300) | +2.164 [+2.133, +2.192] (300) | -2.674 [-2.846, -2.501] (163) | +1.866 [+1.809, +1.921] (300) |
| indexed_reset_s1 | +0.087 [-0.007, +0.176] (300) | -0.023 [-0.065, +0.019] (300) | +0.038 [-0.136, +0.222] (163) | -0.024 [-0.065, +0.017] (300) |
| flat_carry_s1 | -0.013 [-0.158, +0.140] (300) | +2.161 [+2.130, +2.191] (300) | -2.802 [-2.967, -2.631] (163) | +1.848 [+1.786, +1.905] (300) |
| flat_reset_s1 | +0.063 [-0.032, +0.152] (300) | -0.007 [-0.047, +0.037] (300) | +0.049 [-0.123, +0.229] (163) | -0.006 [-0.045, +0.035] (300) |
| indexed_carry_s2 | -0.033 [-0.147, +0.084] (300) | +2.162 [+2.131, +2.192] (300) | -2.686 [-2.860, -2.516] (163) | +1.865 [+1.808, +1.920] (300) |
| indexed_reset_s2 | -0.038 [-0.199, +0.129] (300) | -0.028 [-0.168, +0.117] (300) | +0.135 [-0.130, +0.401] (163) | -0.018 [-0.149, +0.121] (300) |
| flat_carry_s2 | -0.016 [-0.139, +0.108] (300) | +1.471 [+1.406, +1.534] (300) | -2.116 [-2.347, -1.889] (163) | +1.250 [+1.176, +1.322] (300) |
| flat_reset_s2 | +0.053 [-0.051, +0.150] (300) | -0.002 [-0.065, +0.061] (300) | +0.129 [-0.044, +0.315] (163) | -0.005 [-0.065, +0.054] (300) |
| oracle (Record told the true hazards) | +0.000 [+0.000, +0.000] (300) | +2.097 [+2.059, +2.136] (300) | -1.705 [-1.920, -1.477] (163) | +1.903 [+1.853, +1.954] (300) |
| hazard record | +0.000 [+0.000, +0.000] (300) | +2.166 [+2.136, +2.195] (300) | -2.645 [-2.817, -2.470] (163) | +1.869 [+1.811, +1.923] (300) |
| one-hazard record (Record told h = .11) | +0.000 [+0.000, +0.000] (300) | +2.178 [+2.148, +2.208] (300) | -2.971 [-3.135, -2.802] (163) | +1.846 [+1.783, +1.905] (300) |

</details>



<details markdown="1">
<summary>Every agent minus the hazard record, by stratum</summary>

| agent | first meetings | unchanged returns | changed returns | all returns |
| --- | --- | --- | --- | --- |
| indexed_carry_s0 | +0.089 [-0.068, +0.245] (300) | +0.000 [-0.001, +0.002] (300) | -0.055 [-0.101, -0.011] (163) | -0.003 [-0.005, +0.000] (300) |
| indexed_reset_s0 | +0.074 [-0.016, +0.161] (300) | -2.193 [-2.226, -2.159] (300) | +2.645 [+2.488, +2.802] (163) | -1.894 [-1.948, -1.839] (300) |
| flat_carry_s0 | -0.011 [-0.151, +0.124] (300) | -0.077 [-0.091, -0.064] (300) | -0.148 [-0.259, -0.040] (163) | -0.084 [-0.098, -0.070] (300) |
| flat_reset_s0 | +0.036 [-0.063, +0.139] (300) | -2.188 [-2.247, -2.131] (300) | +2.619 [+2.465, +2.775] (163) | -1.890 [-1.960, -1.822] (300) |
| indexed_carry_s1 | -0.036 [-0.161, +0.087] (300) | -0.002 [-0.004, -0.001] (300) | -0.029 [-0.076, +0.015] (163) | -0.003 [-0.005, -0.000] (300) |
| indexed_reset_s1 | +0.087 [-0.007, +0.176] (300) | -2.189 [-2.223, -2.157] (300) | +2.683 [+2.530, +2.832] (163) | -1.893 [-1.950, -1.837] (300) |
| flat_carry_s1 | -0.013 [-0.158, +0.140] (300) | -0.005 [-0.012, +0.002] (300) | -0.157 [-0.237, -0.080] (163) | -0.021 [-0.030, -0.013] (300) |
| flat_reset_s1 | +0.063 [-0.032, +0.152] (300) | -2.173 [-2.204, -2.139] (300) | +2.694 [+2.549, +2.838] (163) | -1.875 [-1.930, -1.821] (300) |
| indexed_carry_s2 | -0.033 [-0.147, +0.084] (300) | -0.004 [-0.006, -0.001] (300) | -0.041 [-0.095, +0.009] (163) | -0.004 [-0.007, -0.000] (300) |
| indexed_reset_s2 | -0.038 [-0.199, +0.129] (300) | -2.194 [-2.335, -2.050] (300) | +2.780 [+2.532, +3.033] (163) | -1.886 [-2.024, -1.742] (300) |
| flat_carry_s2 | -0.016 [-0.139, +0.108] (300) | -0.695 [-0.752, -0.640] (300) | +0.529 [+0.324, +0.742] (163) | -0.619 [-0.673, -0.566] (300) |
| flat_reset_s2 | +0.053 [-0.051, +0.150] (300) | -2.168 [-2.224, -2.104] (300) | +2.774 [+2.607, +2.938] (163) | -1.874 [-1.950, -1.796] (300) |
| oracle (Record told the true hazards) | +0.000 [+0.000, +0.000] (300) | -0.069 [-0.094, -0.046] (300) | +0.940 [+0.768, +1.107] (163) | +0.034 [+0.020, +0.049] (300) |
| one-hazard record (Record told h = .11) | +0.000 [+0.000, +0.000] (300) | +0.012 [+0.008, +0.017] (300) | -0.326 [-0.395, -0.263] (163) | -0.023 [-0.032, -0.014] (300) |

</details>



<details markdown="1">
<summary>The two statements Amendment 3 requires</summary>

| run | early updates | mean | late updates | mean | slope per 100 updates |
| --- | --- | --- | --- | --- | --- |
| indexed_carry_s0 | 501-550 | 0.873 | 551-600 | 0.873 | +0.000 |
| indexed_reset_s0 | 501-550 | 0.789 | 551-600 | 0.789 | +0.000 |
| flat_carry_s0 | 501-550 | 0.863 | 551-600 | 0.867 | +0.007 |
| flat_reset_s0 | 501-550 | 0.788 | 551-600 | 0.788 | +0.001 |
| indexed_carry_s1 | 501-550 | 0.873 | 551-600 | 0.873 | +0.001 |
| indexed_reset_s1 | 501-550 | 0.789 | 551-600 | 0.789 | -0.000 |
| flat_carry_s1 | 501-550 | 0.871 | 551-600 | 0.872 | +0.001 |
| flat_reset_s1 | 501-550 | 0.788 | 551-600 | 0.789 | +0.000 |
| indexed_carry_s2 | 501-550 | 0.873 | 551-600 | 0.874 | +0.001 |
| indexed_reset_s2 | 501-550 | 0.789 | 551-600 | 0.789 | +0.000 |
| flat_carry_s2 | 501-550 | 0.842 | 551-600 | 0.845 | +0.006 |
| flat_reset_s2 | 501-550 | 0.789 | 551-600 | 0.789 | +0.000 |

</details>



<details markdown="1">
<summary>Training</summary>

| run | minutes | lifetimes per second | last update: credit, blind unchanged, blind changed, entropy (sampled training batch) |
| --- | --- | --- | --- |
| indexed_carry_s0 | 16.3 | 157.5 | 0.871, 0.900, 0.102, 0.017 |
| indexed_reset_s0 | 16.4 | 156.1 | 0.786, 0.496, 0.502, 0.163 |
| flat_carry_s0 | 15.1 | 169.3 | 0.865, 0.879, 0.130, 0.029 |
| flat_reset_s0 | 16.1 | 159.3 | 0.787, 0.502, 0.509, 0.145 |
| indexed_carry_s1 | 16.2 | 158.1 | 0.873, 0.897, 0.093, 0.023 |
| indexed_reset_s1 | 16.4 | 156.1 | 0.789, 0.505, 0.511, 0.174 |
| flat_carry_s1 | 15.4 | 166.5 | 0.872, 0.895, 0.099, 0.022 |
| flat_reset_s1 | 16.2 | 158.2 | 0.789, 0.501, 0.511, 0.135 |
| indexed_carry_s2 | 16.3 | 157.0 | 0.874, 0.898, 0.096, 0.018 |
| indexed_reset_s2 | 16.5 | 155.6 | 0.789, 0.499, 0.493, 0.153 |
| flat_carry_s2 | 15.3 | 167.4 | 0.849, 0.783, 0.228, 0.022 |
| flat_reset_s2 | 16.1 | 159.3 | 0.787, 0.491, 0.529, 0.159 |

</details>

## The learned kitchen handoff and the private signal

For the handoff, an indexed GRU estimated the partner’s preference from recorded encounters. It trained for 30 epochs, with 16 sequences per batch. A separate 128-unit cook imitated a handoff skill for three epochs on 35,021 training examples. A fixed rule chose which skill to execute. The two rows test committing immediately and allowing a scripted probe. The evaluation paired intact and erased histories on the same 64 lifetimes.

| variant | B7-4: mean return, intact (at least 48.3) | B7-5: intact - erased, unchanged returns | changed returns | all returns | first meetings |
| --- | --- | --- | --- | --- | --- |
| commit_only | 59.13, PASS | +3.51 [+1.83, +5.23], PASS | -5.57 [-8.73, -2.64] | +2.25 [+0.82, +3.74] | 0, identical |
| scripted_probe | 58.44, PASS | +6.90 [+5.89, +7.88], PASS | -4.22 [-6.71, -1.73] | +5.19 [+4.30, +6.07] | 0, identical |


<details markdown="1">
<summary>Private signal and the price of clarifying</summary>

| contrast | gain per encounter | share kept by the shortcut | G2 (slot model: 8 ticks, clarify 1, 64 encounters) |
|---|---|---|---|
| reuse (minus reset) | 0.68 [0.60, 0.75] | 0 | 0.76 |
| association (minus keyless) | 0.94 [0.85, 1.03] | -0.39 | 1.44 |
| revise (minus no-change) | **0.08 [-0.01, 0.16]** (under .15: not admitted) | 0.89 (within .9) | 0.79 |
| evidence gathering, minus never-clarify | 0.98 [0.89, 1.06] | -0.44 | 0.27 |
| evidence gathering, minus always-clarify | 0.58 [0.50, 0.66] | 0.14 | 2.42 |
| preservation's stake, matched-budget probe | **0.26 [0.11, 0.42]** per affected return | | 0.97 (audit) |

</details>



<details markdown="1">
<summary>Alternative policies for the private signal</summary>

| | revise (share kept by no-change) | stake scored by efficiency (not the study's probe) | frequency |
|---|---|---|---|
| engine timing, 32 encounters (the study's) | 0.26 (.67) | 0.21 | .037 |
| engine timing, 64 encounters | 0.69 (.10) | 0.15 | .059 |
| G2 timing, 32 encounters | 0.34 (.50) | 0.22 | .038 |
| G2 timing, 64 encounters (G2's cell) | 0.81 (-.10) | 0.22 | .067 |

</details>

## October’s lever experiment

The default was 1,000 recurrent PPO updates of 256 newly drawn games per update. The keyed learner stored 64 GRU units per tag. A shared GRU used one state for the entire stream. An episodic variant saved a snapshot at each encounter. Training usually rewarded the probability of a match, and evaluation played the learner’s most likely action. The full October report gives the alternatives for hidden tags, observation noise, changing reliability, memory size, longer training and time apart.

[Read all lever tables and training curves (PDF)](/assets/returning-partners/tables/october-lever-experiments.pdf).

### Sources and further reading

The tables are transcribed from the matched-history confirmation (September 15), the matched-pair and cook-only audits (September 18), the live kitchen and steady-game reads (September 28), the drift screen (September 30), and the October 12 lever report. [Duan et al., RL²](https://arxiv.org/abs/1611.02779) · [Full October kitchen comparison](/blog/returning-partners/one-partner-four-kitchens/).
