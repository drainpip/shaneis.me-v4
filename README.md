# shaneis.me

Personal blog by Shane Duff. Mostly writing about engineering management and leadership, occasionally about other things.

Live at **https://shaneis.me**

## Stack

- [Astro](https://astro.build) v7 (static site generation)
- Markdown blog posts with file-based routing
- Shiki syntax highlighting (github-light / github-dark)
- [astro-ai-robots-txt](https://github.com/nicholasrobinson/astro-ai-robots-txt) for blocking AI crawlers
- RSS feed at `/rss.xml`
- Auto-generated sitemap

## Project structure

```
src/
  components/
    FormattedDate.astro   Date formatting (US locale, UTC)
    Footer.astro          Site footer
    Header.astro          Site title with blinking cursor
    PostBox.astro         Card-style post link
    PostList.astro        List of PostBox components
  content.config.ts       Content collection schema (Zod)
  layouts/
    BaseLayout.astro      HTML document skeleton, meta tags
    PostLayout.astro      Post page with nav and tag links
  pages/
    index.astro           Homepage: latest posts, tag index, about
    404.astro             Custom 404
    rss.xml.js            RSS feed generation
    blog/[tag].astro      Dynamic tag pages
    *.md                  Blog posts (file name = URL slug)
  styles/
    global.css            Site-wide styles, dark mode, code blocks
public/
  favicon.png
```

## Development

```sh
npm install       # install dependencies
npm run dev       # start dev server at localhost:4321
npm run build     # build to ./dist/
npm run preview   # preview the built site locally
```
