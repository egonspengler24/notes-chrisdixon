---
title: "Lowering my P(doom): making a music video with AI"
date: 2026-12-07
draft: false
tags:
  - ai
  - pdoom
  - music
  - suno
  - claude-code
  - animation
---
# Lowering my P(doom): making a music video with AI

![](https://www.youtube.com/watch?v=U01vx5hErWk)

It's always hard to keep up with the current pace of change in AI, and the number of different models and tools you can use. But I think it's important, especially when you work in an AI-related role, to make yourself aware of as many as possible, and to actually use some of them.

I also have a personal interest in music technology. I've played the piano and keyboard for many years, and I've been involved in playing in groups and musical composition. So I wanted to understand how I might go about using AI models to create music.

Separately, and partly as a response to my previous post on [[P(doom) should we be worried?|P(doom)]], I'd become aware of a genre called **"doom pop"**: short, AI-generated music videos, mostly on the subject of depressing pronouncements about AI futures.

So I decided to try making my own music video, assisted by AI. And this week, I did. It's called **[Lowering My P(doom)](https://www.youtube.com/watch?v=U01vx5hErWk)**. The lyrics are all mine, the music was made with Suno v6, an AI song generator, and the animation was written entirely in code using Claude.

I thought it would be good to walk through how it came together, in four stages:

1. **Inspiration:** doom pop, but with a bit more hope.
2. **The lyrics:** writing the words myself.
3. **The song:** using Suno to turn the lyrics into music.
4. **The video:** code-based animation, timed to the music.

![[pdoom-four-stages.png]]

## 1. Inspiration: doom pop, with a bit more hope

As I mentioned, I'd been watching a few doom pop videos. They're catchy, upbeat songs, and one in particular stuck with me: [I'm Upping My P(Doom)](https://www.youtube.com/watch?v=8j-hR4fJywU) by OtherReality. The author of that video also published a GitHub library of animation prompts and drawings for the main character, which I'd use later on.

I'd written before about P(doom), the probability that AI leads to a catastrophic outcome, and how easy it is to get alarmed by it. So rather than *upping* my P(doom), I wanted a song about *lowering* it: about things like love, hope, beauty and wildlife.

## 2. Crafting the lyrics

These tools can do everything, including writing the lyrics, the music and the video. But I decided I was going to write the lyrics myself.

I roughly followed the structure of the songs I'd seen: a couple of verses, choruses, a bridge, and some intro and outro words. With a little help from [RhymeZone](https://www.rhymezone.com/), a site that helps you find rhymes, I completed the lyrics.

I did paste them into Claude, which gave me a couple of ideas to sharpen them up, but about 95% of the lyrics were written by me. Sample of the Lyrics as below... 

`Pre-Chorus`
`It seems like all is doom, but don't surrender all your dreams`
`The publicised apocalypse is not quite what it seems`

`Chorus`
`I'm lowering my P(doom), lowering my P(doom)`
`Took a look outside and the world's still in bloom`
`It's not written yet, the future's still a choice`
`Lowering my P(doom), and I'm finding my voice`

## 3. Making the song with Suno

Next, I used **Suno**, a paid-for AI platform that takes lyrics, instrumental ideas, existing music and other material, and turns them into tracks.

As with most AI, the secret is in the prompting. Below are the prompts I used: the style I asked for, plus the idea of the song, its structure, and instructions for what should happen at specific times.

**Style prompt:**

```
doom pop, British female lead vocal with British male spoken-word, clear English accents, deadpan sarcastic verses, slow heavy detuned synths, glitchy dark electronic verses exploding into euphoric hyperpop choruses, maximalist shiny production, haunted yet hopeful, big chantable hook, half-time heavy bridge, key change final chorus, warm uplifting outro
```

**Excluded Styles:**

```
American accent, country, cheesy, motivational, corporate, generic EDM, acoustic ballad, metalcore screaming, lo-fi
```

One small but useful trick: I spelled "P(doom)" as **"Pea Doom"** in the prompt, so it would be sung correctly.

I made three or four changes to the prompts, and kept regenerating the song until I had something I liked: a 3-minute-8-second track, which I then exported.

It's worth noting that Suno can also generate music videos. But I wanted to try procedural generation, using Claude.

## 4. Making the video

This is where it got interesting. The whole animation was generated in code, working with Claude. Here's how it was made.

### Starting point

I cloned the GitHub repository from the *I'm Upping My P(Doom)* video and gave it to Claude. It contains instructions and prompts for generating the music video, along with the drawings for the main character, Clawd.

[Claude Animation Base - GitHub](https://github.com/JohnHeibel/ClaudeAnimationBase)

I then gave Claude a basic prompt, telling it to use that code library. The brief was that from Verse 2 onwards, the video should be about love, hope, wildlife and the beauty of nature, and that it should end on strong hope.

`In my Github repository, can you follow https://github.com/egonspengler24/ClaudeAnimationBase/ and read the ANNIMATION_GUIDE and make a music video for the attached music track.`

`Lyrics to the track are attached.`  
`Please ask any questions where the requirements are not clear.`  
`The video should end with strong hope and in general from verse 2 use annimations of love and hope.`  
`I suggest other characters of wildlife, beauty of nature etc.`

### Analysing the music

First, the song is analysed:

- **Python measures the tempo** (140.7 BPM) and finds the downbeats, so every scene change lands on a bar line.
- **A speech-to-text model** (Whisper, run locally) works out when each sung word starts, and converts that into timings. Those timings drive both the shot timings and the subtitles.

### The storyboard

Claude then produced a storyboard. It split the song into about 23 short shots, each tied to a lyric line and a time.

Revising the storyboard at this stage is cheap, because nothing has to be animated yet. The biggest change I wanted was the **owl**. It first appeared in some earlier videos I'd been working on with Claude, including *Power Cut*, and here it became a companion character for Clawd. It flies in at the lyric "don't surrender all your dreams", lands on Clawd, and appears in every scene after that.

![[final_tiles.jpg]]
### Animating in code

Once I'd made my changes to the storyboard, everything was drawn with **p5.js**, a JavaScript library for creative coding, and a hand-painted brush library from the kit I'd taken from GitHub. Each frame is worked out from the timeline.

The linework "boils" (wobbles slightly) at 12 frames per second, which gives it a nice hand-drawn feel.

A set of recurring motifs carries the story:

- Clawd's personal doom cloud shrinks to a wisp as the song goes on.
- A storm gives way to a sunrise.
- A flock of starlings forms a heart.
- Foxes, deer, rabbits, hedgehogs, bees and fireflies appear.
- The ending is a rainbow.

### Reviewing with contact sheets

Rather than watching the video over and over, each section is rendered as a **contact sheet**: a grid of still frames. That makes problems much easier to spot, such as Clawd being too small, the owl hidden behind a photo frame, or logs standing upright like fence posts.

A separate sheet showed the cuts between scenes. That caught some jarring jumps, which were fixed by adding glitch, whip-pan and camera-tilt transitions.
### Rendering

The video is about 4,500 frames at 1080p. It renders locally, in a browser running in the background, in about 12 minutes. Then ffmpeg combines the frames with the original audio.

### Subtitles and YouTube

Having done that, I realised I wanted subtitles. So I had Claude write:

- **a subtitle track** that can be uploaded to YouTube and switched on or off;
- **a burned-in karaoke version**, which overlays a bar on the picture, with each word turning from cream to gold as it's sung.

Finally, I asked Claude to make a **thumbnail** for YouTube, in the same style as the video, and a set of **cleaned-up lyrics** for the description box.

![[pea_doom_thumbnail.jpg]]

## What did I learn?

1. **Time everything to the beat.** It makes code-driven animation feel as if it was cut to the music.
2. **Give good instructions at the contact-sheet stage.** A grid of stills is far easier to give feedback on than a video.
3. **Make your changes at the storyboard stage.** It's much cheaper to change a storyboard than to re-render the video.
4. **A recurring character holds the story together.** The owl turns three minutes of scenes into one story.

There were a couple of things I didn't spot, which I'd probably fix if I had my time again. But this was an experiment, not intended as a polished piece, so I let them be.

So have a watch. I hope you like it, and maybe it'll lower your P(doom) a little as well.

**[Watch Lowering My P(doom) on YouTube](https://www.youtube.com/watch?v=U01vx5hErWk)**
