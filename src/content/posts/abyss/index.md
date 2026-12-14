---
title: "Abyss: A Bass Synth Played From the Sea Floor"
date: 2026-12-14
description: "Spin the globe, dive anywhere in the ocean, and the real seabed becomes the sound: a slice of it is the waveform and a route across it writes the bass line."
tags: [Research, Music, Design]
cover: ./cover.jpg
---

Abyss is a bass synthesizer whose interface is the ocean floor. Spin the globe, pick a place in the sea, and a slice of the measured seabed becomes the waveform. Draw a route across it and the ground writes the bass line: steep ground plays, flat ground rests, and deeper notes sit lower, snapped to the scale you choose.

<a class="button" href="https://anishohmyghosh.github.io/abyss/">Play Abyss</a>
<a class="button" href="https://anishohmyghosh.github.io/website/papers/abyss/">Read the illustrated paper</a>
<a class="button" href="https://anishohmyghosh.github.io/website/papers/abyss/Abyss_BassSynthFromTheOceanFloor_v0.1.pdf">Download the PDF (2.3 MB)</a>

**Sound, Place and Motion** are three separate choices. Lock any of them and press Explore to change the rest. Ten factory presets pair a bass sound with a place, such as Hadal 808 at the Mariana Trench, Rift Reese on the Mid-Atlantic Ridge, and Blue Hole Sub in the Bahamas.

**Data to sound.** Each reading drives exactly one thing. You can switch any of them off, drag how much it counts, or click it to see its source, the raw value and what it does. Turn Terrain to 0 and Abyss is an ordinary synthesizer.

**What is real and what is a choice.** The seafloor is measured data from the GEBCO 2020 grid and NOAA's global elevation model. Water temperature, salinity and oxygen are long-term averages from NOAA's World Ocean Atlas 2023, not live readings. Nothing is invented to make a place sound more interesting. Flat ground stays quiet, and a missing reading says "no data". Which reading drives which sound, and how strongly, are musical design choices, not physics, and the relief on the map is drawn taller than life.

I built it as a sibling of [Geoizer](https://anishohmyghosh.github.io/geoizer/) and [Biophony](https://anishohmyghosh.github.io/biophony/), the other two Earth instruments. It runs in the browser with no login and no keys. Headphones or decent speakers help, since it is a bass instrument. I built it with Claude Code, and it is in beta.

<a class="button" href="https://github.com/anishohmyghosh/abyss">View the Code</a>
