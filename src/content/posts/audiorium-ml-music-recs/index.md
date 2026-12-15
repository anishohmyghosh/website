---
title: "Audiorium: ML Music Recs"
date: 2025-12-10
description: "Audiorium is a music recommendation concept built on contrastive language-audio pretraining (CLAP). It takes plain text or an image and finds the music that best matches your exact search, rather than the most popular songs."
tags: [Research]
cover: ./cover.jpg
---

Audiorium is a product concept built on a music recommendation algorithm that I created using contrastive language-audio pretraining, or CLAP. The algorithm takes plain text and images as input and finds the music most similar to your exact search, rather than the most popular songs. The project was inspired by CLAPSearch by Dr. Haohe Liu and MusicMakerHub by Dr. Tom Collins.

**[Try the demo](https://anishohmyghosh.github.io/audiorium/)** · [Code on GitHub](https://github.com/anishohmyghosh/audiorium)

## How it works

- **Search by text:** your words go through CLAP's text encoder and are compared with every song's CLAP audio embedding.
- **Search by photo:** CLIP reads the image as a mix of moods, and that mix is carried into CLAP's audio space.
- **Queue by sound:** pick a song, and the next one is its nearest neighbour in sound, then that song's neighbour, and so on.
- **Rule-based ordering:** results are drawn from a wider pool of top matches with slight randomization, so near-ties trade places instead of the same few songs always winning.

The demo runs entirely in the browser on 1,000 Creative Commons clips from the Free Music Archive, 125 from each of its eight genres.

## Results

Of 1,000 recommended songs per algorithm, the share from major-label artists (the homogeneity score, where about 0.3 matches the real-world mix) was 0.28 for Audiorium, 0.61 for Spotify and 0.83 for Apple Music. In a listening study, people rated Audiorium's picks the most diverse (3.62 out of 5, against 2.21 and 1.35) but the least likable (1.49, against 3.25 and 2.51). That likability gap is partly the catalog: open-source tracks against professionally produced, familiar music.

https://www.youtube.com/watch?v=gNmN87yJhks
