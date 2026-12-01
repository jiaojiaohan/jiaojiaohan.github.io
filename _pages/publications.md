---
layout: page
permalink: /publications/
title: research
description: LLM interpretability, agents and systems, and recommender systems.
nav: true
nav_order: 2
---

{% include bib_search.liquid %}

## LLM Interpretability

<div class="publications">

{% bibliography --query @*[research_area=llm_interpretability] --group_by none %}

</div>

## LLM Agents and Systems

<div class="publications">

{% bibliography --query @*[research_area=llm_agents_systems] --group_by none %}

</div>

## Recommender Systems

<div class="publications">

{% bibliography --query @*[research_area=recommender_systems] --group_by none %}

</div>
