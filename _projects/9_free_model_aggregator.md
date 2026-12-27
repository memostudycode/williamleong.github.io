---
layout: page
title: Free Model Aggregator
description: Two merged fixes for local model selection and inline image handling
importance: 3
category: memostudycode
related_publications: false
---

I contributed two fixes to [Free Model Aggregator](https://github.com/AryanPatelx/free-model-aggregator) as @memostudycode. Both were merged upstream.

**Local model selection.** A user choosing a local Ollama model could see cloud models in the same picker. [PR #72](https://github.com/AryanPatelx/free-model-aggregator/pull/72) filters out those cloud entries.

**Inline images.** Clients can use different capitalization for the `data:` and `;base64,` markers in image URLs. [PR #76](https://github.com/AryanPatelx/free-model-aggregator/pull/76) makes the parser recognize those markers regardless of case.
