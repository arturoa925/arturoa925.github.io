---
image: https://arturoa925.github.io/images/og.png
layout: PostPage
date: 2026-12-11 09:00
tags: DSA, Process
description: One LeetCode problem or one system design topic a day. I have working storage for one, and the next problem overwrites it.
---
# One problem a day

One LeetCode problem or one system design topic a day. That's the whole routine.

Ten problems on a Sunday feels like a serious session. The list shrinks, the time looks full, and it is easy to call that work. By Wednesday the patterns from that session are thin. I have working storage for one problem at a time.

## Where the session turns

A new problem asks me to hold its dynamics: the constraints, the approach that failed, and the logic of why the next try is different. That is the whole storage. It fits this problem. It does not fit the next one stacked on top of it.

The moment I jump straight into another problem, that storage is overwritten. What I just learned goes right out the window, before the logic has settled.

A different type makes it worse. The new problem does not use the reason I just built, so nothing in it reminds me of the last one. A window and a graph are not two passes over the same logic. Grinding through a mixed list does this on every problem. The count goes up, and the session gets more confusing, because nothing stays in storage long enough to become something I can explain.

The first problem still gets a real pass. A few problems later I am matching the prompt to a shape I know and filling in steps. That is the ceiling. The question stops being why this works and becomes whether the code looks like the last one that passed. Skimming is fast, so the list feels like work, and the steps it leaves do not survive a small change in the prompt.

## What still fits

One topic is small enough that I stop before that turn, and before I load anything else. Slowing down is what lets the dynamics settle while they are still the only thing in storage. That leftover attention is what a passing solution skips.

**The trade-off.** A correct answer still costs something. A dictionary answers "have I seen this value?" in constant time, and it spends memory proportional to the input. On a sorted array, two pointers find a pair that sums to a target with no extra memory. If the array is not sorted, that version pays for a sort first, and the sort can cost more than the dictionary. If the problem also wants the original positions, I have to carry the old indexes or the answer is wrong.

Both can pass. The slow pass is for naming which cost this constraint wants. Once I am tired I grab the version I remember and never say what I gave up, so when the constraint flips I cannot tell which part broke.

**Why it works.** Take the smallest window of a string that contains every character in a pattern. The right edge advances until the window holds what the pattern needs. The left edge advances while it still holds that, because each step drops a character the answer does not need. I keep the smallest window where that stayed true. If I can say which edge may move and why, a different story with the same shape is recognizable. "Expand, then shrink" is a script. The next variant makes that script look unfamiliar, and I start over.

A design topic splits the same way. A write that waits until every replica has the new value is consistent, and slow, because the caller waits on the slowest copy. A write that returns once the primary has it is fast, and a read from a replica that has not caught up comes back stale. Splitting one database into several buys throughput, because each node writes a slice instead of the whole set, and it adds a failure a single database did not have: one request can succeed on one node and fail on another. One topic is enough time to pick the failure I will accept and name what I get back. A second topic in the same sitting overwrites that choice before I can say why I made it.

**The part that snags.** It is usually small. An off-by-one when the left edge moves. A base case I skipped. A line I read as the easy path. In a long session the next problem is waiting, so the snag gets a guess. Under the ceiling I stay. I change one value and [trace it by hand](/writing/pre-code-routine) until the wrong step is obvious. It clicks when I can change the input again and predict the next step before I write it. A guess that happens to pass is not a step I understand.

## What actually compounds

A second problem the same day spends the attention tomorrow's session needed, so the next day hits the ceiling sooner.

What compounds is one rep I can still explain tomorrow. One topic, including the cost and the snag, then stop. I load the next problem the next day, when this one no longer has to occupy storage. After enough of those days the shape shows up before I reach for a template: a prompt that wants a cheap lookup, a design that has to choose a stale read or a slow write, a window that may shrink only while its condition still holds.

That shorter walk, from the prompt to the reason, is the instinct. It shows up after I have explained the why often enough that the explanation gets smaller.

Consistency is not a tally of problems finished. It is one problem in storage long enough for the logic to settle. Finish it. Leave the next one for tomorrow.
