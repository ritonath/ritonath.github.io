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

- A. Baldua, **R. B. Nath**, S. Vasudeva and T. Rambha. Charge scheduling and infrastructure planning for solar-integrated electric bus systems. *Under review.*

## Conference presentations

<!-- Fill in the exact titles and dates. -->
- **R. B. Nath** and T. Rambha. *[Add title]*. Indian Management Research Conference (IMRC), IIM Ahmedabad, 2024. **Runner-up, Best Research Presentation (Transportation & Logistics track).**
- **R. B. Nath**, T. Rambha and M. Schiffer. *[Add title]*. 33rd European Conference on Operational Research (EURO 2024), Technical University of Denmark, Copenhagen, 2024.
- **R. B. Nath** and T. Rambha. *[Add title — variable neighbourhood search for joint optimization of e-bus planning]*. Transportation Research Board (TRB) 103rd Annual Meeting, Washington, D.C., 2024.

## Posters

- MIP Workshop 2024, IIT Bombay, December 2024.
- PMRF Annual Symposium 2024, IIT Indore, March 2024.
