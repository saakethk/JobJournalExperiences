---
type: project
title: Baby Quant
start_date: 2026-01-23
end_date: 2026-01-25
link: https://devpost.com/software/baby-quant
---

# Baby Quant
Baby Quant is a project I helped build at Swamphacks XI. Me and my team were all interested in working with financial data in some way and wanted to come up with a project that satisfied that interest. Baby Quant was designed to help beginners like some people on our team become acclimated with the process of creating and testing stock trading algorithms in a intuitive manner.

For this project, we divided up roles like I had done in previous hackathons. I personally took on the responsibility of designing the backtest system and connecting the Reddit data source. The backtest system was the part I was most proud of because I managed to design a backtest class that was flexible enough to support multiple sources and accept custom algorithms to run. The backtest system was exposed over a FastAPI backend which took a post request of code and then returned metrics like win-loss percentage and mean returns.

The application as a whole was a local website with a block-like interface for the frontend. The idea behind this was that we wanted to emulate a simple coding interface like what Scratch has so we could keep the platform as intuitive as possible. For these blocks, we utilized a open-source library called [Blockly](https://www.blockly.com/) which would allow us to have these blocks in the frontend translate to custom code that could be sent to the backend for the backtest.

Overall, we managed to complete a minimum viable product where we could code basic quantitative algorithms and test them for various stocks. Our platform managed to convert the blocks to executable code for the backtest and return metrics related to its performance.
