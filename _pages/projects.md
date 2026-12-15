---
layout: page
title: Projects
permalink: /projects/
nav: true
nav_order: 3
---

{% include academic-style.html %}

[Theory](#theory) · [Software](#software) · [Games](#games)

## Theory

### A random walk for *k*-Path

{: #k-path }

Parameterized Algorithms · University of Michigan · Fall 2025
{: .course-meta }

In [Euiwoong Lee](https://web.eecs.umich.edu/~euiwoong/)'s course, I asked whether a random walk that picks a neighbor uniformly at every step could find a path through *k* distinct vertices. I initially hoped for a fixed-parameter algorithm. By analyzing the walk as a Markov chain, I showed that it succeeds with constant probability in polynomial time when the graph's average degree exceeds 6<em>k</em><sup>3</sup>.

### Robust pseudorandom generation

{: #randomness }

Advanced Cryptography · University of Michigan · Fall 2026
{: .course-meta }

If someone learns the internal state of a pseudorandom generator, fresh randomness can help it recover. Does that also protect the privacy of the fresh input? I studied this question for the Barak–Halevi generator in [Chris Peikert](https://web.eecs.umich.edu/~cpeikert/index.html)'s course. I constructed an example in which a generator satisfies the usual definition of pseudorandomness while revealing one bit of its seed.

## Software

### The Ranking Hat

C++ · University of Michigan · Winter 2026
{: .course-meta }

Five classmates and I built a search engine for EECS 498. I wrote the code that compiles a search query into operations on our index, tuned the ranking function, and set up automated checks for the team. Our engine indexed 480 GB of text and answered queries in 0.7 seconds on average, including the time to generate snippets.

### Joint Teapot

Python · Shanghai Jiao Tong University · 2025
{: .course-meta }

I contributed to [Joint Teapot](https://github.com/BoYanZh/Joint-Teapot), an open-source tool for teaching assistants. One of my contributions connected the Canvas roster to Mattermost so that staff could set up [private channels for an entire class](/teaching/#making-it-easier-to-ask-for-help) with a single command.

### Bitcoin transaction verification

ECE 4750J · Shanghai Jiao Tong University · Summer 2024
{: .course-meta }

For my final project, I studied how Bitcoin transactions are represented and verified. I implemented a simplified verification script to work through the cryptographic checks involved.

## Games

### Soul Symphony

Elm · Shanghai Jiao Tong University · Summer 2024 · Final project
{: .course-meta }

In Soul Symphony, you compose the music that moves the platforms. If a jump looks impossible, you can open the music editor and change the rhythm to bring the next platform within reach. I created all the game's audio, from the notes in the editor to the background music and sound effects.

[Play Soul Symphony](https://focs.gc.sjtu.edu.cn/silverfocs/demo/2024/p2team12/) · [Project slides (PDF)](https://focs.gc.sjtu.edu.cn/silverfocs/demo/2024/p2team12/doc/booklet.pdf)

### Mobius

Elm · Shanghai Jiao Tong University · Summer 2024 · Midterm project
{: .course-meta }

Our team built a brick-breaking game in which the ball can only break bricks of its own color. To change its color, you have to bounce it through a portal. The portals move more frequently as the levels get harder. I composed the music and designed all the sound effects for Mobius.

[Play Mobius](https://focs.gc.sjtu.edu.cn/silverfocs/demo/2024/p1team12/) · [Project slides (PDF)](https://focs.gc.sjtu.edu.cn/silverfocs/demo/2024/p1team12/doc/booklet.pdf)

### OneCard

C++ · Shanghai Jiao Tong University · Fall 2023
{: .course-meta }

I wrote a terminal card game for two to four players and used sockets so that players could join the same game from different computers on a local network.
