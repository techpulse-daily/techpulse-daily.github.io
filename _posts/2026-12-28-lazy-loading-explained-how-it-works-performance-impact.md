---
layout: post
title: "Lazy Loading Explained: How It Works & Performance Impact"
description: "Learn how lazy loading optimizes web performance by delaying asset downloads, reducing initial payload sizes, and preventing layout shifts."
date: 2026-12-28
categories: [evergreen]
---

Order first, bake later

A good kitchen never bakes your dessert the moment you sit down for dinner.

Websites do the exact same thing using lazy loading — delaying the download of heavy images or scripts until a user actually scrolls near them. Instead of fetching fifty high‑resolution photos on page load, your browser only downloads the three pictures visible on your screen. As you scroll down the page, the browser calculates your position and requests the next image right before it enters view.

### How lazy loading works

Lazy loading is essentially a demand‑driven fetch strategy. The page renders a minimal set of assets that are immediately required for the initial viewport. The browser monitors scroll events or intersection‑observer callbacks to determine when a new element is about to become visible. At that moment it issues a network request for the asset associated with that element—typically an image or a script chunk. By fetching only what you see, the initial payload is reduced dramatically. The result is a faster paint time, lower memory pressure, and less work for the network stack.

### When it can cause problems

If data arrives too late, content shifts abruptly while reading — creating visual instability that makes users misclick buttons. This phenomenon, sometimes called layout shift, is a direct consequence of late loads that change the size or position of surrounding elements. The user experiences a sudden jump in the page layout just as they are about to interact with a control. That jump can be confusing and may lead to erroneous clicks, especially on touch devices.

### Why it matters for mobile

By withholding unread assets, mobile websites save data for users who leave after reading just the top headline. Mobile connections often have limited bandwidth and higher latency, so avoiding unnecessary downloads improves perceived performance and reduces data costs for the user. The savings are immediate: only the assets required for the visible portion of the page are transferred, and everything else stays on the server until the user explicitly scrolls toward it.

### Real‑world symptom

Ever experienced an unexpected jump? Have you ever noticed a website's text suddenly jump downward right as you were about to tap a link? That is a classic sign of lazy loading gone wrong—assets arriving after the layout has been painted and causing a shift. The remedy is to reserve space for lazy‑loaded elements using width/height attributes or CSS aspect‑ratio, so the layout remains stable even before the actual resource is fetched.

In practice, implementing lazy loading involves a small amount of code, often a single line of HTML (`loading="lazy"`) for images or a lightweight JavaScript observer for custom elements. The trade‑off is modest: you gain faster initial loads and lower data usage at the cost of managing placeholder space and ensuring that critical assets are not delayed. For most engineering teams, the benefits outweigh the effort, especially on content‑heavy sites where users rarely scroll through the entire page.
