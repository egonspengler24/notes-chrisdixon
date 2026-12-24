---
title: "Same map, different minds: is AI really converging?"
date: 2026-12-24
draft: false
tags:
  - ai
  - llm
  - models
  - philosophy
---
# Same map, different minds: is AI really converging?

I recently came across an interesting YouTube video, which you can watch below, called *This Pile of Sticks Reveals a Strange Truth About AI*. Whilst it was interesting, I wasn't so sure that it did reveal a strange truth about AI, but I thought it was worthy of discussion. It was also discussed on a podcast I listen to, [ATP](https://atp.fm/722).

![](https://www.youtube.com/watch?v=1bzWdlIgvh8)

If you had to sum up the video in one line, it's this: **AI models are converging on the same picture of the world, effectively duplicating each other.** And therefore, that's both wasteful, and a sign that AI will reach some kind of plateau, when all of the models are the same and can't progress any further.

I'm not sure I agree with this, and I'll tell you why. But first, let's look at the claim.

## The claim

The claim is that as AI models get bigger, they seem to be arriving at the same internal picture of the world.

Digging into this a bit more deeply, the research behind it is called the **Platonic Representation Hypothesis**.[^1] It's named after Plato's allegory of the cave, Plato being the ancient Greek philosopher. You can see a picture of his cave below.

![[platos-cave-saenredam-1604.jpg]]
*Jan Saenredam, Plato's Cave, 1604. National Gallery of Art, Washington. Public domain.*

The allegory comes from Plato's *Republic*, written around 375 BC. Plato imagined a group of prisoners, chained up in a cave for all of their lives, facing a wall. Behind them was a fire, and people would carry things past it. So all the prisoners would ever see were the shadows on the wall, and to them, the shadows actually *were* reality. Then one prisoner is freed. He turns around, sees the fire and the objects, and finally climbs out into the sunlight, where he sees the real world for the first time.

AI research has borrowed this because a model is a bit like a prisoner in the cave. It never sees the world directly; it only sees shadows of it. In the case of a large language model, those shadows are the text used to train it.

The hypothesis is that, however different the shadows each model sees, a good enough model will work backwards to the same real world. So different models will eventually end up with the same picture.

The tempting conclusion is that if all the models converge, AI will eventually plateau, every AI will end up with the same representation, and so they'll all be much the same.

My view is that the first part isn't very surprising, but the second part doesn't naturally follow.

## Why convergence isn't surprising

These models are trying to capture relationships in whatever their input is. That could be images or, in the case of large language models, language. And that input describes the real world, and they're all looking at the *same* real world.

So if the word "grass" describes what all humans understand grass to be, it's likely that all of the models will map the word "grass" in a similar way. And so the models will look alike.

But the convergence itself is contested. Research this year from EPFL found that some of the apparent convergence comes down to how you measure similarity in very high-dimensional mathematical spaces.[^2] I'm not a mathematician, but there's certainly some debate about whether the convergence is overstated.

I'd say the takeaway is that the convergence is partly real and partly overstated. But the most important thing, which leads me on to my next point, is that it describes **the map, not how that map is actually used**.

## The model is not the AI

What you actually use is made up of several layers, as you can see in the diagram below.

![[same-map-different-minds-stack.png]]

**Layer 1 is the pre-trained model.** It stores the relationships learned from the data the model was trained on. But that's not all; there are several other layers on top.

**Layer 2 is post-training and character.** For example, Anthropic has a deliberate step that trains Claude's character.[^3] The human equivalent would be upbringing, character and values: the things you've learned.

**Layer 3 is reasoning and thinking time:** how much the model thinks and reasons before it comes up with an answer, and how that thinking takes place. The human equivalent would be taking the time and space to think something through: maybe looking back, doing some further research, consulting a piece of literature or asking an expert. There's a lot of evidence that performance improves with more time spent thinking.[^4]

**Layer 4 is the harness, tools and context:** the software that sits around the model. Again, there's evidence that the same model scores very differently depending on what's in this layer. On one coding benchmark, for example, the same Claude model scored 45.9% in a standard setup and 55.4% in Claude Code.[^5] In fact, you can give the same prompt to several different AI tools and get very different results, because each has access to different tools and software on top of the model. All of these layers together produce the eventual output.

There's research that backs this up. A paper called *Convergence Without Understanding*, from May 2026, tested 16 different language models.[^6] Yes, their internal representations were highly similar *before* a decision, but they diverged very sharply after it, and the shared representations didn't have much effect on the answers at all. The paper's conclusion was that convergence reflects shared ways of processing the inputs, not shared strategies for reasoning.

And that's what I'd expect: **same map, but different reasoning.**

## Will AI plateau?

So, coming back to the conclusion of the original video: will AI plateau?

My thinking is that it might, but not because the models are converging. It's more to do with how far we can push language and transformer models towards human-like intelligence.

Perhaps both can be true. The map might be reaching its limits, but the layers on top of it (the character, the thinking, the tools, and new kinds of data we might add, such as robotics or video data) are where the progress is now happening.

So I'm not convinced that AI will plateau, but I hold out the possibility that it might.

## Is there a human parallel?

Finally, I wondered whether there's a human parallel here, and I think perhaps there is.

People broadly agree on how the world works, especially on solid, agreed facts like the colour of grass or the capital of France. Yet different people still have different creative thoughts. Some are religious, some are more or less thoughtful, they have different views of the world, and they all develop different specialisms on top of that same underlying model.

### Where the parallel holds up well

- **We agree on facts, but diverge on reasoning.** That's exactly what the paper we discussed earlier found in AI models.
- **We develop different specialisms.** A doctor and an engineer might share common sense but have trained differently, just as you might fine-tune an AI tool to do a specific job.
- **Our characters are shaped, not just inherited.** That supports the idea of an AI provider like Anthropic spending time training a specific character: giving it an upbringing, if you like.

### Where the parallel is weaker

- **Models stop learning.** Once a model is created, it largely stops learning, whereas a person keeps learning and updating their internal model of the world throughout life.
- **The base isn't identical.** Claude and Gemini are trained on different sets of data. They're not one shared brain, and even though they might converge as more data is added, they have different starting points.
- **People are physically embodied.** People learn, and change what they've learned, from seeing, touching and doing, not just from language. That's another key difference from an AI model.

## So what do we conclude?

I think it's an interesting idea to think through. Convergence of the underlying models (the map, if you like) is unsurprising, and probably a bit overstated.

It's worth recognising that the capabilities of the tools we use don't just come from the model itself; they come from the whole stack. So when we say the models are converging, I don't think it follows that AI is converging, any more than shared human biology means every person thinks alike.

To sum it up in a sentence: **we may all be reading the same map, but what matters is who's doing the reading, and where they're going.**

---

## References and further reading

[^1]: Huh, Cheung, Wang and Isola, *The Platonic Representation Hypothesis*, ICML 2024. <https://arxiv.org/abs/2405.07987>; see also Quanta Magazine, *Distinct AI Models Seem To Converge On How They Encode Reality* (January 2026): <https://www.quantamagazine.org/distinct-ai-models-seem-to-converge-on-how-they-encode-reality-20260107/>

[^2]: EPFL, *Do AI systems learn the same view of the world?* (2026). <https://ai.epfl.ch/do-ai-systems-learn-the-same-view-of-the-world/>

[^3]: Anthropic, *Claude's Character* (2024): <https://www.anthropic.com/research/claude-character>; and *The persona selection model* (February 2026): <https://www.anthropic.com/research/persona-selection-model>

[^4]: OpenAI, *Learning to reason with LLMs* (September 2024). <https://openai.com/index/learning-to-reason-with-llms/>

[^5]: *Stop Comparing LLM Agents Without Disclosing the Harness* (2026). <https://arxiv.org/abs/2605.23950>

[^6]: *Convergence Without Understanding: When Language Models Agree on Representations but Disagree on Reasoning* (May 2026). <https://arxiv.org/abs/2605.23315>

- The video: *This Pile of Sticks Reveals a Strange Truth About AI*. <https://www.youtube.com/watch?v=1bzWdlIgvh8>
- ATP 722, *Corporate FOMO* (17 December 2026). <https://atp.fm/722>
