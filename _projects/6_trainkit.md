---
layout: page
title: Eureka TrainKit
description: A shared training engine for the command line and web dashboard
importance: -1
category: millionleon
related_publications: false
---

I started **Eureka TrainKit** at [Eureka Lab](https://github.com/EurekaLabHQ/Eureka_Lab_Portfolio) while studying Sebastian Raschka's _Build a Large Language Model (From Scratch)_. I wanted to follow an experiment from configuration through training and evaluation, then change one setting and try again.

The command line and web dashboard use the same training engine. The goal is to let individual developers move between classical machine learning, deep learning and LLM fine-tuning without learning a different workflow for each.

**My part.** I worked on TrainKit through three accounts. As @pizzafeastbuddies I built the CLI and dashboard with Mistral Vibe. As @memostudycode I added [explicit trust checks for local checkpoints](https://github.com/EurekaLabHQ/Eureka_TrainKit/pull/13) and [isolated experiment files](https://github.com/EurekaLabHQ/Eureka_TrainKit/pull/14). I used @millionleon to merge changes, including the [updated test report](https://github.com/EurekaLabHQ/Eureka_TrainKit/pull/15).

**Status.** This is an experimental project. Basic CPU workflows have passed initial checks. End-to-end LLM validation is still pending.

[Source and validation notes](https://github.com/EurekaLabHQ/Eureka_TrainKit) · [My announcement on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7542590025268592640/)
