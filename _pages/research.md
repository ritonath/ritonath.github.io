---
permalink: /research/
title: "Research"
author_profile: true
---

## Current work: battery swapping operations for electric fleets

In an IISc–Shell collaborative project at CiSTUP, I develop optimization models for swap allocation and battery charge scheduling at swapping stations serving commercial fleets of electric two- and three-wheelers.

## Current work: distributionally robust vehicle scheduling

I am developing distributionally robust optimization models for vehicle scheduling under uncertainty. Instead of assuming one probability distribution for uncertain quantities, the schedule is built to perform well across a whole family of plausible distributions, so it stays reliable when real conditions differ from historical data. This work is in collaboration with [Prof. Arjun Ramachandra](https://www.iimb.ac.in/user/253/arjun-ramachandra) (Decision Sciences, IIM Bangalore).

<!-- Add which uncertainty you model (e.g. travel times, energy use) and your solution approach. -->

## Charge scheduling and infrastructure planning for solar-integrated e-bus systems

On-site solar generation can lower charging costs, but it varies with the seasons. I model the joint planning of charging station capacity, battery storage and solar panels, together with charge scheduling, as a two-stage multi-scenario linear program, and solve it with Benders decomposition. On data from Durham Region Transit (Ontario, Canada) and Action Buses (Canberra, Australia), solar generation at selected terminals cuts costs by 11.18% and 21.57% respectively.

*Paper:* [Transportation Research Part E, 2027](https://doi.org/10.1016/j.tre.2026.105416)

## Co-optimizing station locations, trip assignment and charging schedules for electric buses

Electric bus operators usually decide where to build chargers, which trips each bus serves, and when each bus charges as three separate problems. I formulate them as one mixed-integer linear program and solve large instances with an iterated local search heuristic. Planning them jointly cuts operating costs by about 14.1% and total costs by about 4.1% compared with sequential planning.

*Paper:* [Transportation Research Part C, 2024](https://doi.org/10.1016/j.trc.2024.104839)

## Dynamic rebalancing of bike-sharing systems with deterministic policy gradients

Bike-sharing stations run empty or full through the day. I model rebalancing as a Markov decision process and train deterministic policy-gradient agents, evaluated on Capital Bikeshare (Washington, D.C.), Bluebikes (Boston) and Citi Bike (New York City) data. This was my M.Tech (Research) thesis at IISc.

<!-- TIP: add a figure for each project. Upload the image to /images/ and write:
![Short description](/images/your-figure.png)
-->
