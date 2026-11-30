---
title: Three ways of thinking about AI
date: 2026-11-30
tags:
  - AI
  - LLM
  - strategy
  - security
  - environment
---
# Three ways of thinking about AI

I recently spent an enjoyable evening watching a film about AI value with colleagues from Softcat and Harvey Nash, and had the opportunity to talk to other AI leaders about the challenges and potential value of AI.

The pace of change is so fast that it got me thinking: what we really need is a framework for how to think about AI. So I thought I'd take some time to put my thoughts together. I've got three different angles:

1. **AI isn't a new technology.** It's a refinement of things we've had for a long time.
2. **AI acts as an amplifier.** The speed and power of AI magnifies whatever was already there, whether that's good or bad.
3. **AI, like any technology, can be used for good or for harm.**

These might seem obvious, but if you think about them, they're actually quite powerful. In this article, we'll explore each of those three angles.

## Angle 1: AI is a refinement, not a new invention

Remember that artificial intelligence is a very broad term. We often think it just covers the large language models we're seeing so much of at the moment, but it actually covers anything that tries to mimic human-like performance, which includes robotics, deep learning, machine learning and so on.

You'll see a quick timeline of some of the progress in AI below.

![[ai-timeline.png]]

### ELIZA: the chatbot people confided in

Maybe a nice way to start is with a story: the story of ELIZA, the chatbot people confided in. That takes us all the way back to 1966, when Joseph Weizenbaum, an MIT professor, described his creation, the ELIZA chatbot. It mimicked a psychotherapist, mostly by turning what you typed back into questions.

As the famous story goes, when his secretary first tried it, she asked him to leave the room so she could be alone with it.

That alarmed Weizenbaum quite a bit. In fact, in 1976, ten years later, he wrote that "extremely short exposures to a relatively simple computer program could induce powerful delusional thinking in quite normal people."[^1] He spent much of the rest of his life warning about the potential dangers of AI.

So you can see that the debate about people trusting chatbots, and getting attached to them, is actually 60 years old.

If you look at the timeline, you can see many other AI-related inventions. The term "artificial intelligence" goes all the way back to 1956, and we had the first computer-composed music in 1957. As we go through, you can see that AI technologies aren't actually new.

### The perceptron: an idea 60 years too soon?

Here's a second story, from 1958: the perceptron, perhaps an idea that was 60 years too soon for its time.

The US Office of Naval Research unveiled the perceptron. It ran on a computer the size of a room, an IBM 704, and after 50 trials it learned to tell punch cards marked on the left from those marked on the right.

This made the New York Times, with the headline: **"New Navy Device Learns by Doing: Psychologist Shows Embryo of Computer Designed to Read and Grow Wiser."** Its creator, Frank Rosenblatt, called it "the first machine which is capable of having an original idea."

This may seem very simple by today's standards, but it's now seen as the foundation of deep learning. As one professor put it, he was heading on the right track; "he just needed to do it a million times over."[^2]

Why is that useful? It's a story about refinement. The idea was right; it waited half a century for the data and the computing power to catch up. And I think that's true of a lot of AI ideas. We've always had them. We've just been waiting for the technology and computing power to catch up.

### Computer-composed music

Computer-composed music is another area where AI is currently making waves. We have Suno, a modern AI platform that can take just lyrics and ideas and turn them into fully formed songs of a very high quality.

But if we rewind to 1957, two professors at the University of Illinois used a computer to generate the *Illiac Suite*, which is generally regarded as the first score composed by a computer.[^3] One movement used Markov chains, choosing the next note based on probabilities from the previous ones. If you think about it, that's a distant cousin of how an LLM picks its next word.

### AI art and image tools

There are also examples of AI art programs from the 1970s. In 2024, the Whitney Museum in New York held an exhibition of the work of a system called AARON. Harold Cohen, an established abstract painter, built AARON in the late 1960s and debuted it in 1974. It was AI software used in fine art, and it kept producing drawings and paintings for around 40 years.[^4]

And even before today's generative AI images, we saw many refinements of image software, such as Content-Aware Fill, which Photoshop first shipped in 2010. That was built on an algorithm called PatchMatch, which fills a hole by borrowing pixels from elsewhere in the image. Other tools, such as selection tools, moved on to deep learning models from around 2014, long before the more modern Generative Fill.[^5] So that's not a new idea either; it's been around for a while.

### So what is new?

On the other side of the argument, there have been some things you could describe as step changes. For example, ChatGPT, launched at the end of 2022, reached an estimated 100 million users in about two months, and was called the fastest-growing consumer app in history.[^6]

So the ideas are old, but it's the speed, scale and accessibility of the tools that are new.

## Angle 2: AI is an amplifier

That leads us into our second angle: AI is an amplifier. If you've got something that's working really well, AI can amplify it. If you've got something that's misunderstood, poorly understood or working badly, AI can amplify that too.

