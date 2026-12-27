---
layout: page
title: WebScout
description: Answers questions from web pages and shows its evidence
img:
importance: 3
category: pizzafeastbuddies
related_publications: false
---

**Problem.** A web answer is only useful if you can check it. WebScout answers a question from web pages and shows the proof. Every answer is copied word for word from a real page, with its source, its evidence and each step the engine took. If the pages do not hold a good answer, it says so instead of guessing.

**Approach.** A seven-step pipeline: understand the question, discover pages, fetch them, extract possible answers from tables, structured data and text, select the best one, verify it against the page text, and format the answer with its evidence. It is written in TypeScript, with a React web interface and tests in Vitest.

**Where a model fits.** By default the engine retrieves pages and verifies each answer against the page text. It needs no AI model, API key or paid service. An optional model step is included: it asks an OpenAI-compatible server, such as vLLM on an AMD ROCm GPU, to copy one exact value from numbered passages and cite the passage. If that step fails or finds nothing, the pipeline falls back to the verified answer. The default pipeline does not use it.

**My part.** During AMD AI League, I [added a fallback search path and a retrieval time budget](https://github.com/memostudycode/WebScout/pull/5). I also [connected the web interface to the engine](https://github.com/memostudycode/WebScout/pull/10). I submitted these changes as @pizzafeastbuddies.

Code: [memostudycode/WebScout](https://github.com/memostudycode/WebScout)
