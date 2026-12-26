---
type: project
title: Workload Projection Tracker
start_date: 2026-06-01
end_date: 2026-08-14
---

# Workload Projection Tracker
I was assigned this project by Cummins Cederberg to assist project managers with seeing how much money associated with their assigned project they had allocated. Essentially, the company had used Excel sheets to keep track of assigned workloads and projections for projects but they were not utilized properly sometimes due to their complexity. This meant that the application I developed had to be simple, intuitive and accurate to be useful to the firm.

When starting this project, the first part I worked on was building parsers for the excel documents so that I could accurately read the numbers in these documents into a Pandas dataframe where I could check and validate the numbers easier. Once I built the document parsers and validated the numbers in a interactive Python notebook, I focused on finding a way to package this in a manner that was easy to distribute to people throughout the company.

After looking into various ways to package the app, I settled on a Python desktop app framework called [Briefcase](https://briefcase.beeware.org/en/stable/). This framework offered very easy packaging and allowed me to build a fullstack application with the least code possible. It also provided a built-in installer for the app which other frameworks may have omitted or made more difficult to utilize.

After settling on this framework, I built out the pipeline from the interactive notebook in a more robust manner with format checking, error handling, and data validation with "Great Expectations". I then designed and built out a very minimal UI for the app and distributed it to users for an initial test run. I  then modified the app as the format of the excel sheets changed and added more features like a PM filter and search bar.

Overall, this project taught me how to design robust ETL pipelines, develop a desktop application, and distribute a application.
