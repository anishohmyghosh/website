---
title: "Geoizer: Every Place on Earth Is an Instrument"
date: 2026-12-01
description: "Drop a pin anywhere and Geoizer builds a synthesizer from what's really there: satellite imagery, the shape of the land, the air, water, wildlife and city. Every data type drives exactly one synth parameter."
tags: [Research, Music, Design]
cover: ./cover.jpg
---

Geoizer is a synthesizer that you play by choosing a place. Click anywhere on the globe and it reads that spot. It looks at eight years of satellite imagery, the elevation of the land, air quality, ocean waves, rivers, earthquakes, nearby species, roads and railways, and the night lights. Then it turns all of it into sound.

<a class="button" href="https://anishohmyghosh.github.io/geoizer/">Play Geoizer</a>
<a class="button" href="https://anishohmyghosh.github.io/website/papers/geoizer/">Read the illustrated paper</a>
<a class="button" href="https://anishohmyghosh.github.io/website/papers/geoizer/Geoizer_EveryPlaceIsAnInstrument_v0.2.pdf">Download the PDF (9.5 MB)</a>

**The land is the oscillator.** Each west-to-east slice of terrain becomes one cycle of a waveform, and 64 slices from north to south make a wavetable. Mountains give jagged, bright waves, and plains give soft ones. Cliffs are detected the way a producer finds transients in a drum loop, and they move the filter as you play. Rises open it and drops darken it.

**One data type, one synth parameter.** I set myself a rule: every data source maps to exactly one parameter, and the pairing has to make physical sense.
- A wave period from the ocean becomes the swell LFO rate.
- PM2.5 particles become a noise floor.
- Nitrogen dioxide from combustion becomes distortion.
- Dust becomes bit-crush.
- Methane, a heat-trapping gas, detunes the voices into an uneasy chorus.

So a polluted city audibly sounds dirtier than a clean glacier. Rainfall sets the reverb, and temperature sets the key and the tempo. Birds become chirps, insects a trill, and frogs croaks. The colour of a city's rooftops sets the timbre of its pulse: warm terracotta sounds woody, and cool glass and steel sounds like a bell. All 32 links are listed in the app with live values and a depth slider for each.

**Made to be played.** Four macro knobs, Land, Life, Air and Water, shape the whole sound. A Blend knob moves between what the satellite sees and the shape of the land. You can play it from the on-screen keys, your computer keyboard or a MIDI controller. Press Produce and it arranges and records a two-and-a-half-minute piece from the place. The year slider lets you hear a glacier retreat or a city grow from 2016 to 2024.

It runs entirely in the browser on free public data (Copernicus, NASA, USGS, Open-Meteo, iNaturalist and OpenStreetMap), with no accounts or API keys. I built it with Claude Code. Headphones recommended.

<a class="button" href="https://github.com/anishohmyghosh/geoizer">View the Code</a>
