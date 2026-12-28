---
type: project
title: Deepsift
start_date: 2026-10-01
end_date: 2026-12-01
link: https://pypi.org/project/deepsift/
---

# Deepsift
Deepsift is a Python library I developed due to a personal need for utilizing quality, free Reddit data. I have utilized the Reddit API in the past in projects like [Grasp](../grasp/main.md). However, since then Reddit has stopped providing their API for free but archive sites like [Artic Shift](https://github.com/ArthurHeitmann/arctic_shift) do provide it for public use. But I found downloading several years of data from very active subreddits very difficult to do so I decided to create this library.

Deepsift essentially pulls data from sources like Artic Shift in a more efficient way by utilizing multithreading and asynchronous calling to handle paginated responses faster. It also allows for users to easily apply filters lazily, reducing the memory requirements for downloading this data.

I built out the initial scaffolding and a very simple minimum viable product before utilizing Antigravity with Gemini models to polish up the code. I have then used the library to create datasets such as a [Resume Reviews Dataset](https://www.kaggle.com/datasets/saakethrkesireddy/reddit-resumes-corpus).
