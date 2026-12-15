---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
---

{% include academic-style.html %}

I'm interested in graph algorithms and combinatorial optimization. At Michigan, I've been working on connectivity under edge failures and approximation algorithms for matching.

## Connectivity after edge failures

I started working on this problem after [Thatchaphol Saranurak](https://sites.google.com/site/thsaranurak/) raised it at a course meeting. A connectivity oracle preprocesses an undirected graph. When a batch of edges fails, we update the oracle so it can answer queries about which vertices are still connected.

In the approach I studied, the graph is decomposed into a hierarchy of clusters. The bottleneck was maintaining lists of incident edges at several levels of the hierarchy. I wanted to know how much of that work I could do once and reuse across levels.

My approach uses a minimum spanning tree with edge weights determined by the hierarchy. Within a cluster, deleting *k* tree edges leaves *k* + 1 fragments. In preorder, those fragments occupy at most 2<em>k</em> + 1 intervals. This lets me rebuild the lists as I need them by rearranging a small number of intervals.

Given a separator-expanding hierarchy of logarithmic height and constant expansion, my deterministic algorithm processes *d* failures in <span style="white-space: nowrap"><em>O</em>(<em>d</em> log <em>n</em> log log <em>n</em>)</span> time, matching the randomized bound under these assumptions. Another undergraduate independently obtained the same bound, and we're working on combining our approaches.

[Email me for the draft](mailto:zjmin@umich.edu?subject=Connectivity%20oracle%20draft)

## Metric minimum-cost perfect matching

Following discussions with [Seth Pettie](https://web.eecs.umich.edu/~pettie/), I've been looking for a near-linear-time approximation algorithm for minimum-cost perfect matching in a graph metric. We want to pair up all the vertices, and the cost of a pair is the length of a shortest path between them.

A small example illustrates one difficulty. Imagine two triangles joined by a single expensive edge. In the linear relaxation with only degree constraints, we can take half of each edge in the triangles. Every vertex then has total incident weight one, and we pay nothing to cross between the triangles. But any perfect matching must pair at least one vertex from one triangle with a vertex from the other.

The same argument applies to any odd set of vertices. I've been trying to understand how to identify the odd sets that matter for a good approximation without computing all the pairwise distances.

For course projects on randomized algorithms and cryptography, see my [course projects](/projects/#theory).
