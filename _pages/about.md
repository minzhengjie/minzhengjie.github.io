---
layout: about
title: about
permalink: /
subtitle: University of Michigan · Shanghai Jiao Tong University
profile:
  align: right
  image: zhengjie-min.webp
  more_info:
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<style>
  .profile picture {
    display: block;
    aspect-ratio: 1;
    overflow: hidden;
    border-radius: 0.25rem;
  }

  .profile picture img {
    height: 100%;
    object-fit: cover;
    object-position: 40% center;
    transform: scale(1.57);
    transform-origin: 50% 42%;
  }

  @media (max-width: 575px) {
    .profile picture {
      max-width: 16rem;
      margin-inline: auto;
    }
  }
</style>

I'm a dual-degree undergraduate studying computer science at the University of Michigan and mechanical engineering at Shanghai Jiao Tong University. I'm interested in graph algorithms and combinatorial optimization, especially how graph structure can help us update an answer quickly when the graph changes.

[zjmin@umich.edu](mailto:zjmin@umich.edu) · [GitHub](https://github.com/mQzLjP)

## Research

### Connectivity after edge failures

With [Thatchaphol Saranurak](https://sites.google.com/site/thsaranurak/), I'm working on a deterministic oracle that answers whether two vertices are still connected after a batch of edge failures. One question that came up was how to avoid repeating work across a hierarchy of graph clusters. I use a shared record of which surviving pieces have been joined, so each cluster can build the edge lists it needs when the algorithm reaches it. A write-up is available by email.

### Metric minimum-cost perfect matching

I've been exploring approximation algorithms for this problem in discussions with [Seth Pettie](https://web.eecs.umich.edu/~pettie/). If I enforce only the degree requirement at each vertex, a fractional solution can be much cheaper than any perfect matching. I'm interested in whether the metric can help identify which odd-set constraints matter for finding a near-optimal solution.

### A random walk for *k*-Path

In [Euiwoong Lee](https://web.eecs.umich.edu/~euiwoong/)'s parameterized algorithms course, I studied whether a simple random walk could find a path through *k* distinct vertices. I showed that it can do so with constant probability in polynomial time when the graph's average degree is sufficiently high. That project got me interested in what even a simple algorithm can do when the graph has the right structure.

## Teaching

I was a teaching assistant for linear algebra at the University of Michigan. I led recitations and office hours, and used student feedback to adjust my explanations and pacing.
