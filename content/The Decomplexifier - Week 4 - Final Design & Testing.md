---
title: "The Decomplexifier, Part 4: Final Design and Testing"
date: 2026-11-22
tags:
  - ai
  - claude-code
  - decomplexifier
  - product-design
  - coding
  - architecture
  - cloudflare
series: The Decomplexifier
---

# The Decomplexifier, Part 4: Final Design & Testing (Making it work properly)
![[decomplexifier-journey-step-4.png]]


> *In part 4 of the Decomplexifier, we're going to get some people to have a play with what we have built, get some feedback and then refine it*

Well, welcome aboard to week 4 of the Decomplexifier. You might remember that [[The Decomplexifier - Week 3 - The Initial Build|last time]] we spent a lot of time testing the Decomplexifier's outputs, working out whether it actually did any meaningful decomplexification. We'd also built a very basic interface, and as a final step, we'd let people enter an invite code and try it out.

Both the process of getting that test version ready, and having people test it, taught us a number of things, and they're the subject of this week's blog.

## "What are the next steps?"

With the site live, I asked Claude what came next. Its answer, in order, was:

1. Close the two safety gaps that only I could close: Cloudflare's paid plan and the Anthropic spend limit.
2. Run a small private beta with trusted people.
3. Fix whatever the beta turns up.
4. Then build the next set of features: share links, un-bin, real tips, email sign-in and the animated machine.

Its advice was to run the beta **before** building anything new, and let the feedback decide what came next.

## First, it isn't free

It's worth saying again that none of this is free, because it uses Anthropic's API and actually burns through tokens. One of the first things we learned was that to do a meaningful job of decomplexifying long processes, we needed more than Cloudflare's free plan allows.

So I temporarily subscribed to the **Workers Paid plan** on Cloudflare ($5 a month). That means long documents can't be cut off by the free plan's limit on processing time.

The second thing was to set a **spend limit on the Anthropic API** itself. It sits above the machine's own $5 monthly budget, which we'd already introduced, as a safety net.

## Running a small beta

Next, I gave invite codes to people who asked me for them. Each tester got their own code, with 10 runs a day each, all sharing the monthly budget. Setting that up turned out to be one command, and Claude added two useful tips:

- give each tester their own code, so you can see who's using it;
- make codes hard to guess, because a code is all anyone needs to use the machine.

The plan was to keep the beta codes until launch, and then remove them all at once, and they've now gone.

## What the testers said

I got less testing than I'd hoped, but three people gave clear feedback:

- **One tester liked the answer**, but wanted to feed it a **diagram or PDF**. Their process was a flowchart, so they'd had to get another AI to turn it into text first.
- **Another found the output confusing**, and wanted the different parts more clearly separated.
- **A third couldn't tell which step the machine was on** while it worked.

Most of the feedback was about the design of the machine, and whether people could easily understand its useful outputs, not about the quality of the AI's answers.

## Diagrams: a feature the AI could already do

The diagram problem had a neat answer. The Claude models the machine already uses can read images directly, so the conversion step my tester did by hand can happen inside the machine.

So we built a new **diagram and photo upload**. The machine can now read a flowchart, a swimlane, a whiteboard photo or a scanned PDF into numbered steps. There are two safeguards:

- **You see what it read, and can correct it, before the normal run starts.** A misread arrow should never get "simplified".
- **Scanned PDFs work the same way.** They used to be refused, so the same change fixed a second gap.

## Back to the original vision

Before designing anything, we compared the specification's original vision with what was live. The spec imagined:

- a Heath Robinson-style machine with moods;
- ticker-tape messages;
- a "reveal", where the process card drops out;
- a bin you rummage through.

The live page was one long, dense scrolling page with a simple robot. The content was right, but the presentation wasn't, and that explained most of the feedback.

## Three mockups, one choice

So we went through a design process. Claude built three clickable mockups of the four key moments (feeding the machine, watching it work, the result, and rummaging around in the bin), all using a real result from the live site: an annual leave procedure. Each one used a different style:

- **A · The workshop:** warm and playful, with the machine as the hero.
- **B · The control panel:** sober and businesslike.
- **C · Before and after:** the original steps and the new stages side by side.

![[decomplexifier-three-mockups.png]]

My verdict:

- **C was too complicated.** The side-by-side view was hard to understand.
- **B was better**, but businesslike.
- **A was the strongest.** It's the only design that keeps the machine animated, the de-faff meter works as a dial you can read at a glance, and the result is split into tabs, so each part stays separate. I just liked it more.

I also asked whether we'd abandoned the idea of paying an animator for a proper animation of the machine. We haven't: it's on hold until we see how close our own design gets.

### Renaming the gadget shelf

The other feedback was about something we called the **gadget shelf**. The idea was that it held tools that weren't in the original process but could potentially help. Nobody really knew what a gadget shelf was, so we renamed it **"Tools that could help"**. (In Serious mode, it stays "Automation opportunities".)

## Rebuilt and live

So we added all of those changes, fixed a few typos and errors, and rebuilt the page in design A. It's now live, and you no longer need an invite code, so you can [play with it and try it out](https://egonspengler24.github.io/decomplexifier-web/).

![[decomplexifier_week4design.png]]

## What's next?

The next thing is really to decide whether we're going to keep it at all. If we do, it could mean adding the ability to top up the money (the tip jar), to see if that helps, and potentially a really improved design, so the machine truly becomes the centre of attention.

Next week, I'll sum up with my final thoughts on the overall process.

## What did we learn this week?

1. **A small beta still pays off.** Only three people tested it, but they found real problems, and all of them were about the user interface rather than the quality of the AI's answers, which the earlier testing had already settled.
2. **Users' workarounds point at missing features.** A tester using a second AI to turn a flowchart into text was a clear sign the machine should do that itself.
3. **Revisit the original vision before redesigning.** A lot of the fixes were already in the spec; the first version just hadn't built them yet.
4. **Mock up before you build.** Three clickable mockups took far less time than rebuilding the app, and made it much easier to refine the design.
5. **Spend on design last.** The paid animation is still an option, but only if our own design doesn't do the job.
