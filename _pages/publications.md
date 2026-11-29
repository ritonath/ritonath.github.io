---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
<div class="wordwrap">An up-to-date list is also on <a href="{{ site.author.googlescholar }}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}

<!-- Journal articles are generated automatically from the files in the _publications folder. -->
{% for category in site.publication_category %}
{% assign title_shown = false %}
{% for post in site.publications reversed %}
{% if post.category != category[0] %}{% continue %}{% endif %}
{% unless title_shown %}
<h2>{{ category[1].title }}</h2><hr />
{% assign title_shown = true %}
{% endunless %}
{% include archive-single.html %}
{% endfor %}
{% endfor %}

## Under review

- **R. B. Nath**, M. Baldua, V. Vasudeva and T. Rambha. "Charge schedule optimization and infrastructure planning for solar-integrated electric bus transit systems." Under review. [[arXiv]](https://arxiv.org/abs/2504.20790) [[Code]](https://github.com/transnetlab/csp-res)

## Working papers

- **R. B. Nath**, A. Ramachandra and T. Rambha. "Distributionally robust vehicle scheduling problem." In preparation.
- **R. B. Nath** and T. Rambha. "Managing battery swapping station operations." In preparation.

## Conference presentations

- **R. B. Nath**, M. Baldua, V. Vasudeva and T. Rambha. "Charge schedule optimization for solar-integrated electric bus transit systems." India Management Research Conference (IMRC), IIM Ahmedabad, 2024. **Runner-up, Best Research Presentation (Transportation & Logistics track).**
- **R. B. Nath**, M. Baldua, V. Vasudeva and T. Rambha. "Charge scheduling with renewables for electric buses using stochastic optimization." 33rd European Conference on Operational Research (EURO 2024), Technical University of Denmark, 2024.
- **R. B. Nath**, T. Rambha and M. Schiffer. "Joint optimization of station locations, trip assignment, and charging schedules for electric buses using variable neighborhood search." 103rd Transportation Research Board (TRB) Annual Meeting, Washington, D.C., 2024.
- **R. B. Nath**, A. Kadwe and T. Rambha. "Optimizing charging schedules and vehicle assignment for electric bus fleet." INFORMS Annual Meeting, 2022.

## Posters

- "On the impact of co-optimizing station locations, trip assignment, and charging schedules for electric buses." Mixed Integer Programming (MIP) International Workshop, IIT Bombay, December 2024.
- "On the impact of co-optimizing station locations, trip assignment, and charging schedules for electric buses." PMRF Annual Symposium, IIT Indore, March 2024.

## Invited talks

- "Dynamic rebalancing in bicycle sharing systems using deterministic policy gradients." Online Workshop on Deep Reinforcement Learning, IISc Bangalore, October 2021.
