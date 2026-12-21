---
layout: post
title: "On-Call Rotations for Small Engineering Teams Under Six"
description: "Learn how small engineering teams under six engineers can prevent on-call burnout by reducing alert surface areas instead of extending rotations."
date: 2026-12-17
categories: [news]
---

A six-person engineering team running a one-week on-call rotation burns out by month four.

Picture a small team of six engineers running core payment flows. The textbook rotation schedule puts everyone on primary pager duty once every six weeks.

In practice, that means an engineer is on-call, recovering, and barely settling into deep work before their shift rolls around again. A sev-2 database connection spike at 2 AM on a Thursday doesn't wrap cleanly at handoff. The incident context carries over into Friday, the primary engineer spends Monday finishing the post-mortem, and focused development time is shot.

The obvious change teams reach for is stretching the rotation to two weeks so handoffs happen less often. That just trades cadence for dread: two straight weeks of interrupted sleep leaves engineers watching the calendar with anxiety.

The real fix that changes the math isn't the schedule; it's the alert surface. If an alert doesn't have an automated runbook or demand immediate human intervention, drop it to an asynchronous channel. Incident carry-over drops fast when you stop paging humans for self-healing transient spikes.

What is your team's threshold for deleting an alert that woke someone up for an issue requiring zero action?
