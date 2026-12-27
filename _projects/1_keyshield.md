---
layout: page
title: KeyShield
description: Git pre-commit hook that blocks leaked API keys and secrets
img:
importance: 1
category: memostudycode
related_publications: false
---

**Problem.** Developers can leak credentials by accident when they push code. Many secret scanners search a repository after the fact. KeyShield tries to stop the leak earlier, on the developer's own machine.

**What it does.** KeyShield is a Git pre-commit hook. It scans staged changes for API keys and other sensitive secrets, and blocks the commit before the code reaches a remote repository.

**My part.** I designed the overall architecture. I built it with help from an AI coding agent, and I reviewed and edited the generated code by hand. I describe the build in my [Hashnode post](https://williamleongblogs.hashnode.dev/my-first-hackathon-building-keyshield-blocking-secret-leaks-at-the-source).

**Approach and status.** Built with Python, Git hooks and shell scripting for the AMD Developer Hackathon ACT III (October 2026).

**KeyShield 2.0.** If you stage a file and then edit it again, Git commits the staged version. KeyShield now checks that exact version. I also improved handling of non-ASCII filenames and added integration tests for Git workflows.

**Pull request checks.** I added a [read-only GitHub client](https://github.com/memostudycode/KeyShield/pull/12) and [connected it to GitHub Actions](https://github.com/memostudycode/KeyShield/pull/13). I used my @millionleon fork to [test the workflow](https://github.com/memostudycode/KeyShield/pull/11).

I joined the GitHub Developer Program with [KeyShield](https://github.com/memostudycode/KeyShield).