Take a look at Google's 2025 DORA report, on the way AI is used in software development. It opens with this exact line: **"AI's primary role in software development is that of an amplifier,"** magnifying the strengths of high-performing organisations and the dysfunctions of struggling ones.[^7] Nearly 90% of technology professionals now use AI in their work, and it's clearly linked to higher delivery. But we can also see delivery instability rising: teams speed up, but their systems can't always absorb that extra change.

![[ai-amplifier.png]]

I really like this 30-year-old quote, often attributed to Bill Gates:

> "The first rule of any technology used in a business is that automation applied to an efficient operation will magnify the efficiency. The second is that automation applied to an inefficient operation will magnify the inefficiency."

It's sometimes called Gates' rule of automation,[^8] and it links straight back to the discussion we've been having on [[The Decomplexifier - Week 1 - Complexification, my nemesis|complexification]], and to [[The Decomplexifier - Week 1 - Complexification, my nemesis|Elon Musk's five-step "algorithm"]]: don't automate a process that shouldn't exist.

### Example 1: Poor budget control leads to high token spend

Flexera's 2026 *State of the Cloud* report found that 85% of organisations say managing cloud spend is one of their top challenges. Wasted cloud spend rose to 29%, the first increase in about five years, and cloud budgets were already overrunning by somewhere in the region of 17%.[^9]

So what happens when you've got that poor baseline? AI makes it bigger, because cheaper tokens mean more usage. The cost of GPT-4-level performance has fallen by about 98% since 2022, yet enterprise AI bills have risen by an estimated 300% or more. Stories reported in the tech press include Uber using up its entire 2026 AI coding budget in four months, and Microsoft reportedly withdrawing developers' Claude Code licences after spending of up to $2,000 per engineer per month.[^10]

### Example 2: Dormant processes get woken up

The second example is dormant or messy processes, which can be woken up by deploying AI.

An example here is Air Canada's chatbot, in 2024. A customer, Jake Moffatt, asked Air Canada's chatbot about bereavement fares. It told him he could claim a discount within 90 days of buying his ticket. But the airline's own bereavement policy page, which the chatbot linked to, said refunds couldn't be claimed after travel. Air Canada argued that the chatbot was "a separate legal entity" responsible for its own actions, but a tribunal rejected that and ordered the airline to pay about CA$650, plus interest and fees.[^11]

How does that relate to us? It shows that the inconsistent policy information existed before the chatbot; the chatbot just served it to the customer at a bigger scale.

Another example comes from Samsung in 2023, where engineers reportedly pasted confidential source code and internal data into ChatGPT while fixing bugs and writing meeting notes. Samsung then temporarily banned generative AI tools across a major division.[^12] The weakness here wasn't in the AI itself; it was in data-handling habits and policy. AI just made it quicker and easier to leak.

### Example 3: The bugs were always there

Or we could look at Google's AI finding a 20-year-old bug in OpenSSL, in 2024. Google's OSS-Fuzz project used AI to write new tests, and found 26 new vulnerabilities in open-source projects. One of those was a pretty big one, in OpenSSL, which Google said had "likely been present for two decades" and wouldn't have been discoverable with the existing tests written by humans.[^13]

That supports my point: the bug already existed for 20 years, but the scale and speed of AI was able to find it.

## Angle 3: AI can be used for good or for harm

That leads us on to our third angle: like any technology, AI can be used for good or for harm.

![[ai-good-or-harm.png]]

### Security

Take security. In 2025, we had the first reported AI-orchestrated cyber-espionage campaign. Anthropic detected a group, assessed with high confidence to be Chinese state-sponsored, using Claude Code to attack about 30 organisations: a mix of tech companies, financial institutions, chemical manufacturers and government agencies. A small number of those attacks actually succeeded. The AI did an estimated 80–90% of the work, with humans making only about 4–6 key decisions per campaign.[^14]

So that's the bad. But then again, for good, the same capability can be used to defend against cyber attacks. As Anthropic said themselves: "the very abilities that allow Claude to be used in these attacks also make it crucial for cyber defense." And the example we've already discussed, of Google finding the OpenSSL bug, is another great defensive example.

### Science and health

Let's take another great example of good, in science and health: AlphaFold and the 2024 Nobel Prize in Chemistry. Demis Hassabis and John Jumper of Google DeepMind shared half of the 2024 Nobel Prize in Chemistry for AlphaFold, which predicts the 3D structure of proteins. The AlphaFold database now holds about 200 million protein structures, and it's been used by over a million people in nearly every country.[^15]

Why is that useful? It links back to our first angle. Predicting protein structures was a decades-old scientific problem, but AI refined the approach, and had the scale to finally crack it.

### The environment

One of the key things to think about at the moment is AI's cost to the environment. In April 2025, the International Energy Agency estimated that data centres used about 415 terawatt hours of electricity in 2024, about 1.5% of the world's total, and it expects that to more than double by 2030, driven mainly by AI. That's roughly the same as Japan uses today.[^16]

That might seem surprising, given that a single prompt is quite small. In August 2025, Google said that a median Gemini text prompt uses about 0.24 watt hours of energy, about the same as watching TV for under nine seconds, plus about 0.26 millilitres of water. That's about five drops.[^17] But it shows that the issue is scale. One prompt is tiny, but billions of prompts add up to a significant environmental impact.

