---
type: project
title: Grasp
start_date: 2025-10-25
end_date: 2025-10-26
link: https://github.com/saakethk/grasp-ai-days-hackathon
---

# Grasp
Grasp is a project I developed at the UF AI Days 2025 Hackathon. We came up with the idea for Grasp based on our personal experiences. Essentially, everyone on our team was a freshman and we all found that the pace at which technologies were evolving was very fast. For us to keep up with these new technologies and trends, we wanted a central app where we can see these technology trends in a unified web app. Grasp is what we decided to call it because it's meant to help people Grasp ideas faster.

For this project, the first thing I worked on was setting up the architecture and scaffolding for this project. We decided to use a Supabase PostgreSQL database with a HTML frontend and Python FastAPI Backend. I set up the scaffolding, and the process for deploying it on Google Cloud Run.

On the team, we decided to focus most of our time on ideating and then allocated roles to each member with me being responsible for the backend services and deployment. By seperating roles like this, we managed to effectively utilize all our experiences and ensure that none of us were overloaded.

For the backend service, I used Reddit's open-source library and built out endpoints which would run every 10 minutes to cache and generate AI summaries of the latest trends. We also had a system to determine when a topic was going out of popularity (becoming stale). Essentially, we would count mentions of topics every 15 minutes and have a natural decay for topics so that they go out of popularity naturally.

This was the first hackathon I had ever participated in and I was very proud of the result. We managed to make a fully functioning app which we deployed on Netlify. I learned how to take an idea to a product in a short time which I found very fun.

I actually found working on this idea so fun that I created my own improved version of it after the hackathon ([See Here](https://github.com/saakethk/grasp-scalable)). This improved version utilizes asynchronous requests and a less resource-intensive processing system.
