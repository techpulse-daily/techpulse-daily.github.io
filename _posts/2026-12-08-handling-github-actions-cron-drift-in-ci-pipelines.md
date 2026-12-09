---
layout: post
title: "Handling GitHub Actions Cron Drift in CI Pipelines"
description: "Learn how to detect and mitigate GitHub Actions cron schedule drift in CI pipelines using backup triggers, lock file guards, and automated alerts."
date: 2026-12-08
categories: [news]
---

Picture a CI pipeline that kicks off every night at 02:00 UTC via a GitHub Actions cron. The workflow expects a fresh build artifact before the next day’s release, so downstream jobs depend on that timestamp.

At 02:00 the runner never starts. GitHub’s shared infra drifts; the next tick lands at 07:30. Your downstream job, still waiting, eventually times out and the release is blocked. By the time the backup tick—your “duplicate‑tick guard” in daily.yml—fires at 08:00, the artifact is stale and the release window is missed.

The pattern we adopted: a primary cron entry plus a secondary one an hour later, each wrapped in a guard that checks a lock file before proceeding. If the primary succeeded, the backup exits early; if the primary missed, the backup runs. A lightweight watchdog monitors the lock and alerts when only the backup has fired, signalling a drift event.

The fix isn’t free. Adding the backup doubles the number of scheduled runs, increasing runner minutes and costing a few cents per month. The guard logic adds a couple of lines to every workflow, and the alerting channel needs to be wired into on‑call.

How do you handle cron drift in your pipelines—primary‑only, backup guards, or something else?
