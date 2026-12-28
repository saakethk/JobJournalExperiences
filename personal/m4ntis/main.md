---
type: project
title: M4ntis
start_date: 2026-09-27
end_date: 2026-09-28
link: https://devpost.com/software/m4ntis
---

# M4ntis
M4ntis is a project I worked on at HackGT 13. I wanted to explore working on hardware-oriented projects and I found teammates who were interested in this as well. We were also all interested in finance so we decided to extend our work on a past project we had started called [Baby Quant](../baby_quant/main.md).

Essentially, with Baby Quant, we had developed a intuitive workbench that allowed users to craft quantitative trading strategies and backtest them easily. The goal with M4ntis was to extend this functionality by polishing the backtesting part and the strategy builder, adding the ability to deploy on real hardware, and the ability to create strategies with the assistance of LLMs.

The way M4ntis worked is that we would have the user create a trading strategy using a block interface. Then we built a abstract syntax tree from the user created code. The code was then translated to raw assembly code that could run on an optimized simulated CPU on our FPGA. The simulated CPU was built by two of our teammates who were pursueing a computer engineering degree.

My personal responsibility was creating the translation code between the users algorithm represented by blocks and running the translated code on the simulated CPU ticker by ticker. I was also responsible for reading the results of the backtest on the simulated CPU and returning it to the user. Another big part of the project I worked on was creating the harness for an LLM to develop, test, and analyze trading strategies in our developed environment.

Overall, our final product ended up very polished and I was proud of the fact that we were able to have hardware and software work together. Also, I was proud of the fact that the team was able to utilize LLM tools like Cursor to enhance our process of building out the platform.
