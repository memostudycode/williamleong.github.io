---
layout: page
title: Weave
description: A local knowledge graph for linking, searching and exploring personal notes
importance: 2
category: memostudycode
related_publications: false
---

Weave lets me look at a note in two ways. I can search for a phrase to find the note itself, or follow its links to see how it relates to other ideas.

**My part.** I added tags and pinned notes, then [extended the graph view](https://github.com/memostudycode/Weave/commit/a89015cb15b558d792864d0f4f52e45a56c81289) with search, tag filters and relationship highlighting. For example, I can filter the graph to one topic and select a note to see its neighbors.

**Storage.** A small Node.js process serves the app locally. The notes stay in plain JSON files that users can export and import without an account.

[Explore Weave on GitHub](https://github.com/memostudycode/Weave)
