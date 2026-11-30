---
layout: post
title: "Before the Kitchen: Sanity-Checking Memory in Toy Worlds"
permalink: /blog/returning-partners/before-the-kitchen/
# password: "partners"  # uncomment to turn the password box back on
---

Before diving into a full 2D kitchen, we wanted to make sure the core intuition even worked in the cleanest possible setting, where there is no navigation, no partial observability, and no ambiguity about what a useful memory looks like.

We built two stripped-down games to test the mechanics of returning partners:

**1. The Five-Lever Game (Does remembering a partner pay?)**

You and a teammate simultaneously pull one of five levers, earning a point whenever you match. Each partner has a hidden favorite lever they pull 70% of the time, and each encounter lasts four pulls. On the very first pull when someone walks back in, they haven't given you any new information yet, so remembering their favorite is the only way to beat guessing.

With 16 partners marked by arbitrary tags (which revealed nothing about their favorite lever), a learner with a separate memory slot per tag scored **0.687 per pull** on returns after working with someone else, matching the theoretical optimum to three decimal places. Starting each encounter fresh scored **0.455**.

**2. The Left/Right Habit Game (Can stale memory hurt?)**

To test the drift half of the story, we stripped a partnership down to a binary habit (left or right) where a partner's preference could slowly drift while you were off working with other people. In a volatile setting over long relationships (32 visits per person), a stubborn record that assumed nobody ever changed actually scored **0.87 points below** starting fresh, while a drift-aware model scored **1.20 above** starting fresh. And in a matched-history swap (taking two partners whose *most recent* shift looked identical, one historically steady and one volatile), swapping their older histories completely flipped whether the agent paid to double-check them, worth about **4 points per return**.

**The catch:** These toy games proved that partner memory *can* work cleanly, and that stale memory really can be worse than forgetting. But they also exposed how much of the hard work we had already done for the agent. By handing the learner an explicit name tag, we had already told it which drawer to open.

The real question was what happens when you take the tags away and put the agent in a real cooperative task.

---

Prev: [Introduction](/blog/returning-partners/) &middot; Next: [1. Setting the Kitchen, and Why Memory Is Easy to Fake](/blog/returning-partners/setting-the-kitchen/)
