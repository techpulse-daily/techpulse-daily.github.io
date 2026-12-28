---
layout: post
title: "Why Full Table Scans Happen Even with an Index"
description: "Learn why databases perform full table scans despite having an index when queries use leading wildcards or wrap columns in SQL functions."
date: 2026-12-24
categories: [evergreen]
---

A phone book is useless when you need to find every name ending in son. This is why databases run a full table scan, reading every row from disk, even when a fast index exists.

## How Indexes Organize Data

An index is a pre-sorted lookup copy of your table that organizes data from the very first character, much like alphabetical pages in a book. When your code queries for a pattern at the end of a text string, that sorted order provides no shortcut. Because the index is sorted from left to right, endings skip the index shortcut completely.

## The Query Planner and SQL Functions

The query planner, which is the internal system picking execution strategies, abandons the index and inspects ten million rows one by one when faced with this pattern. The exact same bottleneck happens when you wrap an indexed column inside a SQL function during your search, because modifying the column data prevents the database from using the pre-sorted index structure.

## Practical Implications

When was the last time a slow production search in your application turned out to be a sneaky leading wildcard filter? Scanning ten million rows sequentially will always degrade performance. Checking your queries for leading wildcards and function-wrapped columns is a necessary step in maintaining predictable database response times.
