---
layout: about
title: Home
permalink: /
subtitle: University of Michigan · Shanghai Jiao Tong University
profile:
  align: right
  image: zhengjie-min.webp
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

{% include academic-style.html %}

I'm a dual-degree undergraduate studying computer science at the University of Michigan and mechanical engineering at Shanghai Jiao Tong University through the [UM–SJTU Joint Institute](https://gc.sjtu.edu.cn/).

My main [research interests](/research/) are graph algorithms and combinatorial optimization. I especially like problems where a property of the graph lets us save work. I also study [randomized algorithms and cryptography](/projects/#theory).

I grade for [EECS 376](/teaching/#michigan) at Michigan. Before moving to Ann Arbor, I was a [teaching assistant](/teaching/#shanghai) for programming, engineering, and linear algebra courses in Shanghai.

<div class="academic-contact">
  <a href="mailto:{{ site.data.socials.email }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i>{{ site.data.socials.email }}</a>
  <a href="https://github.com/{{ site.data.socials.github_username }}"><i class="fa-brands fa-github" aria-hidden="true"></i>GitHub</a>
  <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}/"><i class="fa-brands fa-linkedin" aria-hidden="true"></i>LinkedIn</a>
</div>

<section class="research-pair" aria-labelledby="current-research">
  <h2 id="current-research">Current research</h2>
  <div class="research-item">
    {% include connectivity.svg %}
    <div>
      <h3><a href="/research/#connectivity-after-edge-failures">Connectivity after edge failures</a></h3>
      <p>Suppose we have time to preprocess a graph. Once we learn which edges have failed, how quickly can we tell whether two vertices are still connected?</p>
    </div>
  </div>
  <div class="research-item">
    {% include matching.svg %}
    <div>
      <h3><a href="/research/#metric-minimum-cost-perfect-matching">Metric minimum-cost perfect matching</a></h3>
      <p>We want to pair up all the vertices of a graph at minimum total distance. Can we find a nearly optimal pairing without computing every distance?</p>
    </div>
  </div>
</section>

## Programming

I've been competing in programming contests since high school. I represented Michigan on the team *Leaders and Best* at the [2025 ICPC East Central Regional](https://www.cs.cmu.edu/~yangp/icpc/20251109NAEast25.pdf#page=3). In Shanghai, I directed TechJI, the technology department of the [Joint Institute Student Union](https://gc.sjtu.edu.cn/campus-life/student-organizations/ji-student-union/).

At Michigan, five classmates and I built a [search engine](/projects/#the-ranking-hat). At the Joint Institute, I made all the music and sound effects for two games, [Mobius](/projects/#mobius) and [Soul Symphony](/projects/#soul-symphony). In Soul Symphony, players can arrange the notes themselves to move the platforms.
