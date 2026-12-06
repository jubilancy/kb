---
title: "Short notes: Obsidian and knowledge management"
description: "Sections: zotero, links, Settings, citations and bibliography in obsidian, gemini response, TL;DR: Citations and Bibliography in Obsidian (and 14 more). 183 links."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["note-taking", "reference", "notes", "obsidian", "knowledge"]
concepts: ["zotero", "citations and bibliography in obsidian", "embed web pages", "publish", "media", "uses", "themes", "note taking apps"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/guides/Knowledge-Management/zotero.md (lines 6-76)", "llm-raw-1/guides/citations-and-bibliography-in-obsidian.md (lines 1-38)", "llm-raw-1/obsidian/howto/embed-web-pages.md (lines 7-60)", "llm-raw-1/obsidian/howto/publish.md (lines 6-35)", "llm-raw-1/obsidian/plugins/media.md (lines 4-68)", "llm-raw-1/obsidian/plugins/uses.md (lines 4-46)", "llm-raw-1/obsidian/themes.md (lines 4-8)", "llm-raw-3/collections/archives-and-resources/note-taking-apps.md (lines 7-15)"]
aliases: []
related: []
word-count: 1336
draft: false
---

## zotero

<!-- source: llm-raw-1/guides/Knowledge-Management/zotero.md (lines 6-76) -->

```yaml
tags:
  - apps
  - guides
```

### links
- [Zotero Blog » Blog Archive » Zotero 8](https://www.zotero.org/blog/zotero-8/)
- [Zotero Connector - Chrome Web Store](https://chromewebstore.google.com/detail/zotero-connector/ekhagklcjbdpajgpjgmbionohlpdbjgc)
- [quick_start_guide Zotero Documentation](https://www.zotero.org/support/quick_start_guide#what_does_zotero_do)
- [Zotero as a Bookmark Manager - Zotero Forums](https://forums.zotero.org/discussion/3493/zotero-as-a-bookmark-manager)
- [Zotero Bookmarklet - Zotero Citation Management - The Chicago School Library at TCS Education System](https://library.thechicagoschool.edu/c.php?g=1381087&p=10213001)
- [Better Bookmarks - Chrome Web Store](https://chromewebstore.google.com/detail/better-bookmarks/plmolimnicaohiogipnphohnjccmoeph)
- [ii.com: My New Bookmarking Strategy featuring Zotero 7⁠🔖](https://www.ii.com/bookmarking-strategy/)
- [file_renaming Zotero Documentation](https://www.zotero.org/support/file_renaming)
- [Zotero | Your personal research assistant](https://www.zotero.org/openurl_resolvers)
- [dev:data_formats Zotero Documentation](https://www.zotero.org/support/dev/data_formats#tools)
- [Export Libraries - Zotero Guide - LibGuides at Oregon State University](https://guides.library.oregonstate.edu/c.php?g=359201&p=2426113)
- [Update the RSS - Zotero Forums](https://forums.zotero.org/discussion/113460/update-the-rss)
- [kb:importing_standardized_formats Zotero Documentation](https://www.zotero.org/support/kb/importing_standardized_formats)

[![Zotero](https://www.zotero.org/static/images/bs4theme/zotero-logo.1707326075.svg)](https://www.zotero.org/)

- [Web Library](https://www.zotero.org/mylibrary)
- [Groups](https://www.zotero.org/groups/)
- [Documentation](https://www.zotero.org/support/)
- [Forums](https://forums.zotero.org/discussions)
- [Get Involved](https://www.zotero.org/getinvolved)

[My Profile](https://www.zotero.org/etmr)

[Inbox](https://forums.zotero.org/messages/inbox)

[Settings](https://www.zotero.org/settings) [Log Out](https://www.zotero.org/user/logout)

- [Upgrade Storage](https://www.zotero.org/settings/storage?ref=usb)

1. [Home](https://www.zotero.org/)
2. [Settings](https://www.zotero.org/settings)
3. Privacy

### Settings

[Profile](https://www.zotero.org/settings/profile) [Email](https://www.zotero.org/settings/email) [Security](https://www.zotero.org/settings/security) [Privacy](https://www.zotero.org/settings/privacy) [Storage](https://www.zotero.org/settings/storage)

[Profile](https://www.zotero.org/settings/profile) [Email](https://www.zotero.org/settings/email) [Security](https://www.zotero.org/settings/security) [Privacy](https://www.zotero.org/settings/privacy) [Storage](https://www.zotero.org/settings/storage)

 Publish entire library

This will make all items in your library viewable by anyone visiting zotero.org. Your notes will not be viewable unless you select the option below.

 Publish notes

This will make all notes in your library viewable by anyone visiting zotero.org. Be very sure you want to do this.

 Hide from search engines

We will tell search engines not to index your zotero.org profile page.

- [Documentation](https://www.zotero.org/support/)
- [Forums](https://forums.zotero.org/)
- [Blog](https://www.zotero.org/blog/)
- [Privacy](https://www.zotero.org/support/privacy)
- [Terms of Service](https://www.zotero.org/support/terms/terms_of_service)
- [Get Involved](https://www.zotero.org/getinvolved/)
- [Developers](https://www.zotero.org/support/dev/start)
- [Jobs](https://www.zotero.org/jobs)
- [Follow us](https://fosstodon.org/@zotero/)

Zotero is a project of [Digital Scholar](http://digitalscholar.org/), a nonprofit organization dedicated to the development of software and services for researchers and cultural heritage institutions, and is developed by a [global community](https://www.zotero.org/support/credits_and_acknowledgments).

## citations and bibliography in obsidian

<!-- source: llm-raw-1/guides/citations-and-bibliography-in-obsidian.md (lines 1-38) -->

how to insert citations and bibliography into obsidian markdown documents

---

### gemini response

#### TL;DR: Citations and Bibliography in Obsidian

* **Primary Tool:** Use the [**Obsidian Citations**](https://github.com/hans/obsidian-citation-plugin) plugin (available in the Community Plugins browser).
* **Workflow:**
    * **BibTeX Database:** Maintain a `.bib` file (generated from [Zotero](https://www.zotero.org/) or [Better BibTeX](https://retorque.re/zotero-better-bibtex/)) containing your references.
    * **Configuration:** Point the Citations plugin to your `.bib` file in Obsidian settings.
    * **Insert Citation:** Use the hotkey (default `Ctrl/Cmd + Shift + E`) to search your database and insert a citation marker (e.g., `[@citekey]`) into your note.
    * **Bibliography Generation:** Add a `bibliography` section to the bottom of your note; it will automatically populate based on the markers in the document.

---

##### Step-by-Step Implementation

* **1. Setup Zotero:** Export your library as a `.bib` file. Using the [Better BibTeX](https://retorque.re/zotero-better-bibtex/) plugin is highly recommended to keep your citation keys stable and standardized.
* **2. Configure Plugin:** Open **Obsidian Settings > Citations**, select your library file, and define your citation template.
* **3. Linking:** When you trigger the citation command, it pulls directly from your Zotero data, allowing you to link directly to notes associated with specific papers.
* **4. Dynamic Bibliography:** For automated bibliography formatting that supports academic styles (APA, MLA, Chicago), integrate with the [**Pandoc**](https://pandoc.org/) plugin.

---

##### Alternative: Manual Approach
* If you prefer not to use a plugin, you can manually format citations in Markdown using standard [Pandoc-style citation syntax](https://pandoc.org/MANUAL.html#citations).
* Structure your bibliography manually at the end of the note under a `### Bibliography` heading using standard formatting guides.

---

Would you like the configuration steps for integrating the **Pandoc** plugin for automated academic formatting?

---

## embed web pages

<!-- source: llm-raw-1/obsidian/howto/embed-web-pages.md (lines 7-60) -->

```yaml
title: "embed web pages"
tags:
  - "clippings"
  - "copy"
```

```md
source: "https://help.obsidian.md/embed-web-pages#Embed%20a%20tweet"
author:
  - "[[Obsidian Help]]"
created: 2026-01-14
description:
  - "Embed web pages - Obsidian Help"
```

[Obsidian Help](https://help.obsidian.md/Home)

Learn how to use the [iframe](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe) HTML element to embed web pages in your notes.

To embed a web page, add the following in your note and replace the placeholder text with the URL of the web page you want to embed:

```html
<iframe src="INSERT YOUR URL HERE"></iframe>
```

Note

Some websites don't allow you to embed them. Instead, they may provide URLs that are meant for embedding them. If the website doesn't support embedding, try searching for the name of the website followed by "embed iframe". For example, "youtube embed iframe".

Tip

If you're using [Canvas](https://help.obsidian.md/plugins/canvas), you can embed a web page in a card. For more information, refer to [Canvas > Add cards from web pages](https://help.obsidian.md/plugins/canvas#Add%20cards%20from%20web%20pages).

### Embed a YouTube video

To embed a YouTube video, use the same Markdown syntax as [external images](https://help.obsidian.md/syntax#External%20images):

```md
![](https://www.youtube.com/watch?v=NnTvZWp5Q7o)
```

<iframe allow="fullscreen" frameborder="0" src="https://www.youtube-nocookie.com/embed/NnTvZWp5Q7o"></iframe>

### Embed a tweet

To embed a tweet, use the same Markdown syntax as [external images](https://help.obsidian.md/syntax#External%20images):

```md
![](https://twitter.com/obsdmd/status/1580548874246443010)
```

Embed web pages

Interactive graph

Embed a YouTube video

Embed a tweet

## publish

<!-- source: llm-raw-1/obsidian/howto/publish.md (lines 6-35) -->

```yaml
title: Obsidian Publish Alternatives for Developers and Power Users
description: Explore open-source Obsidian Publish alternatives for sharing notes, creating blogs, and generating static sites with GitHub repository integration and more features
tags: static-site-generator, markdown-notes, knowledge-base-software, note-sharing, github-pages, open-source-alternatives, blog-creation-tools, hosted-url-services, obsidian, obsidian-publish, static-site-generation, github-repository, knowledge-base, open-source, alternatives
```

**Share Note** publishes individual notes to a hosted URL. **JotBird** creates a blog from your vault. **Enveloppe** pushes notes to a GitHub repository for static site generation.

- [obsidian publish alternative - Google Search](https://www.google.com/search?q=obsidian+publish+alternative&sca_esv=5903d8ef968c9381&biw=1470&bih=923&sxsrf=APpeQnsF1koft-lZ7U_5MF21tW8cBRsJOw%3A1783698137815&ei=2RJRavSZMbWs5NoPkdvO6Q0&oq=Obsidian+Publish+al&gs_lp=Egxnd3Mtd2l6LXNlcnAiE09ic2lkaWFuIFB1Ymxpc2ggYWwqAggAMgUQABiABDIGEAAYFhgeMgYQABgWGB4yBhAAGBYYHjIGEAAYFhgeMgsQABiABBiKBRiGAzILEAAYgAQYigUYhgMyCxAAGIAEGIoFGIYDMgsQABiABBiKBRiGAzILEAAYgAQYigUYhgNI5ApQqQFY-gNwAXgBkAEAmAE4oAGLAaoBATO4AQHIAQD4AQGYAgSgApcBwgIKEAAYRxjWBBiwA8ICDRAAGIAEGIoFGEMYsAPCAg4QABjkAhjWBBiwA9gBAcICFxAuGNwGGLgGGNoGGNgCGMgDGLAD2AEBwgIKEAAYgAQYigUYQ5gDAIgGAZAGEboGBggBEAEYCZIHATSgB_ARsgcBM7gHkQHCBwUwLjMuMcgHCYAIAQ&sclient=gws-wiz-serp)  
- [markbase-obsidian/obsidian-markbase: Share your Obsidian notes online](https://github.com/markbase-obsidian/obsidian-markbase)  
- [KIT](https://publishkit.dev/)  
- [Open-Source Obsidian Publish Alternatives](https://www.ssp.sh/brain/open-source-obsidian-publish-alternatives/)  
- [Eleventy is a simpler static site generator](https://www.11ty.dev/)  
- [MkDocs](https://www.mkdocs.org/)  
- [2025 Obsidian Publish Alternatives Review : r/ObsidianMD](https://www.reddit.com/r/ObsidianMD/comments/1l02uxc/2025_obsidian_publish_alternatives_review/)  
- [Getting started](https://trip2g.com/en/user/getting_started)  
- [Tangent Notes](https://www.tangentnotes.com/)  
- [Deepnote: Collaborative analytics & data science notebook](https://deepnote.com/)  
- [AFFiNE — Open-Source Knowledge Base Software](https://affine.pro/)  
- [mindstone.tuancao.me](https://mindstone.tuancao.me/)  
- [mcndt/obsidian-quickshare: 📝 An Obsidian plugin for sharing encrypted Markdown notes on the web. Zero configuration required.](https://github.com/mcndt/obsidian-quickshare)

### Explore Publish sites by the Obsidian community

[![Marco Noris](https://obsidian.md/images/publish/marconoris.png)Marco Noris](https://lab.marconoris.com/)[![Emrah](https://obsidian.md/images/publish/emrah.png)Emrah](https://emrah.ca/)[![Stephan Lenvin](https://obsidian.md/images/publish/stephanlenvin-light.png)Stephan Lenvin](https://stephanlevin.blog/)[![Discrete Structures](https://obsidian.md/images/publish/compsci.png)Discrete Structures](https://publish.obsidian.md/discretecs)[![Arkadiusz Lenkiewicz](https://obsidian.md/images/publish/arkadiuszlenkiewicz.png)Arkadiusz Lenkiewicz](https://arkadiuszlenkiewicz.pl/)[![Mister Chad](https://obsidian.md/images/publish/chad.png)Mister Chad](https://mister-chad.com/)

---

## media

<!-- source: llm-raw-1/obsidian/plugins/media.md (lines 4-68) -->

### media

- [image window](https://www.obsidianstats.com/plugins/image-window)
- [obsidian paste image rename](https://www.obsidianstats.com/plugins/obsidian-paste-image-rename)
- [obsidian media db plugin](https://www.obsidianstats.com/plugins/obsidian-media-db-plugin)
- [obsidian image gallery](https://www.obsidianstats.com/plugins/obsidian-image-gallery)
- [obsidian douban plugin](https://www.obsidianstats.com/plugins/obsidian-douban-plugin)
- [copy document as html](https://www.obsidianstats.com/plugins/copy-document-as-html)
- [emo uploader](https://www.obsidianstats.com/plugins/emo-uploader)
- [obsidian image layouts](https://www.obsidianstats.com/plugins/obsidian-image-layouts)
- [obsidian local images plus](https://www.obsidianstats.com/plugins/obsidian-local-images-plus)
- [image captions](https://www.obsidianstats.com/plugins/image-captions)
- [awesome image](https://www.obsidianstats.com/plugins/awesome-image)
- [avatar](https://www.obsidianstats.com/plugins/avatar)
- [image ocr](https://www.obsidianstats.com/plugins/image-ocr)
- [lskypro auto upload](https://www.obsidianstats.com/plugins/lskypro-auto-upload)
- [cloudinary](https://www.obsidianstats.com/plugins/cloudinary)
- [image converter](https://www.obsidianstats.com/plugins/image-converter)
- [qiniu image uploader](https://www.obsidianstats.com/plugins/qiniu-image-uploader)
- [image2latex](https://www.obsidianstats.com/plugins/image2latex)
- [md image caption](https://www.obsidianstats.com/plugins/md-image-caption)
- [enhance youtube links](https://www.obsidianstats.com/plugins/enhance-youtube-links)
- [image helper](https://www.obsidianstats.com/plugins/image-helper)
- [image inline](https://www.obsidianstats.com/plugins/image-inline)
- [image_collector](https://www.obsidianstats.com/plugins/image_collector)
- [image magician](https://www.obsidianstats.com/plugins/image-magician)
- [display relative path img](https://www.obsidianstats.com/plugins/display-relative-path-img)
- [tiff viewer](https://www.obsidianstats.com/plugins/tiff-viewer)
- [yesterday](https://www.obsidianstats.com/plugins/yesterday)
- [image metadata](https://www.obsidianstats.com/plugins/image-metadata)
- [litegallery](https://www.obsidianstats.com/plugins/litegallery)
- [youtube downloader](https://www.obsidianstats.com/plugins/youtube-downloader)
- [fast image upload](https://www.obsidianstats.com/plugins/fast-image-upload)
- [media extended](https://www.obsidianstats.com/plugins/media-extended)
- [oz image plugin](https://www.obsidianstats.com/plugins/oz-image-plugin)
- [oz clear unused images](https://www.obsidianstats.com/plugins/oz-clear-unused-images)
- [obsidian image auto upload plugin](https://www.obsidianstats.com/plugins/obsidian-image-auto-upload-plugin)
- [copy url in preview](https://www.obsidianstats.com/plugins/copy-url-in-preview)
- [obsidian image toolkit](https://www.obsidianstats.com/plugins/obsidian-image-toolkit)
- [obsidian banners](https://www.obsidianstats.com/plugins/obsidian-banners)
- [obsidian local images](https://www.obsidianstats.com/plugins/obsidian-local-images)
- [obsidian cloudinary uploader](https://www.obsidianstats.com/plugins/obsidian-cloudinary-uploader)
- [mousewheel image zoom](https://www.obsidianstats.com/plugins/mousewheel-image-zoom)
- [enhanced image](https://www.obsidianstats.com/plugins/enhanced-image)
- [pexels banner](https://www.obsidianstats.com/plugins/pexels-banner)
- [find orphaned images](https://www.obsidianstats.com/plugins/find-orphaned-images)
- [local media embedder](https://www.obsidianstats.com/plugins/local-media-embedder)
- [downloadpdf](https://www.obsidianstats.com/plugins/downloadpdf)
- [pdf2img](https://www.obsidianstats.com/plugins/pdf2img)
- [arweave uploader](https://www.obsidianstats.com/plugins/arweave-uploader)
- [featured image](https://www.obsidianstats.com/plugins/featured-image)
- [image tools](https://www.obsidianstats.com/plugins/image-tools)
- [image uploader for note](https://www.obsidianstats.com/plugins/image-uploader-for-note)
- [local any files](https://www.obsidianstats.com/plugins/local-any-files)
- [media companion](https://www.obsidianstats.com/plugins/media-companion)
- [paste image into property](https://www.obsidianstats.com/plugins/paste-image-into-property)
- [waveform player](https://www.obsidianstats.com/plugins/waveform-player)
- [media slider](https://www.obsidianstats.com/plugins/media-slider)
- [image picker](https://www.obsidianstats.com/plugins/image-picker)
- [img2html](https://www.obsidianstats.com/plugins/img2html)
- [xiaohongshu importer](https://www.obsidianstats.com/plugins/xiaohongshu-importer)
- [card viewer](https://www.obsidianstats.com/plugins/card-viewer)
- [memories](https://www.obsidianstats.com/plugins/memories)

## uses

<!-- source: llm-raw-1/obsidian/plugins/uses.md (lines 4-46) -->

### Plugins

Document installed plugins, why I use them, important settings, and any setup quirks.

- [templater-obsidian](obsidian://show-plugin?id=templater-obsidian)
- [obsidian-local-images-plus](obsidian://show-plugin?id=obsidian-local-images-plus)
- [advanced-merger](obsidian://show-plugin?id=advanced-merger)
- [auto-embed](obsidian://show-plugin?id=auto-embed)
- [bulk-exporter](obsidian://show-plugin?id=bulk-exporter)
- [buttons](obsidian://show-plugin?id=buttons)
- [cmdr](obsidian://show-plugin?id=cmdr)
- [code-emitter](obsidian://show-plugin?id=code-emitter)
- [color-folders-files](obsidian://show-plugin?id=color-folders-files)
- [colorful-note-borders](obsidian://show-plugin?id=colorful-note-borders)
- [dataview](obsidian://show-plugin?id=dataview)
- [dynamic-outline](obsidian://show-plugin?id=dynamic-outline)
- [floating-toc](obsidian://show-plugin?id=floating-toc)
- [gistr](obsidian://show-plugin?id=gistr)
- [highlightr-plugin](obsidian://show-plugin?id=highlightr-plugin)
- [iconic](obsidian://show-plugin?id=iconic)
- [js-engine](obsidian://show-plugin?id=js-engine)
- [media-extended](obsidian://show-plugin?id=media-extended)
- [merge-notes](obsidian://show-plugin?id=merge-notes)
- [metadata-menu](obsidian://show-plugin?id=metadata-menu)
- [multi-properties](obsidian://show-plugin?id=multi-properties)
- [multi-tag](obsidian://show-plugin?id=multi-tag)
- [obsidian-auto-link-title](obsidian://show-plugin?id=obsidian-auto-link-title)
- [obsidian-file-color](obsidian://show-plugin?id=obsidian-file-color)
- [obsidian-icon-folder](obsidian://show-plugin?id=obsidian-icon-folder)
- [obsidian-importer](obsidian://show-plugin?id=obsidian-importer)
- [obsidian-link-embed](obsidian://show-plugin?id=obsidian-link-embed)
- [obsidian-media-db-plugin](obsidian://show-plugin?id=obsidian-media-db-plugin)
- [obsidian-regex-replace](obsidian://show-plugin?id=obsidian-regex-replace)
- [obsidian-style-settings](obsidian://show-plugin?id=obsidian-style-settings)
- [obsidian-wakatime](obsidian://show-plugin?id=obsidian-wakatime)
- [open-gate](obsidian://show-plugin?id=open-gate)
- [oz-image-plugin](obsidian://show-plugin?id=oz-image-plugin)
- [shiki-highlighter](obsidian://show-plugin?id=shiki-highlighter)
- [style-importer](obsidian://show-plugin?id=style-importer)
- [tag-wrangler](obsidian://show-plugin?id=tag-wrangler)
- [x-bookmarks-sync](obsidian://show-plugin?id=x-bookmarks-sync)

## themes

<!-- source: llm-raw-1/obsidian/themes.md (lines 4-8) -->

### Themes

Document theme choices, CSS snippets, appearance preferences, and theme-specific notes.

## note taking apps

<!-- source: llm-raw-3/collections/archives-and-resources/note-taking-apps.md (lines 7-15) -->

```yaml
title: note taking apps
tags:
  - lists
  - archives-and-resources
```

- Obsidian
- Joplin
- Octarine
- Zettlr
- Zim Wiki
- NotePlan
- Notable
- SimpleNote
