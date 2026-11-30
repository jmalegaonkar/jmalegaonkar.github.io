---
layout: post
title: "Returning Partners: How Do You Know an AI Teammate Actually Remembers You?"
# password: "partners"  # uncomment to turn the password box back on
---

Think about how effortlessly humans keep track of the people we work with. When you meet someone new, you start gauging how they operate almost immediately (how fast they move, what they prioritize, where they tend to get stuck) and you adjust your own behavior to match. More importantly, that model doesn't vanish when the shift ends. If you haven't worked with someone in a month, you don't start from scratch when they walk back in; you pull up a stored model of their habits.

In a kitchen, if I know you always wash dishes first, I'll head straight to prepping ingredients without asking. And if you suddenly switch it up and start prepping instead, I have to notice, adapt on the fly, and update my model of you for next time.

That everyday intuition is what kicked off this project. Most of multi-agent reinforcement learning (zero-shot coordination, ad hoc teamwork, meta-RL) has gotten very good at studying *first meetings*. Every episode starts with a clean slate, as if every teammate is a stranger you'll never see again. Real-world collaboration isn't like that. Whether it's a household robot cooking with a family, a warehouse fleet, or an AI coding assistant, partners come back. I wanted to know if we could model and train agents for **returning partners**, using ad hoc teamwork, reinforcement learning, and continual learning to build agents that remember specific teammates and update those memories when people change.

When I started digging into the literature, I found a paper by [Mon-Williams and colleagues](https://papers.nips.cc/paper_files/paper/2025/file/0b8e8bfc40184226888e821620b216c9-Paper-Conference.pdf) that reinforced the gap. They showed that an ordinary recurrent agent in Overcooked can implicitly learn a partner's task speeds and adapt if those speeds switch mid-game. In their discussion, they explicitly proposed testing whether saving and restoring that hidden state would help when the same partner returned. They left it as future work.

So, with my advisor Eugene, I set out to study that exact problem: what should an AI teammate remember about you when you return, especially if your habits have drifted while we were apart?

We eventually had to pause the drifting-teammate part. We ran straight into a much more basic wall: **even if a teammate plays the exact same way every single time, how do you actually prove an agent remembers what worked with *them*?**

Over a few months of experiments in Overcooked, we learned that partner memory is surprisingly easy to fake:

* High reunion scores and memory-erasure tests can both look like "memory" when the agent is doing nothing of the sort.
* Agents trained with RL can beat a memory-equipped baseline across a full lifetime while completely ignoring who did what.
* Even when an agent genuinely relies on its past notes, borrowing a look-alike stranger's notes can recover **82%** of the benefit.

This post is the story of how we broke our own assumptions about partner memory, the single-decision test we built to actually measure it, and the three questions we're left with.

---

Next: [Before the Kitchen: Sanity-Checking Memory in Toy Worlds](/blog/returning-partners/before-the-kitchen/)
