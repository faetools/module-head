---
title: My Post
author: Jane Doe
categories:
- cats
- dogs
- cake
tags: ["tag1", "tag2", "tag3"]
featuredMedia:
- puppy.jpg
---

This is a post!

The home page is [here](/).
<!--
This line used to be:
The home page is [here]({{< relref "/" >}}) or [here]({{< ref "/" >}}).
But this is not working anymore because we'd have a shortcode within a shortcode.
Instead, render-link just takes care of relative links.
-->

You can search many things on [duckduckgo](https://duckduckgo.com/).
