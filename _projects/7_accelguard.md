---
layout: page
title: AccelGuard
description: Check AI workload compatibility across CUDA, ROCm, Intel XPU and CPU environments
importance: 0
category: work
related_publications: false
---

What might break if you move a PyTorch project from an NVIDIA GPU to an AMD GPU? I led Team StackBridge at the **AGENT STACK 48** hackathon, where we built AccelGuard to help developers answer that question before setting up a new environment.

**How it works.** A Python engine reads dependency manifests and compares them with curated PyTorch compatibility information for NVIDIA CUDA, AMD ROCm, Intel XPU and CPU environments. Developers can review potential conflicts in the web interface or export a JSON report.

**What the report tells you.** The prototype flags potential problems from the project configuration. It doesn't run the workload on a GPU, so you still need to test on the target hardware.

[Explore the code on GitHub](https://github.com/pizzafeastbuddies/AccelGuard-AI_Hardware_Compatibility_Engine-)
