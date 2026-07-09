---
layout: ../layouts/PostLayout.astro
title: 'Cleaning Up Astro'
description: "Upgrading to Astro 7 and fixing all the things I got wrong the first time around: busted CSS, lazy types, redundant loops, and dead dependencies."
date: '2026-07-08'
tags: ['meta']
---

When I [moved this site to Astro](/astro-implementation-details) I said the cleaner codebase would be "helpful when I'll make some updates a year or more from now." That turned out to be about a year. I upgraded to Astro 7 and while I was in there I fixed a bunch of things I either got wrong the first time or just didn't think about.

### The upgrade

The upgrade itself was painless. `npx @astrojs/upgrade` handled the jump from v5 to v7 without any drama. The big change under the hood is that Astro 7 uses a Rust compiler instead of Go, and a new markdown processor called Satteri. None of that mattered for my simple setup: no remark plugins, no rehype plugins, nothing fancy. The build just worked.

What I fixed was more interesting than the upgrade itself.

### Dates should be dates

My content collection schema had `date: z.string()`, which meant every date was just a string floating around until something called `Date.parse()` on it at runtime. If I fat-fingered a date in frontmatter, I wouldn't know until I looked at the rendered page and saw "Invalid Date" staring back at me. Switching to `z.coerce.date()` means Zod validates dates at build time and hands back real `Date` objects:

```js
/* ./src/content.config.ts */

const blog = defineCollection({
    loader: glob({ pattern: '**/[^_]*.{md,mdx}', base: "./src/pages" }),
    schema: z.object({
      title: z.string(),
      date: z.coerce.date(),
      description: z.string(),
      tags: z.array(z.string())
    })
});
```

The sort comparisons got cleaner too: `b.data.date.valueOf() - a.data.date.valueOf()` instead of wrapping everything in `Date.parse()`.

### One loop, not two

In the [original post](/astro-implementation-details) I wrote about the tag counting code and said it was fine because it worked. It still bugged me. The `reduce` was already visiting every tag on every post to build the counts, and then I was doing a whole separate pass with `flatMap` and `Set` just to get the unique tag names. The `reduce` already knows the unique tags: they're its keys.

```js
/* ./src/pages/index.astro */

const tags = Object.entries(
  allPosts.reduce((acc, post) => {
    post.data.tags.forEach((tag) => {
      acc[tag] = (acc[tag] || 0) + 1;
    });
    return acc;
  }, {})
).sort(([a], [b]) => a.localeCompare(b));
```

`Object.entries` gives you `[tag, count]` pairs, so the template can destructure them directly instead of looking up counts from a separate object:

```jsx
tags.map(([tag, count]) => (
  <li>
    <a href={`/blog/${tag}`}>
      {tag} - {count} {count > 1 ? "posts" : "post"}
    </a>
  </li>
))
```

### Other small things

I had a CSS media query in `PostList.astro` that was missing the `and` keyword: `@media screen (prefers-color-scheme: dark)`. It looked right at a glance but the dark mode border color was never actually applying. Also fixed an `rgba(256, 256, 256, 0.8)` that should have been `255`. Browsers clamp it silently, so I never noticed.

I had `any` scattered everywhere despite running strict TypeScript. The content collection schema already defines all the types through Zod, so TypeScript can infer them. All the `: any` annotations were just me being lazy during the initial build. They're gone now.

Added `prefers-reduced-motion` support for the blinking cursor animation, `aria-label` attributes on the social link SVGs, and OpenGraph meta tags so links shared on social media actually show a preview instead of nothing.

### Keep it simple, keep it updated

This is the thing I appreciate most about Astro: it stays out of your way. A two major version jump, a new compiler, a new markdown processor... and my build just worked. No config migration, no rewriting templates, no chasing breaking changes through a dependency tree. That almost never happens with frontend tooling.

I'm looking forward to writing more soon. The site is in a good place, and more importantly I actually understand all of it again. That's really all you can ask for.
