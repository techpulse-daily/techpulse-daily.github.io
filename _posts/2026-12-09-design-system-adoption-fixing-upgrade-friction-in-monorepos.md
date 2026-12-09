---
layout: post
title: "Design System Adoption: Fixing Upgrade Friction in Monorepos"
description: "Learn how to drive design system adoption in large frontend monorepos by treating upgrades like compiler migrations with AST linters and codemods."
date: 2026-12-09
categories: [news]
---

Picture a frontend monorepo two years after the platform team rolled out the design system.

The first version had full buy-in. Then version three tweaked button margins and broke layout grids across twenty apps. Engineers quietly pinned the dependency and moved on.

When product teams needed new styling fast, they didn't upgrade the library. They pulled in Tailwind alongside MUI to patch around outdated primitives. Soon, two CSS runtimes fight over specificity in the same bundle, and bundle sizes inflate with dead component trees.

Adoption stalls on upgrade friction, not Figma coverage. If a design token depends on code review to catch raw hex values, raw hex values will slip through. If a major version bumps an API without a codemod to rewrite consumer call sites, teams fork or stall.

The real fix is treating design systems like compiler migrations: enforce tokens with AST lint rules, schedule deprecation calendars, and refuse to ship breaking API changes unless paired with an automated codemod. It keeps the codebase unified, but it means the design team writes more migration scripts than components.

How many major versions of your core UI library are running concurrently in production right now?
