---
layout: post
title: "Why Full Table Scans Happen Even with an Index"
description: "Learn why databases perform full table scans despite having an index when queries use leading wildcards or wrap columns in SQL functions."
date: 2026-12-24
categories: [evergreen]
youtube_id: ZDzJWrJk7w8
---

A phone book is useless when you need to find every name ending in son.

## How indexes organize data

An index is a pre-sorted lookup copy of your table that organizes data from the very first character, much like alphabetical pages in a book. This left-to-right sorting works efficiently for prefix searches and exact matches. However, when your code queries for a pattern at the end of a text string, that sorted order provides no shortcut. Endings skip the index shortcut entirely.

## Why the query planner falls back to sequential scans

The query planner is the internal system responsible for picking execution strategies. When it encounters a query that cannot use the sorted index structure, it abandons the index. Instead, the database runs a full table scan, reading every row from disk and inspecting ten million rows one by one. The exact same bottleneck happens when you wrap an indexed column inside a SQL function during your search, because transforming the column value destroys the pre-calculated sort order.

## Practical implications for production

When was the last time a slow production search in your application turned out to be a sneaky leading wildcard filter? Checking your queries for leading wildcards and function-wrapped columns helps prevent these expensive sequential scans.
