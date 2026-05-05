# Work Principles

*Miravel Systems — Built with purpose.*

---

These principles govern how work is done at Miravel Systems day to day. They translate the company’s values into practice. They are not rules handed down from above — they are the habits and disciplines that produce consistently good work.

---

## Understand before you build

No work begins without a clear understanding of what the outcome should be and why it matters. Ambiguity is not a starting condition; it is a problem to resolve before development starts. If a requirement is unclear, the right response is to ask, not to assume. If a client’s goal seems misaligned with their proposed solution, the right response is to raise it, not to build it anyway.

We invest time at the beginning to avoid expensive misalignment later. Discovery and definition are part of the work, not overheads before it.

---

## Communicate early and honestly

Problems that surface early are manageable. Problems that surface late — because someone avoided a difficult conversation — are expensive and trust-damaging.

If something is taking longer than expected, say so before the deadline, not after. If a technical approach is not going to work as planned, raise it as soon as you know, not when it has already caused delay. If you are uncertain about something, say you are uncertain. The standard here is not to be perfect; it is to communicate honestly so that good decisions can be made.

---

## Write code for the next person

Code is not written for the machine alone. It is written for the next developer who reads it, modifies it, or debugs it — which may well be yourself in six months. Clarity is an act of respect and good engineering.

This means: meaningful names, clear structure, logical organisation, appropriate comments where intent is not obvious, and no clever tricks that save three lines at the cost of comprehension. We measure good code not only by whether it runs, but by whether it can be understood and maintained.

---

## Test your assumptions

Confidence in untested code is not an asset. We test what we build, not because we expect to be wrong but because we know that assumptions about edge cases, input states, and system interactions are where errors live.

Tests are documentation. They tell the next person what a piece of code is supposed to do. Writing tests is part of building the thing, not an optional addition after the thing is built.

---

## Take the simplest adequate solution

Complexity introduced without necessity is a liability that compounds. When two solutions would serve the same purpose, prefer the simpler one. This is not a preference for cheap work — it is a preference for work that is easy to understand, easy to change, and easy to reason about under pressure.

Before adding a layer of abstraction, a new dependency, or an architectural pattern, ask whether this genuinely helps or whether it is a solution to a problem that does not yet exist.

---

## Document decisions, not just code

The hardest things to reconstruct later are not what the code does but why a particular decision was made. Why was this approach chosen over that one? What constraint were we working under? What trade-off did we accept and why?

Decisions with material consequences should be recorded. This applies to architecture choices, significant technical trade-offs, and anything that would need explaining if someone unfamiliar with the project had to pick it up tomorrow.

---

## Finish things properly

A task is not complete when the code runs. It is complete when it is tested, reviewed, documented where necessary, and integrated cleanly. Leaving things 90% done is a discipline problem, not a time problem.

We do not move on to the next thing until the current thing is finished to a standard we would stand behind. Incomplete work accumulates into technical debt and erodes the quality foundation the company is built on.

---

## Review work with honesty, not with performance

Code review is a quality tool, not a social ritual. A good review engages with the substance of the work: does it do what it should, is it well-structured, does it introduce risks, are there better approaches?

Feedback should be honest, specific, and constructive. Approval without attention is worthless. Criticism without care is not helpful. The standard is: say what is true, say it clearly, and say it in a way that helps the work improve.

---

## Leave things better than you found them

When you touch code, documentation, or a process, take a moment to improve it if you can. Not a major refactor — that is a separate piece of work — but small, continuous improvements: a clearer variable name, a missing test case, an outdated comment corrected.

Over time, this habit keeps the codebase in good health without requiring large, disruptive clean-up efforts.

---

*Good work is not a single decision. It is the sum of many small decisions made consistently, across a long time.*
