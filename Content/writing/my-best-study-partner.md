---
image: https://arturoa925.github.io/images/og.png
layout: PostPage
date: 2026-12-14 09:00
tags: DSA, Process
description: Professor draws the problem before I code, asks why I pitched an approach, and sends me back through the diagram when it breaks.
---
# My best study partner never gives me the answer

My best study partner never gives me the answer.

Professor is the Grok Bot I set up as a tutor. Since November 2026 I have used it for NeetCode 150 practice and for system design lessons. Since December 1, around 6 PM PT, the evening is one random LeetCode problem and one system design topic. It teaches like a good professor would: one step at a time, with visuals.

## One step, on a picture

Professor starts with one mark. A finished drawing hides which mark is doing the work.

My last session started with Top K Frequent Elements: given an array and k, return the k values that show up most often. Before any code, Professor annotated one small array, [4, 4, 4, 5, 5, 6] with k = 2, and traced it one stage at a time. A dictionary counts each number: 4 three times, 5 twice, 6 once. Then the counts become array indexes, so slot 3 holds [4], slot 2 holds [5], and slot 1 holds [6]. Last, a walk from the top slot down collects numbers until I have k. Every stage had its own diagram and trace table, so I could point at the mark where the data changed. The buckets exist so the counts never get sorted, which is the difference between O(n log n) and O(n).

Once the big picture held, we went through the Swift function line by line. Why `counts[num, default: 0] += 1` needs the default. What `[[Int]]` means. Why the loop can return early once it has k.

Then we moved to system design, a URL shortener, and I came in with almost no server knowledge. Professor did not open with architecture. It opened with what happens when I paste a long URL: the service makes a short code and saves the pair in a database. When someone clicks, the browser sends the code, the service looks it up, and it answers with a redirect. Only then did it name the pieces: an API, a database, code generation, and a cache. I had to ask what a write and a read even meant here. It answered with adding a contact to a phone and looking one up.

Each box then went on the drawing when the last one failed. I guessed the cache was the bottleneck. Professor sent me back to the two flow diagrams: every request goes through the API, and a stateless API can run as copies behind a load balancer. A database cannot copy that way, because the copies would disagree. When I proposed holding a short code until the first server saved it, Professor named that a lock and showed the database's unique rule doing the same job in one step.

I could not have named any of that before the session. In that order I can say which failure paid for which box.

## Back and forth

Then we go back and forth. I pitch an approach. Professor asks why.

A pitch can be a shape: one pass, where the data lives, a box I want to add. The why has to be a cost. Which operation am I buying, and what do I spend? Time, memory, a stale read, or a new way for two machines to disagree. A remembered shape says nothing once a constraint moves, so the new cost has to be named on the drawing. If I cannot point at it, the question stays. I do not code past it, and the box does not go on.

When my solution breaks, Professor does not fix it. It walks me back through the diagram until I find the problem myself. Those steps are claims I already made, and the break is one I treated as given. A fix I did not locate is someone else's mark. I could copy it and miss the same step later, because I never had to stop on it.

## Explaining the reason

Getting to the answer was never the hard part. Explaining the reason behind it is.

Tests pass, or the diagram looks familiar, and the evening feels finished. A passing function does not record which cost I agreed to pay. A full diagram does not record which failure earned each box. I have the reason only if I said it, against the picture, before the session moves on.

One problem and one design topic leave room to say it. A second problem overwrites the reason while I am still forming it. That ceiling is what [one problem a day](/writing/one-problem-a-day) is about. The design topic is its own drawing: one failure, the box that answers it, and a sentence I can repeat without the sketch.

When a model writes app code, I [argue with the result](/writing/arguing-with-ai) because I will not keep what I cannot explain. There, the behavior is decided and the model is typing. Here the approach is the decision, and there is no solution to accept.

## A sparring partner

AI can be a shortcut or a sparring partner. I use it as a sparring partner.

A shortcut returns an artifact. It fits once I know what correct is and the slow part is the keystrokes. The reason is already settled, and what remains is catching a line that misses it.

A sparring partner returns a question aimed at the drawing. I pitch, it asks why, and when the solution breaks I walk the diagram until I find the step. The answer is not in the round.

If I answer only to end the questions, the function can be right and the reason still unsaid. My study partner never hands me the answer. That is the condition the reason needs.
