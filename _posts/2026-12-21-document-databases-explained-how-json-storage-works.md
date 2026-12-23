---
layout: post
title: "Document Databases Explained: How JSON Storage Works"
description: "Learn how document databases store complete records as self-contained JSON objects, eliminating expensive table joins and optimizing read performance."
date: 2026-12-21
categories: [evergreen]
---

You slip the whole receipt into one envelope instead of scattering it across six drawers.

## The Document Database Model

That is a document database, which stores a complete record in a single, flexible document, like that envelope. Each document is self-contained JSON. This is a readable text format that can hold arrays, nested objects, and values, letting you nest a list of purchased items inside the same receipt.

Because all related fields travel together, fetching a single receipt needs only one read operation. This eliminates costly joins, which are multiple lookups across tables.

## Where the Analogy Breaks Down

If you frequently need only the price or date, the whole document still loads, wasting bandwidth and memory. Think of the last time you retrieved a tiny piece of data—did you pull an entire envelope to get it?

## Scaling and Performance

Document databases shard data, meaning they split large collections across many servers. Because of this, adding more receipts barely slows reads.
