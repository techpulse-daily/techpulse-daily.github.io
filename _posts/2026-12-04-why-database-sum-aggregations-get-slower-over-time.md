---
layout: post
title: "Why Database SUM Aggregations Get Slower Over Time"
description: "Learn why running a SQL SUM query over growing tables degrades performance and how materialized views solve slow dashboard loads."
date: 2026-12-04
categories: [evergreen]
---

Imagine a store clerk who re-reads every paper receipt since January just to tell you today's total sales.

## Why SUM Scans Fail at Scale

That is exactly what a database does when you run a SUM query, which adds up values across millions of database rows on the fly.

On January first, there are only ten receipts to read, so the database answers in one millisecond. By December, three million sales have happened, forcing the server to read every single row off disk all over again.

## The Engineering Fix

Engineers solve this using a materialized view, which is a pre-calculated summary saved to disk that updates a running total after every sale.

Computing history from scratch on every request turns a quick dashboard load into a multi-second outage.

## Operational Impact

Does your dashboard slow down? Have you ever watched your company dashboard get five seconds slower on the last day of the month than on the first?
