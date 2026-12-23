---
layout: post
title: "LLM JSON Repair Ladder: Handling Broken Output in Python"
description: "Learn how to build a four-rung repair ladder in Python to reliably parse malformed JSON responses from production large language models."
date: 2026-12-22
categories: [news]
---

A single try/except block around json.loads() will not survive production LLM output.

Mine broke repeatedly until I built a four-rung repair ladder. Each step exists because of a distinct production failure:

1. Strip markdown fences first. Models love wrapping a valid payload in backticks and a language tag, which instantly chokes standard decoders.

2. Sanitize unescaped control characters. Prompting for clean text still yields literal newlines inside string values, requiring an escape pass before parsing.

3. Use raw_decode to peel trailing chatter. Models frequently append polite sign-offs or stray characters after what was already a complete JSON object.

4. Catch brace-less single-field responses. Under tight token limits or prompt drift, completions occasionally drop the outer curly braces entirely and emit bare key-value pairs.

What is the weirdest malformed response your parser has caught from an LLM in production?
