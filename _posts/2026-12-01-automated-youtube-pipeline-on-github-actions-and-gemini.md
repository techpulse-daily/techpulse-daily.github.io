---
layout: post
title: "Automated YouTube Pipeline on GitHub Actions and Gemini"
description: "Learn how to build a daily automated video publishing pipeline using free-tier GitHub Actions, SQLite state management, and Gemini API limits."
date: 2026-12-01
categories: [news]
---

I set up an automated daily video pipeline that runs four channels entirely inside GitHub Actions free tiers and Gemini quotas.

The 2,000-minute monthly limit on Actions and the 20-request daily cap on Gemini forced every architectural choice. SQLite acts as the state store for tracking scheduled uploads, keeping things simple without an external database.

Video rendering runs through Remotion directly in the runner, while audio relies on a cascade that falls back from Gemini TTS to edge-tts when rate limits hit. The renderer broke first by consuming memory on large jobs, forcing chunked processing to stay within runner limits.

If I rebuilt this today, I would skip the LLM audio generation entirely and lean on local edge-tts for stability. What would you have swapped in to stay under free-tier limits?
