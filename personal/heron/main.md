---
type: project
title: Heron
start_date: 2026-10-17
end_date: 2026-10-18
link: https://devpost.com/software/crewsafe
---

# Heron
At Swamphacks XII, a company called [Sperry Tech](https://sperrytech.ai) hosted a sponsored track which asked for an application that would alert site workers to hazards in realtime like animals, flooding, thunder, ect. We chose this track because it provided a really unique problem statement that would allow us to pursue the problem through a data science lens unlike past projects I had done.

We were a two-person team and focused most of our efforts on developing a machine learning model that could take in multiple inputs like past hazard reports, flood reports, thunder reports, and condense them into one interpretable hazard rating. Our model took in a total of 28 physical variables and we made it output a continous rating between 0 and 10.

When developing the model, we developed pipelines to extract real-time values for all of these 28 physical variables. These pipelines allowed us to calculate this continous hazard rating in near real-time. We trained it on over 5 years of historical data and were able to get validation/test accuracies up to 90%. We got this high accuracy by benchmarking various models such as decision trees, XGBoost models, conventional neural networks, and regression models.

In the end, we chose our final model as a XGBoost model because of its balance of fast inference speed and relatively high accuracy. We then freezed the trained model and built out a pipeline where data gets ingested via a publisher subscriber model that commits the latest data to a PostgreSQL dataset which is used to retroactively retrain the dataset every month.

After building out the pipeline, we worked on integrating it into a Swift app so that it would be easy for workers to view the hazard rating and recieve alerts in real-time. We made it fully functional and got awarded an [honorouble mention](https://sperrytech.ai/events/swamphacks) from Sperry Tech. Overall, it was a very insightful project where I got to work with new technologies like Swift and the publisher subcriber model.
