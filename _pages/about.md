---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
I am a PhD student at the [College of Computing and Data Science](https://www.ntu.edu.sg/computing), [Nanyang Technological University](https://www.ntu.edu.sg/), advised by [Daniel Paulin](https://sites.google.com/site/paulindani/home).

My research focuses on the theory, algorithms, and applications of generative modelling. I am also interested in statistics and machine learning more broadly.

I received my [master's degree in Mathematical Sciences](https://www.maths.ox.ac.uk/study-here/postgraduate-study/msc-courses/msc-mathematical-sciences-omms) from the University of Oxford in 2024 and my bachelor's degree in Mathematics from the [University of Liverpool](https://www.liverpool.ac.uk/) in 2023.

{% assign news = site.data.news | sort: 'date' | reverse %}
{% if news.size > 0 %}
<section class="home-news" aria-labelledby="news">
  <h2 id="news">News</h2>
  <ul class="home-news__list">
    {% for item in news %}
    <li>
      <time datetime="{{ item.date | escape }}">{{ item.date | date: '%b %Y' }}</time>
      <div>{{ item.summary | markdownify }}</div>
    </li>
    {% endfor %}
  </ul>
</section>
{% endif %}