However, AI can also be used to create environmental benefits. One example is Project Green Light, which uses Google's AI to suggest better traffic-light timings to cities. In 2023, it was live at 70 junctions in 12 cities, and early estimates showed up to 30% fewer stops, with modelled estimates of up to 10% lower emissions at those junctions.[^18] And there are many other examples where AI has been used for environmental benefit.

## Summing up

So let's sum up. In a world of rapid change, you need a way of thinking about and understanding that change. I offer you three key ideas:

1. **AI is a refinement, not a revolution.**
2. **AI is an amplifier,** amplifying both the good things and the bad things.
3. **AI, like any technology, can be used for both good and harm.**

### So what's the call to action?

Well, first of all, **fix the foundations.** Make sure your processes, your budgets, your permissions and your tests are all in order.

Then **check that you're using AI well, and for good.** There are some really good resources here, and I'll point you to a ready-made framework: the [UK Government's AI Playbook](https://www.gov.uk/government/publications/ai-playbook-for-the-uk-government/artificial-intelligence-playbook-for-the-uk-government-html). Its 10 principles are written for civil servants, but they work for everybody.

Use AI to deliver good things, rather than complexifying what you already have.

---

## References

[^1]: Smithsonian Magazine, "Why the computer scientist behind the world's first chatbot dedicated his life to publicizing the threat of AI". <https://www.smithsonianmag.com/history/why-the-computer-scientist-behind-the-worlds-first-chatbot-dedicated-his-life-to-publicizing-the-threat-of-ai-180987971/>

[^2]: Cornell University, "Professor's perceptron paved the way for AI – 60 years too soon". <https://psychology.cornell.edu/news/professors-perceptron-paved-way-ai-60-years-too-soon>

[^3]: "Illiac Suite", Wikipedia. <https://en.wikipedia.org/wiki/Illiac_Suite>

[^4]: Smithsonian Magazine, "The first AI-generated art dates back to the 1970s". <https://www.smithsonianmag.com/innovation/first-ai-generated-art-dates-back-to-1970s-180983700/>

[^5]: Adobe Research, "Photoshop turns 35". <https://research.adobe.com/news/photoshop-turns-35>

[^6]: Reuters (via Inquirer), "ChatGPT sets record for fastest-growing user base – analyst note", February 2023. <https://business.inquirer.net/384799/chatgpt-sets-record-for-fastest-growing-user-base-analyst-note>

[^7]: DORA, *State of AI-assisted Software Development 2025*. <https://dora.dev/dora-report-2025/>; summary from InfoQ: <https://www.infoq.com/news/2025/09/dora-state-of-ai-in-dev-2025>

[^8]: "Gates' Rule of Automation", *Universal Principles of Design* (O'Reilly). <https://oreilly.com/library/view/universal-principles-of/9780760375174/xhtml/88_Chapter081.xhtml>

[^9]: Flexera, *2026 State of the Cloud* report: <https://www.flexera.com/about-us/press-center/flexera-finds-cloud-value-is-rising-while-ai-waste-grows>; *2025* report: <https://www.flexera.com/about-us/press-center/new-flexera-report-finds-84-percent-of-organizations-struggle-to-manage-cloud-spend>

[^10]: The Next Web, "Token prices fell 98%. Enterprise AI bills tripled.", June 2026. <https://thenextweb.com/news/token-prices-fell-98-enterprise-ai-bills-tripled-now-the-industry-wants-a-standards-body-to-explain-why>

[^11]: American Bar Association, "BC Tribunal Confirms Companies Remain Liable for Information Provided by AI Chatbot". <https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/>

[^12]: The Register, "Samsung bans staff use of generative AI", May 2023. <https://www.theregister.com/2023/05/02/samsung_generative_ai_ban/>

[^13]: Google Security Blog, "Leveling Up Fuzzing: Finding more vulnerabilities with AI", November 2024. <https://security.googleblog.com/2024/11/leveling-up-fuzzing-finding-more.html>

[^14]: Anthropic, "Disrupting the first reported AI-orchestrated cyber espionage campaign", November 2025. <https://www.anthropic.com/news/disrupting-AI-espionage>

[^15]: EMBL, "AlphaFold wins Nobel Prize in Chemistry 2024". <https://www.embl.org/news/science-technology/alphafold-wins-nobel-prize-chemistry-2024/>

[^16]: International Energy Agency, *Energy and AI*, April 2025: <https://www.iea.org/reports/energy-and-ai>; summary in Scientific American: <https://www.scientificamerican.com/article/ai-will-drive-doubling-of-data-center-energy-demand-by-2030>

[^17]: Google Cloud, "Measuring the environmental impact of AI inference", August 2025. <https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference>

[^18]: Google, "Project Green Light's work to reduce urban emissions using AI", October 2023. <https://blog.google/outreach-initiatives/sustainability/google-ai-reduce-greenhouse-emissions-project-greenlight/>
