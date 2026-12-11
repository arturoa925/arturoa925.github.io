---
image: https://arturoa925.github.io/images/og.png
layout: PostPage
date: 2026-12-11 09:00
tags: DSA, Process
description: One LeetCode problem or one system design topic a day. Staying under the ceiling is what makes the pattern stick.
---
# One problem a day

One LeetCode problem or one system design topic a day. That's the whole routine.

Ten problems on a Sunday feels like a serious session. The list shrinks, the time looks full, and it is easy to call that work. By Wednesday the patterns from that session are thin. Ten is not too many problems to learn. Past a point in the sitting, understanding turns into skimming, and a skimmed pattern does not keep.

## Where the session turns

A new problem asks for one kind of attention. I hold the constraints, try an approach, watch it fail, and keep the failure in mind for the next try. That attention runs out. The first problem gets a real pass. A few problems later I am still typing, but I am matching the prompt to a shape I already know and filling in the steps.

That turn is the ceiling. Before it, the question is why this solution works. After it, the question is whether the code looks like the last one that passed. Only the first one lasts, because only the first one stored a reason.

Skimming is fast, which is why the long session feels productive while it is happening. What it stores is a sequence of steps. Change one detail in the prompt and the sequence no longer fits. I could repeat the pattern while the example was on the screen. Once the example was gone, I could not explain it, so it faded.

## What still fits

One topic is small enough that I stop before that turn. The attention left over is what a passing solution skips.

**The trade-off.** A correct answer still costs something. A dictionary answers "have I seen this value?" in constant time, and it spends memory proportional to the input. On a sorted array, two pointers find a pair that sums to a target with no extra memory. If the array is not sorted, that version pays for a sort first, and the sort can cost more than the dictionary. If the problem also wants the original positions, I have to carry the old indexes or the answer is wrong.

Both can pass. The slow pass is for naming which cost this constraint wants. Once I am tired I grab the version I remember and never say what I gave up, so when the constraint flips I cannot tell which part broke.

**Why it works.** Take the smallest window of a string that contains every character in a pattern. The right edge advances until the window holds what the pattern needs. The left edge advances while it still holds that, because each step drops a character the answer does not need. I keep the smallest window where that stayed true. If I can say which edge may move and why, a different story with the same shape is recognizable. "Expand, then shrink" is a script. The next variant makes that script look unfamiliar, and I start over.

A design topic splits the same way. A write that waits until every replica has the new value is consistent, and slow, because the caller waits on the slowest copy. A write that returns once the primary has it is fast, and a read from a replica that has not caught up comes back stale. Splitting one database into several buys throughput, because each node writes a slice instead of the whole set, and it adds a failure a single database did not have: one request can succeed on one node and fail on another. One topic is enough time to pick the failure I will accept and name what I get back. Several topics in one sitting is enough time to name the pieces.

**The part that snags.** It is usually small. An off-by-one when the left edge moves. A base case I skipped. A line I read as the easy path. In a long session the next problem is waiting, so the snag gets a guess. Under the ceiling I stay. I change one value and [trace it by hand](/writing/pre-code-routine) until the wrong step is obvious. It clicks when I can change the input again and predict the next step before I write it. A guess that happens to pass is not a step I understand.

## What actually compounds

Past the ceiling, extra problems are a different activity: template review, with less attention than the first one had. They also spend the attention tomorrow needed, so the next session hits the ceiling sooner.

What compounds is a rep I can do again tomorrow. One topic, including the cost and the snag, then stop. After enough of those days the shape shows up before I reach for a template: a prompt that wants a cheap lookup, a design that has to choose a stale read or a slow write, a window that may shrink only while its condition still holds.

That shorter walk, from the prompt to the reason, is the instinct. It shows up after I have explained the why often enough that the explanation gets smaller. A long session can review a pattern that is already solid. The first pass needs its own day.

Consistency is not a tally of problems finished. It is staying under the point where I stop thinking. One problem or one topic. Finish it. Leave the rest for tomorrow.
