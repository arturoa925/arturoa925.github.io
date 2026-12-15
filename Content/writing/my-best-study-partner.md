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

On the LeetCode problem, it draws the array before I code. A line of code can hide the step it takes. The array cannot. Each index I mean to move stays a mark I can point at. Open the editor first and a wrong step already looks like code.

On the design topic, it sketches the server diagram before we add a cache. A cache on a blank sketch is a box I can name and cannot defend. The box has no job until I can point at the failure it stops.

The first system design lesson was that sequence, starting as a single server. One machine answers a request, and every request waits on the same processor, memory, and connection out. It fails when more arrive than that machine can finish. Only then does a load balancer go on the drawing. Spreading the requests removes the ceiling of one process, and it adds a failure the single server did not have: shared state. A write accepted on one machine is invisible to a read served by another, unless something shares it.

Caching is next, because the balanced diagram still repeats work. The same read, with an answer that has not changed, goes back to the origin every time. A cache decides what may be stale, and for how long. A fast wrong answer is a new bug.

Redis answers a different failure. A cache inside one process is invisible to the other machines, so the shared store sits outside all of them, and an entry leaves when the reason for keeping it expires. A CDN is last, for bytes that are never computed per request. A static file can sit at an edge near the reader and never touch the origin.

Each piece was added only when the previous design failed. In that order I can say which failure paid for which box.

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
