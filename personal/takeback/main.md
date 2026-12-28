---
type: project
title: Takeback
start_date: 2026-10-24
end_date: 2026-10-25
link: https://devpost.com/software/chessreplay
---

# Takeback
Takeback is a project that I worked on at Gator Hack V. I had personally played chess as a kid and found that I would want to replay games that I had lost often. Because other members of our team felt the same, we decided to collectively create a project based on this problem.

The idea with Takeback was that we could create a more realistic clone of an opponent based on that opponents games. Rather than just making the clone be based on rating, we made it actually mimic a user's specific play patterns and timing.

The way me developed our model to be a better opponent clone is by allowing users to connect their opponents chess.com games by username, and then training our model on the opponents dataset of games. Because some users had very few games, our model was based on a existing model that would be based on pure rating and the training we did would nudge the weights. We also trained a seperate model for timing.

Due to our model modifying an existing model, it doesn't require as much training data meaning users can create clones in a very fast manner. When we benchmarked our models, we found that we were able to retain the accuracy level of a chess model while delivering realistic timing performance.

My personal contributions involved developing the infrastructure and backend for the application. I setup a docker container image with a local LLM, and our training pipeline for our clone model. I designed the backend to have a training queue where everytime a user request a specific opponents clone, we queue a training job if we don't have their model cached. This job queue method of training allows us to train on fixed hardware.

Overall, we were able to finish the application and got it functioning as a single docker container that could be pulled. It also functions as an application that allows users to create an account, log in, load in their games, play past opponents, browse our library of cached opponents, analyze past games with local LLMs, and replay games with LLM analysis for detection of critical points in the game.
