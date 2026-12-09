---
layout: post
title: "Why ORMs Generate Slow SQL and How to Fix It"
description: "Discover why object-relational mappers generate inefficient SQL, how the N plus one query problem destroys performance, and what you can do to fix it."
date: 2026-12-07
categories: [evergreen]
---

A literal translator turns one simple order request into three hundred separate questions because of how their phrasebook is organized.

This is what an object relational mapper—an ORM, software that converts application code into database queries—does by default.

## The mechanics of abstraction

When your app requests a customer's ten recent orders, the ORM first asks the database for just the list of order IDs. Then, instead of grabbing all details at once, it sends ten separate database queries to fetch items for each order one by one.

Engineers call this the N plus one problem, and it turns a ten-millisecond query into a slow two-second page load. 

## Where efficiency breaks down

ORMs prioritize clean programmer convenience over database efficiency, leaving optimization and query tuning entirely up to you. The abstraction hides the actual database traffic from your immediate view during development. 

## Why it matters in production

Have you ever checked your database logs and caught hundreds of identical queries running for a single page visit? 

When scaling an application, ignoring these generated queries introduces severe latency bottlenecks. Understanding the underlying SQL generation helps identify where convenience trades away runtime performance.
