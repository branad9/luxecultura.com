---
layout: page
title: Search
subtitle: "Find an essay, a topic or a page."
description: "Search every essay and page on Luxe Cultura."
permalink: /search/
sitemap: false
---

<div class="search-page">
  <form class="search-page-form" action="{{ '/search/' | relative_url }}" method="get" role="search">
    <label class="sr-only" for="search-input">Search Luxe Cultura</label>
    <input type="search" id="search-input" name="q" placeholder="Search essays, topics and pages…" autocomplete="off">
    <button type="submit">Search</button>
  </form>

  <p id="search-status" class="search-status" role="status" aria-live="polite">Type a word or phrase to search the site.</p>
  <ul id="search-results" class="search-results"></ul>

  <noscript>
    <p>Search needs JavaScript. You can browse the <a href="{{ '/blog/' | relative_url }}">journal</a> or start with <a href="{{ '/style/' | relative_url }}">Style</a>.</p>
  </noscript>
</div>
