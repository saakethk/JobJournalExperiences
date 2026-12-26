---
type: team
title: Team Ladder
start_date: 2025-09-01
end_date: 2026-08-01
---

# Team Ladder
This is the first team I was assigned to when I started working for the Virtual Learning Lab. Team Ladder was a 4-person team that was meant to work in an agile fashion to develop a word ladder game for the [Storiza](http://storizareading.org/) platform. Our goal was to develop and verify a methodology for generating these word ladder games in a customizable fashion for users using LLMs.

Now generating these responses would usually be deemed pretty easy because it would just be a matter of prompt engineering. However, because the Storiza platform was designed for elementary school students, it required sufficient guardrails and extensive testing to prove the platform would not generate innappropriate exercises or exercises that were too easy/difficult.

Given that the actual prompt engineering was very reliant on the evaluation framework, we focused most of our initial efforts on developing this evaluation framework. You can see the framework we ended up developing in the research poster below. This poster was submitted to the UF DSI Symposium where it won 1st place Best Poster Award.

![Dsi research poster](./assets/dsi_research_poster.png)

After finishing up this research into an evaluation framework, we worked on implementing the research we completed into the Storiza platform for a beta test. Implementing this research into the Storiza platform meant I had work with a predominantly React codebase with Typescript. We ended up fully implementing the feature and got engagement/accuracy data when we ran it with a cohort of 20+ students over the summer.
