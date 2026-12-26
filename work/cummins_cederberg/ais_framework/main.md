---
type: project
title: AIS Framework
start_date: 2026-08-15
end_date: 2026-10-01
---

# AIS Framework
I was assigned to a project where I had to assist with market demand research for a marina. This involved getting vessel position data for various vessels and analyzing the amount/composition of vessels in a specific location.

To do this, I first had to find a reliable data source for vessel tracking data. When looking into this topic, I learned that the data I needed was called vessel AIS (Automatic Identification System) data. There were many private companies I found that supplied this data. However, the cheapest and most reliable one was the [AccessAIS Dataset](https://coast.noaa.gov/digitalcoast/tools/ais.html) which is a public AIS dataset that provides historical archives for locations in the U.S.

Because the dataset is accessible as public Amazon S3 buckets, it was pretty easy to get the data I needed programatically. However, the data was stored by day ([Example Data](https://noaaocm.blob.core.windows.net/ais/csv2/csv2026/index.html)) meaning when I downloaded the data I was getting information for regions that were not relevant. This would not have been a problem if I was getting data for 1 day or 1 month but it was a problem when I was getting data for 5 years which is what I needed.

In order to solve the problem of filtering out irrelevant data, I built out a pipeline to download the files for a set datetime period while keeping storage usage low. The pipeline followed the ETL (Extract, Transform, Load) process. The way it worked was it would download a compressed .zst file (for a single day), uncompress it into memory, filter out only the points in relevant geojson file, and then store only the AIS points in the region in a local DuckDB columnar relational database. I chose a DuckDB file to store the data because I benchmarked various methods of storage (csv, sqlite, mariadb) and found that DuckDB allowed for the smallest storage footprint while enabling the best ease of use.

I then built out this pipeline into a Python package that could be utilized internally for running an analysis for any region. This package allowed me to go from a request for AIS data to a formal report for that data within <3 days, reducing the firm's usage of external firms for market research.
