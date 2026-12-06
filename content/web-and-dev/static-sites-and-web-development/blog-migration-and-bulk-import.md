---
title: "blog migration and bulk import"
description: "Here are the main free options. 12 links."
info: "Use when you want to scan the owner's saved items on this subject."
category: "list"
tags: ["static-sites", "list", "astro", "quartz", "note", "web-and-dev"]
concepts: ["blog migration and bulk import", "Blog Migration & Bulk Import"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/note/web/blog-migration-and-bulk-import.md (lines 6-34)"]
aliases: ["note/web/blog-migration-and-bulk-import"]
related: ["[[astro-quartz-and-static-sites]]", "[[supported-tlds]]"]
word-count: 309
draft: false
---

<!-- source: llm-raw-1/note/web/blog-migration-and-bulk-import.md (lines 6-34) -->

```yaml
title: Blog Migration & Bulk Import
description: Learn how to efficiently migrate your blog and perform bulk imports with our expert guide, covering the best tools and techniques for a seamless transition and minimal do
tags: ["wordpress", "migrationcms", "migrationcontent", "transferdatabase", "migrationbulk", "import", "toolswebsite", "migration", "servicestechnical", "seoweb", "development", "tutorials"]
```

## Blog Migration & Bulk Import
Here are the main free options:

**RSS/Feed Import Tools**

- [Zapier](https://zapier.com/) — Free tier lets you connect RSS feeds to various platforms; limited actions/month but workable for testing
- [IFTTT](https://ifttt.com/) — Simpler RSS-to-destination workflows, free tier available
- [Feedly](https://feedly.com/) — Primarily an RSS reader, but some platforms integrate with it for content ingestion
- [RSS.app](https://rss.app/) — Free RSS feed generator and converter; can turn other formats into RSS

**Blog Migration & Bulk Import**

- [Migration plugins by platform](https://wordpress.org/plugins/search/import/) — If targeting WordPress, there are free importers for Blogger, Medium, Ghost, etc.
- [BlogML](https://www.blogml.org/) — Open standard for blog data exchange; some platforms support it natively
- [Ghost's built-in importers](https://ghost.org/help/import/) — Free if you're migrating _to_ Ghost (supports WordPress XML, Medium export, Substack, etc.)
- [Substack's importer](https://support.substack.com/hc/en-us/articles/360037466012-Importing-a-blog) — If you're moving _from_ Substack
- [Medium's export](https://help.medium.com/hc/en-us/articles/209172026-Download-your-information) — Export your own Medium posts as ZIP

**DIY/Scriptable Approaches** (if you're comfortable with code)

- [Pandoc](https://pandoc.org/) — Free Swiss Army knife for converting between formats (Markdown ↔ HTML, WordPress XML, etc.)
- [python-wordpress-xmlrpc](https://github.com/maxcutler/python-wordpress-xmlrpc) — Python library for bulk WordPress imports
- [newspaper3k](https://newspaper.readthedocs.io/) — You've used this before for scraping; useful for extracting content from existing blog HTML

**The catch**: Most free tools assume you're importing _to_ their platform or a major one (WordPress, Ghost, Substack). If you're targeting something niche or custom, you'll likely need to script it yourself or ask the platform directly if they have CSV/JSON bulk import.

What's your target platform? That'll narrow down which tool actually applies.
