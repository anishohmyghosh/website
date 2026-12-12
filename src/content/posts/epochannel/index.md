---
title: "Epochannel: A Station That Composes Itself"
date: 2026-12-03
description: "A daily long-form ambient and house transmission composed by rules in a browser engine, with code-drawn visuals and the day's headlines as text. No audio-generation model."
tags: [Music, Design]
cover: ./cover.jpg
---

Epochannel is a small station that makes one new transmission a day. The music is composed by code I wrote, in real time, inside a browser engine: chords, grooves, textures and mixing are all rules and random choices within limits, not a generative audio model. Each day's set is different, and each one is rendered to a long video you can leave on while you work.

<a class="button" href="https://anishohmyghosh.github.io/epochannel/">Visit the station site</a>
<a class="button" href="https://www.youtube.com/channel/UCc2ynWkCR-zia3DnnPiPRpw">Watch on YouTube</a>
<a class="button" href="https://anishohmyghosh.github.io/website/papers/epo/">Read the illustrated paper</a>
<a class="button" href="https://anishohmyghosh.github.io/website/papers/epo/Epo_AStationThatComposesItself_v0.1.pdf">Download the PDF (1.6 MB)</a>

**The engine.** It grew out of a personal focus app I use called Flowgeist, which builds sessions of procedural house and ambient music. For the station I added a way to render a set faster than real time, split into chunks that start on bar lines so the joins are inaudible.

**The picture.** Visuals are drawn by code from the audio itself, using a fixed palette, so the video moves with what you hear. The day's news headlines appear as text. Photographs, when used, are from Wikimedia Commons under open licences, and the music is my own.

**The routine.** A scheduled job composes, renders, checks and uploads the day's transmission overnight, and a dashboard shows me whether it worked. There is a small merch shop in the works too, with a new design each month.

I started building it on 3 December 2026 and I am still tuning the sound and the visuals, so early episodes will sound rougher than later ones. It was built with help from Claude Code.
