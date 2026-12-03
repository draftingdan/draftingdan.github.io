---
title: "When They Override the AI 60% of the Time, Don't Retrain the Model"
date: 2026-12-02 00:09:00 -0600
description: "A high override rate is data about the people and the process, not just the model. Investigate before you retrain."
series: "Field Notes #9 · The Hiring Machine"
# linkedin_url: "https://www.linkedin.com/posts/..."   # original posted 2026-10-25
---

Picture a hypothetical AI hiring system going live. The team is excited. The vendor has shown the demo, the accuracy numbers look good, and the recruiters are supposed to start using it.

Within a few weeks, they're overriding its recommendations 60% of the time.

<!--more-->

The vendor's answer is the one you'd expect: more training data, a bigger model, retrain it.

Six weeks later, the override rate hasn't moved.

They spent six weeks improving something without first establishing what was wrong.

A 60% override rate isn't automatically a model problem. It's a signal that something isn't working between the model, the people, and the process.

The technology reflex is to retrain. The better reflex is to investigate first.

Before you touch the model, ask the questions that actually tell you what's going on:

Do the recruiters trust it? If they don't, why? Would more accuracy actually change that?

Does it reduce their real work, or does it add a review step on top of the old process?

If they had the choice, would they keep using it?

What are they seeing that the model isn't? Is there information they're using that the system was never designed to capture?

Those questions matter more than the accuracy score alone. They're usually answered by watching how people actually work, not by reading the dashboard.

This is the same pattern I've seen with legacy systems.

The person who keeps a spreadsheet open "just in case" is telling you something about the system. Maybe it doesn't do what they need. Maybe they don't trust it. Maybe they're compensating for a business rule nobody documented.

Nobody keeps a parallel process running without a reason.

The override log is effectively the beginning of a requirements document, written by the people who use the system every day. It won't tell you everything, but it tells you where to start asking questions.

Overrides are feedback, not necessarily failure.

A high override rate deserves investigation. So does a system nobody ever overrides. Neither number tells the whole story.

Before you retrain the model, find out what the people using it are trying to tell you.

The answers might be in the override log.

---

*(The hiring system in these posts comes from a graduate design exercise — I worked through the design in coursework; it was never built or shipped.)*
