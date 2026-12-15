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

*Parameterized Algorithms* Project · University of Michigan · Fall 2025
{: .course-meta }

In [Euiwoong Lee](https://web.eecs.umich.edu/~euiwoong/)'s course, I asked whether a random walk that picks a neighbor uniformly at every step could find a path through *k* distinct vertices. I initially hoped for a fixed-parameter algorithm. By analyzing the walk as a Markov chain, I showed that it succeeds with constant probability in polynomial time when the graph's average degree exceeds 6<em>k</em><sup>3</sup>.

### Robust pseudorandom generation

{: #randomness }

*Advanced Cryptography* Midterm Project (Investigation) · University of Michigan · Fall 2026
{: .course-meta }

If someone learns the internal state of a pseudorandom generator, fresh randomness can help it recover. Does that also protect the privacy of the fresh input? I studied this question for the Barak-Halevi generator in [Chris Peikert](https://web.eecs.umich.edu/~cpeikert/index.html)'s course. I constructed an example in which a generator satisfies the usual definition of pseudorandomness while revealing one bit of its seed.

### Signer anonymity with ring signatures

{: #ring-signatures }

*Advanced Cryptography* Investigation 2 · University of Michigan · Fall 2026
{: .course-meta }

A ring signature lets a journalist verify that someone in a group signed a report without learning who. I studied which random choices in the construction by Rivest, Shamir, and Tauman are essential for anonymity. I also asked whether two signatures on the same report give the journalist evidence of two distinct sources. For a fixed group, I showed that one member signing twice produces the same distribution of signatures as two members each signing once.

## Software

### The Ranking Hat

*System Design of a Search Engine* Project · C++ · University of Michigan · Winter 2026
{: .course-meta }

Five classmates and I built a search engine for EECS 498. I wrote the code that compiles a search query into operations on our index, tuned the ranking function, and set up automated checks for the team. Our engine indexed 480 GB of text and answered queries in 0.7 seconds on average, including the time to generate snippets.

### Joint Teapot

Python · Shanghai Jiao Tong University · 2025
{: .course-meta }

I contributed to [Joint Teapot](https://github.com/BoYanZh/Joint-Teapot), an open-source tool for teaching assistants. One of my contributions connected the Canvas roster to Mattermost so that staff could set up [private channels for an entire class](/teaching/#making-it-easier-to-ask-for-help) with a single command.

### Bitcoin transaction verification

*Introduction to Cryptography* Project · Shanghai Jiao Tong University · Summer 2024
{: .course-meta }

For my final project, I studied how Bitcoin transactions are represented and verified. I implemented a simplified verification script to work through the cryptographic checks involved.

## Games

### Soul Symphony

*Introduction to Engineering* Final Project · Elm · Shanghai Jiao Tong University · Summer 2024
{: .course-meta }

In Soul Symphony, you compose the music that moves the platforms. If a jump looks impossible, you can open the music editor and change the rhythm to bring the next platform within reach. I created all the game's audio, from the notes in the editor to the background music and sound effects.

[Play Soul Symphony](https://focs.gc.sjtu.edu.cn/silverfocs/demo/2024/p2team12/) · [Project slides (PDF)](https://focs.gc.sjtu.edu.cn/silverfocs/demo/2024/p2team12/doc/booklet.pdf)

### Mobius

*Introduction to Engineering* Midterm Project · Elm · Shanghai Jiao Tong University · Summer 2024
{: .course-meta }

Our team built a brick-breaking game in which the ball can only break bricks of its own color. To change its color, you have to bounce it through a portal. The portals move more frequently as the levels get harder. I composed the music and designed all the sound effects for Mobius.

[Play Mobius](https://focs.gc.sjtu.edu.cn/silverfocs/demo/2024/p1team12/) · [Project slides (PDF)](https://focs.gc.sjtu.edu.cn/silverfocs/demo/2024/p1team12/doc/booklet.pdf)

### OneCard

*Accelerated Introduction to Computers and Programming* Midterm Project · C++ · Shanghai Jiao Tong University · Fall 2023
{: .course-meta }

I wrote a terminal card game for two to four players and used sockets so that players could join the same game from different computers on a local network.
