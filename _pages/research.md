---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
---

## Connectivity after edge failures

With [Thatchaphol Saranurak](https://sites.google.com/site/thsaranurak/), I'm working on a deterministic oracle that answers whether two vertices are still connected after a batch of edge failures. One question that came up was how to avoid repeating work across a hierarchy of graph clusters. I use a shared record of which surviving pieces have been joined, so each cluster can build the edge lists it needs when the algorithm reaches it. A write-up is available by [email](mailto:zjmin@umich.edu).

## Metric minimum-cost perfect matching

I've been exploring approximation algorithms for this problem in discussions with [Seth Pettie](https://web.eecs.umich.edu/~pettie/). If I enforce only the degree requirement at each vertex, a fractional solution can be much cheaper than any perfect matching. I'm interested in whether the metric can help identify which odd-set constraints matter for finding a near-optimal solution.
