---
layout: post
title: "4. Is It You, or Just Someone Like You?"
permalink: /blog/returning-partners/is-it-you/
# password: "partners"  # uncomment to turn the password box back on
---

By the end of Section 3, we had a learned agent that genuinely used linked history. When a familiar teammate returned, the agent relied on which past opening went with which outcome.

That immediately raised the sharpest skeptical question of the entire project: **if two cooks open the game the same way and respond well to the same handoffs, why does the agent need *your* specific record at all?**

## The Look-Alike Test

To give the wrong notebook a fair shot, we stopped comparing a partner's own record only against a random stranger's. Instead, we used separate calibration games to rank a bank of other partners by how similar their 50-step openings looked to the returning teammate, and then handed the cook the **nearest look-alike's** genuine record.

On two casts we had already inspected, the partner's own record beat the nearest look-alike by **+25.1 points** and **+10.4 points**. Then we froze the rule and trained ten brand-new partners for a clean confirmation test:

| Record given to the cook (fresh confirmation cast) | Score |
|---|---:|
| Partner's **own** record | **65.9** |
| **Nearest look-alike's** record | **58.4** |
| **Random donor's** record | **25.2** |
| **Hybrid** (target's own openings + look-alike's outcomes) | **66.0** |

The punchline was humbling. On the untouched cast, the partner's own record led the nearest look-alike by **+7.5 points** (`[4.2, 11.4]`), falling short of the 10-point confirmation bar we had set in advance. Put another way, **borrowing a look-alike stranger's notebook recovered 82% of the advantage over a random donor**.

Even more telling was the hybrid arm: keeping the returning teammate's own openings while plugging in the *look-alike's* outcomes scored **66.0**, effectively tying the own record. The remaining 7.5-point gap wasn't about secret individual quirks; it was mostly about how readily the donor's openings matched during retrieval.

*(One honest caveat: opening similarity isn't magic. When we expanded the donor bank, the closest-looking match for one partner (seed 76) actually supplied a record **49.1 points worse**. Two people can start a shift the same way and still need different things once the kitchen gets busy.)*

<!-- TODO: Add your personal take here, e.g., whether the 82% look-alike recovery felt like a letdown or a useful reality check ("if two cooks play the same way, transferring experience between them is actually what you want a good teammate to do"). -->

## Style vs. Identity vs. Relationship

The look-alike result forced us to be much more precise about what our experiments actually proved. When a teammate returns, there are three very different things an agent might be relying on:

* **Behaviour-keyed retrieval (style):** recognizing *how* someone plays from their opening and pulling up what worked with people who play like that.
* **Individual identity:** knowing *who* this specific person is, even when their opening looks identical to someone else's.
* **A relationship (shared agreement):** something the two of you worked out together, which requires *both* sides to remember the shared history.

Because our Overcooked partners are frozen policies that never remember the cook, a true relationship is outside the experiment. And without deliberately constructed "twins" who open identically but need opposite responses, what we measured is **behaviour-keyed retrieval**, not individual-specific memory.

This mirrors what cognitive science has found in humans. In **Hawkins et al. (2023)**, people who built conventions for abstract shapes in round-robin games carried much of that knowledge over to brand-new partners. And in **Collins & Koechlin (2012)**, when people encountered a previously learned strategy paired with a *brand-new* contextual cue, they recovered it just as fast as with its old cue, relying on outcomes to retrieve a stored playbook rather than needing the exact same label.

## Keeping Scores Honest: The Newcomer Reversal

One final check kept us from overclaiming how well these learned memory agents generalize to real teamwork.

When we moved our imitation-trained students from validation to a brand-new cast of partners, their advantage *over* the opening-only reader went **up**. If we had only reported relative gains, the students would have looked stronger on the new cast.

Look at the raw scores with strangers, though, and the story flips:

* The students' absolute newcomer score actually **fell**, from **34.4 to 24.1**.
* They only looked better relative to the opening-only reader because the reader cratered even harder, from **59.1 down to 19.8**.

We saw the exact same trap when we tested a learned "trust rule" that decided, shift by shift, whether to rely on the student's memory or defer to the opening reader. Across three casts, that rule beat random switching at the same rate by **+3.4 to +4.7 points**, yet on the cast with the weak reader, it still finished **10.4 points below** simply leaving the student in charge.

Relative gains over a baseline can hide a lot of sins. Whenever you evaluate partner memory, the raw team scores (both with regulars *and* with strangers) need to sit right beside the headline numbers.

<!-- TODO: Optional brief closing thought transitioning into the wrap-up (what happened to drift + the three open questions). -->

---

Prev: [3. The Single-Decision Test: 200 vs. 60](/blog/returning-partners/single-decision-test/) &middot; Next: [5. What Happened to Drift, and Three Questions Worth Pursuing](/blog/returning-partners/drift-and-open-questions/)
