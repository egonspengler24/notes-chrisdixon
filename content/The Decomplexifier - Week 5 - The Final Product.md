---
title: "The Decomplexifier, Part 5: The Final Product and Some Reflections"
date: 2026-12-30
tags:
  - ai
  - claude-code
  - decomplexifier
  - complexification
  - reflections
series: The Decomplexifier
---

# The Decomplexifier, Part 5: The Final Product and Some Reflections
![[decomplexifier-journey-step-5.png]]

> *In the final part of the Decomplexifier, I look back at the journey from idea to live tool, and share some reflections.*

Well, it's been several weeks since we completed step 4 of the Decomplexifier. In the spirit of being a completer-finisher, I thought I'd write the final post and give you some reflections. It's quite a short one: just a recap of how we got here, and a few reflections of my own.

![[decomplexifier-final.png]]

**[Try the Decomplexifier →](https://egonspengler24.github.io/decomplexifier-web/)**

## How we got here

### [[The Decomplexifier - Week 1 - Complexification, my nemesis|Part 1: Complexification and Ideas]]

I've always been a firm believer that in most businesses, things trend towards complexification. That can be a problem, especially as we allow AI to automate and augment our processes.

That word, complexification ("the act or process of making something more complex"), is something that really gets me going. I borrowed Elon Musk's five-step algorithm: question the requirement, delete, then simplify, and only automate last. And I made the case that if we use AI to automate processes that are already complex, we just make bad processes worse. That led to the initial idea: building a tool that decomplexifies them.

### [[The Decomplexifier - Week 2 - The Specification|Part 2: The Specification]]

Whilst I'm not a developer, I used my software background and avoided jumping straight into writing code. Instead, I worked with Claude to write a specification, answering its questions over a number of rounds. That led to the idea of four different harshness modes, some real cost estimates that turned "free" into a capped budget, and a plan for testing.

### [[The Decomplexifier - Week 3 - The Initial Build|Part 3: The Initial Build]]

We built the engine and a test bench, and ran several rounds of testing against my own gold-standard answers. An important lesson here was that **you still need a human to verify what good looks like**.

Another key lesson was that the testing led to important refinements in the final product. For example, my own low scores led to one of the tool's best features: being able to **challenge policy**, not just the process. And the **de-faff meter** came from asking what the user really needs to see.

### [[The Decomplexifier - Week 4 - Final Design & Testing|Part 4: Final Design and Testing]]

Finally, we ran a small beta, with a small number of people testing it. I don't have a big social media reach, or the ability to get hundreds of people to test things. But it still led to some important updates: the ability to upload diagrams and photos, and some interface changes that made the tool better and more usable.

## My reflections

### You don't need to be a pro coder

Whilst I started my career as a developer, I'm not a professional developer, and I don't have a huge social media following. But with the help of AI, I was able to build something that's genuinely useful. More importantly, it's given me insights along the way into how to use AI to build solutions that are more than just a prompt in the model's own interface.

### I learned how to build on top of an AI model

It showed me the process of building something that uses an AI model under the hood, with a web interface (or another interface) on top. That means:

- writing and agreeing specifications;
- testing the AI's answers;
- moving work out of the AI and into ordinary code where possible, to make it cheaper, faster and more predictable;
- keeping the API key secret and the costs under control;
- and putting it in front of real people, so they find the bugs and you can make meaningful refinements.

That pattern is something I can reuse for my next idea.

### Decomplexification matters

I still believe that decomplexifying processes is important. Without it, we trend towards complexification, and that can be a problem. Complexity often builds up quietly, one extra form or one additional approval at a time. Then AI comes along on top and makes things worse by automating the mess.

So using AI to *simplify* processes feels like a very good use of AI.

## What's next for the Decomplexifier?

I'm going to keep it running and see how it goes. If it ends up getting some use, I might add some more features and improvements. If it doesn't, I might just leave it ticking along for a while, and eventually shut it down.

But none of that really matters, because the most important thing has been the learning.

Thanks for following along with this series. If you've got a process that's driving you mad, why not give the Decomplexifier a try at the link below, and let me know how you get on?

**[Try the Decomplexifier →](https://egonspengler24.github.io/decomplexifier-web/)**
