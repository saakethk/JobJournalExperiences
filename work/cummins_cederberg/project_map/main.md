---
type: project
title: Project Map
start_date: 2026-07-01
end_date: 2026-11-15
---

# Project Map
I was tasked with redesigning the Cummins Cederberg project map. The initial project map was very simple and static meaning it was not searchable, and lacked the ability to be updated automatically.

I started the project off by taking a small sample of projects the firm had completed and attempted to build a prototype that could be shown to higher ups. The initial project map was a very basic HTML page with some simple JavaScript. This wasn't really scalable and lacked a lot of the features that my project manager wanted. So I looked into a data visualization tool called [Kepler.gl](https://kepler.gl/).

Kepler ended up being a lot better tool to utilize for the project map so I looked into all its features and how I could adapt it to provide a more customized application with some specific tools. I learned that I could use it with React which provided me the customizability I needed. I made a prototype with this and it recieved good reception so I was tasked with improving it.

The primary problem with the previous project map was that it was static and lacked a lot of projects. Some of these projects were not shown on the previous project map because the company had over 13 years of projects and their method of recording locations for these projects evolved over the years. Because of the nonuniform manner in which locations were recorded for projects, I had to develop a way to  extract latitude and longitude for the 1300+ projects the company had worked on.

I initially tried developing the extraction system for project coordinates using just heuristics and regex but this failed often at scale. I ended up building a system using local LLMs and the Google Maps API to determine project locations for all the projects. Building this system involved multiple iterations where I started off with a one-shot call and transformed it into an agent capable of tool calling and verifying project coordinates.

Once I developed this, we ran the project coordination extraction system on all the projects and had another intern manually validate a sample of the projects. We then checked the accuracy and tweaked the extraction system which yielded a ~10% improvement resulting in a validation accuracy of ~90%. This was deemed sufficient and we decided to deploy it.

Before deployment, I refined the initial Kepler-React app I had developed and added the ability for users to report incorrect coordinates. The idea was that the project map would improve over time through user reports. To actually get the project deployed, I had to work with the company's IT department and learned a lot about inbound/outbound traffic monitoring, secure networks, and VPNs.

After collaborating with the IT department, we managed to build a continous integration/deployment pipeline that would update the projects on the map and allow me to scale the platform in the future through updates. I was allowed to release the app as a internal web tool. I officially released it in the beginning of November in the weekly coordination meeting to 100+ employees.
