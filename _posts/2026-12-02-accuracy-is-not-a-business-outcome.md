---
title: "Accuracy Is Not a Business Outcome"
date: 2026-12-02 00:08:00 -0600
description: "The model was 99% accurate. Six months later the recruiters were back on the spreadsheet. Three questions for the next vendor demo."
series: "Field Notes #8 · The Hiring Machine"
---

The demo was beautiful.

Ninety-nine percent accuracy on the test set. The vendor's engineer clicked through the dashboard like he'd done it a thousand times — because he had. Leadership applauded. Somebody said "game-changer" out loud, in a meeting, with witnesses.

Six months later the recruiters were back on the spreadsheet.

<!--more-->

Nobody announced it. There was no memo, no post-mortem. The model just sat there, next to the dashboard nobody opens and the CRM module that got "rolled out" and quietly shelved. Every company has a shelf like this. Go look at yours.

Here's what happened, and it's the same thing every time: the system was 99% accurate at something the recruiters didn't need.

A recruiter who can't explain why she advanced a candidate is a recruiter who can't defend the hire when it goes sideways — to her manager, to HR, to a lawyer. "The model said so" is not a defense. It's barely a sentence. So she did the rational thing: she went back to the tool that let her show her work, even though it was slower. The spreadsheet never asked her to trust it.

This is the tension nobody puts on the slide. The most powerful models are usually the least explainable, and explainability sometimes costs you accuracy points. A model that's 2% less accurate but shows its reasoning will beat the black box every time — not on the test set, but in the only place that matters: Tuesday morning, when a real person has to act on what it says.

Accuracy measures the model against the past. Adoption measures the system against the business. Those are different tests, and only one of them pays.

And it isn't just hiring. The pattern is everywhere once you see it. The recommendation algorithm that maximized engagement time while the users wanted a balanced feed. The support chatbot with a beautiful deflection rate and customers who would have preferred a human being. The metric went up; the outcome went down. That's not a paradox. That's what happens when you optimize the demo instead of the job.

A survey of 945 CIOs and CTOs at large companies found 84% have cancelled an AI project because the legacy system underneath couldn't support it. The model wasn't the problem. The system it was plugged into was.

So here's the reframe I'd hand any leader sitting through one of these demos. The purpose of putting AI in a business was never to use AI. It was to solve a business problem and improve outcomes for the people doing the work. AI is one tool that might do that. If a simpler tool does it better, you pick the simpler tool and you don't apologize for it.

Three questions for the next vendor demo. First: "Show me the 1%." Not the accuracy — the failures. What does it get wrong, and what happens downstream when it does? Second: "Who overrides it, and why?" If the answer is "nobody ever does," you're not looking at a good model, you're looking at a rubber stamp. Third: "What changed in the business after deployment?" Not the metric. The business. Fewer hours? Better hires? Fewer good people thrown away? If they can't answer that one, you're buying a dashboard, not an outcome.

The business objective was never 99%. It was better hires, faster, with fewer good people thrown away. Measure that, or admit you're optimizing the demo.

---

*(The hiring system in these posts comes from a graduate design exercise — I worked through the design in coursework; it was never built or shipped.)*
