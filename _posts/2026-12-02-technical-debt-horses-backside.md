---
title: "Technical Debt: A 2,000-Year-Old Horse's Backside"
date: 2026-12-02 00:01:00 -0600
description: "Roman horses didn't really size the Space Shuttle. But the pattern behind the folklore is real, and it's sitting in your oldest system."
series: "Field Notes #1 · The Parables"
# linkedin_url: "https://www.linkedin.com/posts/..."   # add the original March 2026 post URL to show the "Originally a LinkedIn post" link
---

There's an old story that two Roman horses had a say in how NASA built the Space Shuttle. Good story. Bad history. But if you've ever kept a database field because nobody knows what breaks when you remove it, you know why the story sticks.

<!--more-->

Here's how it goes. The Shuttle's solid rocket boosters were built in Utah and shipped by train to Florida, so they had to fit through railway tunnels. American trains run on the standard gauge: four feet, eight and a half inches between the rails.

Why that number? Because, the story says, English engineers laid the first American railroads using the gauge they'd always used. They got it from the tramways that came before the railways, which were built with the same jigs and tools as the old wagons. The wagons had that wheel spacing to fit the ruts worn into Roman roads in Britain. And the ruts were that width because Roman war chariots were built to fit two horses, side by side.

Punchline: the most advanced vehicle ever flown was sized by two horses' backsides. Nobody chose the horse. Everybody inherited it.

It's a great story. It's also folklore. The *Defense Standardization Program Journal* — published by people whose actual job is standards — has debunked the chariot-to-railroad link. The real history is messier and far less quotable than a straight line from Rome to Cape Canaveral.

So why tell it at all? Because the history is wrong and the pattern is right. I have watched the real version of it happen in software for fifteen years.

Here's my definition, refined over a decade and a half of reading other people's code:

> Technical debt is a series of historical decisions — often logical at the time — that continue to dictate what you can and cannot build today.

Not bad decisions. That's the part people miss. Even in the story, the rut in the road wasn't a mistake; it was the right width for the chariot. The debt comes later, when the chariot is long gone and the road is still there, quietly telling every wagon, tram, train, and spacecraft what shape it's allowed to be.

I can show you the ruts in any system old enough to have them.

There's the "temporary" table added in 2008 to survive a quarter-end. Eighteen years later, four reports, two integrations, and one department's entire workflow run through it. Nobody remembers why it exists. Everybody's afraid to touch it. It's load-bearing.

There's the nightly batch job nobody is allowed to reschedule, rename, or look at directly, because three things no one can name will break if it runs at the wrong time. It was written for a business that no longer exists, keeping a schedule nobody chose.

There's the seventeen-year-old application itself — the Roman road. Every new feature, every integration, every "quick win" has to fit the gauge. The business has changed completely around it. The gauge hasn't moved a fraction of an inch.

And here's what I want the owner living with that system to hear: nobody voted for this.

Nobody sat in a meeting and chose the mess. They chose the deadline. They chose the budget. They chose the workaround that worked on a Friday afternoon and was still working the following Monday — and every Monday for eighteen years after that. Debt builds one right choice at a time. That's why blame is useless here, and archaeology isn't.

Because you can't fix what you don't understand, and you can't understand it from the code alone. The code tells you what the rut looks like. It doesn't tell you about the chariot. For that you have to ask: what problem was this solving, for whom, under what deadline, with what tools? The answer is almost always reasonable. That's what makes it debt and not damage.

So what do you do with a road full of ruts?

You don't rip up the road. The business drives on it every day. You reroute the tracks — carefully, one section at a time, knowing exactly which ruts are load-bearing and which ones can finally be abandoned. It takes longer than anyone wants and costs less than every alternative, because the alternative is building a brand-new road while traffic keeps moving, and discovering halfway through that you needed the old ruts after all.

Start with the archaeology. Map the ruts. Learn which ones carry weight. Then decide what gets rerouted.

That's the work. It's slower than a rewrite, and faster than another seventeen years.

---

*Field Notes is a running series on the systems businesses actually run on. If you're living with one nobody fully understands anymore, my [Legacy Application Assessment](/#engagements) maps the ruts before anyone starts digging.*
