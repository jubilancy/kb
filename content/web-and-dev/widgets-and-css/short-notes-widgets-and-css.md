---
title: "Short notes: widgets and CSS"
description: "Sections: highlighter html mark element, TL;DR Summary, HTML Snippets, Implementation Notes, jsdeliver (and 7 more). 24 links."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["widgets", "reference", "notes", "web-and-dev"]
concepts: ["highlighter html mark element", "jsdeliver", "widgets"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/guides/CSS-Frontend/highlighter-html-mark-element.md (lines 1-114)", "llm-raw-1/guides/jsdeliver.md (lines 1-52)", "llm-raw-1/site/widgets copy.md (lines 1-74)"]
aliases: []
related: []
word-count: 713
draft: false
---

## highlighter html mark element

<!-- source: llm-raw-1/guides/CSS-Frontend/highlighter-html-mark-element.md (lines 1-114) -->

```html
mark {
  background: linear-gradient(to bottom, transparent 50%, #fde047 50%);
  border-radius: 4px;
  padding: 0 4px;
}
<p>You can use the <mark>mark tag</mark> to highlight text.</p>

<small><i><red>”text”</red></i></small>
<mark>hi</mark>

<mark style="background: #FACFBBA6;">hi</mark>

```

```md

# ==test
## ==test
### ==test
#### ==test
##### ==test
###### ==test
```

### TL;DR Summary

* The `<mark>` element represents text which is marked or highlighted for reference or notation purposes.
* Below are snippets covering standard usage, semantic styling, and dynamic CSS implementation.

---

### HTML Snippets

* **Standard Usage (Default Browser Styling):**
```html
<p>This is a standard <mark>highlighted</mark> piece of text.</p>

```

* **Custom Color (CSS-Injected):**
```html
<style>
  .custom-mark {
    background-color: #ffeb3b; /* Custom yellow */
    color: #000;
    padding: 0 4px;
  }
</style>
<p>Using a <mark class="custom-mark">styled highlight</mark> for better visibility.</p>

```

* **Rounded/Border Radius Highlight:**
```html
<style>
  .rounded-mark {
    background-color: rgba(255, 152, 0, 0.3);
    border-radius: 5px;
    padding: 2px 5px;
  }
</style>
<p>Highlighting with <mark class="rounded-mark">rounded corners</mark> for a modern look.</p>

```

* **Gradient Highlight:**
```html
<style>
  .gradient-mark {
    background: linear-gradient(to right, #ff9a9e, #fad0c4);
    padding: 0 4px;
  }
</style>
<p>Adding a <mark class="gradient-mark">gradient effect</mark> to your text.</p>

```

* **Highlight with Underline/Emphasis:**
```html
<style>
  .underline-mark {
    background-color: #c8e6c9;
    text-decoration: underline wavy #4caf50;
    padding: 0 2px;
  }
</style>
<p>A <mark class="underline-mark">styled underline highlight</mark> for emphasis.</p>

```

---

### Implementation Notes

* **Accessibility:** Screen readers often announce the content of a `<mark>` element as "highlighted." Use it only for highlighting relevant content, not for stylistic emphasis (use `<em>` or `<strong>` for that).
* **CSS Selectors:** You can target all marks on a site globally using the `mark` selector in your CSS file:
```css
mark {
  background-color: #f7f7f7;
  color: #333;
}

```

## jsdeliver

<!-- source: llm-raw-1/guides/jsdeliver.md (lines 1-52) -->

### can you explain the terminology for using something via jsdeliver as an alternate option to installing that "something" on your computer

When you use jsDelivr (or any CDN) instead of installing something locally, you're choosing between two different approaches to including libraries in your project.[^1][^2]

#### Key Terminology

**Local installation** means downloading and storing the library files on your own server or in your project directory (like when you `npm install` a package). **CDN (Content Delivery Network) hosting** means linking to library files hosted on an external server via a URL (like `https://cdn.jsdelivr.net/npm/package-name`).[^2][^5][^1]

#### How It Works

When you use a CDN link, your HTML references an external URL instead of a local file path. The library is fetched from the CDN's servers (often geographically distributed edge servers) when users visit your page. With local installation, the library files live alongside your other project files and are served from your own domain.[^5][^1][^2]

#### Trade-offs

**CDN advantages:**

```
- No installation or build process needed - just add a `<script>` or `<link>` tag[^6]
```

- Potential browser caching if users visited other sites using the same CDN resource[^2]
- jsDelivr specifically uses a multi-CDN approach with automatic failover across providers like Cloudflare and Fastly[^5]

**Local installation advantages:**

- Complete control over versions and availability[^1]
- No dependency on third-party server uptime[^4]
- Fewer network requests across different domains[^4]
- Works offline during development[^1]

Many developers use CDNs for quick prototyping and experimentation, then switch to local copies for production to reduce external dependencies.[^6]
<span style="display:none">[^3][^7][^8]</span>

<div align="center">⁂</div>

[^1]: https://stackoverflow.com/questions/42591235/is-it-better-to-use-cdn-for-js-and-similar-resources-vs-local

[^2]: https://www.reddit.com/r/learnjavascript/comments/mkh0tp/js_from_a_cdn_vs_local/

[^3]: https://processwire.com/talk/topic/17938-best-way-to-load-js-libraries-from-cdn-or-local/

[^4]: https://news.ycombinator.com/item?id=7428803

[^5]: https://blog.blazingcdn.com/en-us/jsdelivr-vs-unpkg-vs-cdnjs-best-free-cdn-for-open-source-projects

[^6]: https://dev.to/pvcodes/should-we-use-cdn-or-locally-download-libraies-db6

[^7]: https://meta.discourse.org/t/should-i-load-third-party-libraries-from-vendor-or-cdn/205357?tl=en

[^8]: https://community.latenode.com/t/cdn-vs-package-managers-why-do-developers-still-use-direct-links-for-bootstrap-jquery/36537

## widgets

<!-- source: llm-raw-1/site/widgets copy.md (lines 1-74) -->

﻿
### here is where i keep track of concerts I attend!

<iframe src="https://lastfmstats.com/user/funnyprettynice/charts" style="border: none;" width="50%" height="500"></iframe>

<div style="text-align: center;" class="setlistImage">[!\[Franz Ferdinand Setlist The Anthem, Washington, DC, USA 2023\](https://www.setlist.fm/widgets/setlist-image-v1?id=4ba6f78a)](https://www.setlist.fm/setlist/franz-ferdinand/2023/the-anthem-washington-dc-4ba6f78a.html)
<div></div></div>

<div style="text-align: center;" class="setlistImage">[!\[Bully Setlist The Anthem, Washington, DC, USA 2023\](https://www.setlist.fm/widgets/setlist-image-v1?id=5ba6f788)](https://www.setlist.fm/setlist/bully/2023/the-anthem-washington-dc-5ba6f788.html)
<div></div></div>[!\[\](https://lastfm-recently-played.vercel.app/api?user=funnyprettynice)](https://www.last.fm/user/funnyprettynice)

<section id="tab:resources">
  <h2>Resources</h2>
    - [MetaBrainz Community](https://community.metabrainz.org/)
    - [MusicBrainz](https://musicbrainz.org/)
    - [MusicBrainz Wiki](https://wiki.musicbrainz.org/Main_Page)
    - [MetaBrainz Blog](https://blog.metabrainz.org/)
    - [Picard (MusicBrainz Tagger)](https://picard.musicbrainz.org/)
    - [Setlist.fm (User: seraphic)](https://www.setlist.fm/user/seraphic)
    - [Last.fm (funnyprettynice)](http://last.fm/funnyprettynice)
    - [ListenBrainz](https://listenbrainz.org/)
    - [BookBrainz](https://bookbrainz.org/)
    - [AcoustID](https://acoustid.org/)
    - [Mainstream Ghan](https://mainstream.ghan.nl/)
</section>

[https://wakatime.com/@el](https://wakatime.com/@el)  
[https://wonderful.dev/user_el](https://wonderful.dev/user_el)  
[https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=el.bsky.to](https://public.api.bsky.app/xrpc/app.bsky.feed.getAuthorFeed?actor=el.bsky.to)

[![Peerlist](https://github-readme-badge.peerlist.io/api/eliana)](https://peerlist.io/eliana)  
[![Peerlist](https://peerlist-readme-badge.herokuapp.com/api/eliana?style=flat)](https://peerlist.io/eliana)  
[![eliana profile views](https://u8views.com/api/v1/github/profiles/219467706/views/day-week-month-total-count.svg)](https://u8views.com/github/jubilancy)  
[https://valerionarcisi.me/en/blog/how-i-display-my-latest-watched-movies-using-letterboxd-rss-feed/](https://valerionarcisi.me/en/blog/how-i-display-my-latest-watched-movies-using-letterboxd-rss-feed/)

--

reading stopped at [https://github.com/rzashakeri/beautify-github-profile#21--readme-typing-svg](https://github.com/rzashakeri/beautify-github-profile#21--readme-typing-svg)

[![spotify-github-profile](https://spotify-github-profile.kittinanx.com/api/view?uid=elianawashere&cover_image=true&theme=novatorem&show_offline=false&background_color=121212&interchange=false&profanity=false&bar_color=53b14f&bar_color_cover=true)](https://spotify-github-profile.kittinanx.com/api/view?uid=elianawashere&redirect=true)

[![spotify-github-profile](https://spotify-github-profile.kittinanx.com/api/view?uid=elianawashere&cover_image=true&theme=novatorem&show_offline=false&background_color=ffffff&interchange=false&profanity=false&bar_color=53b14f&bar_color_cover=true)](https://spotify-github-profile.kittinanx.com/api/view?uid=elianawashere&redirect=true)

[![spotify-github-profile](https://spotify-github-profile.kittinanx.com/api/view?uid=elianawashere&cover_image=true&theme=spotify-embed&show_offline=false&background_color=ffffff&interchange=false&profanity=false&bar_color=53b14f&bar_color_cover=true&mode=light)](https://spotify-github-profile.kittinanx.com/api/view?uid=elianawashere&redirect=true)

[https://stethoscope.js.org/docs/embed](https://stethoscope.js.org/docs/embed)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Kalnia+Glaze&weight=600&size=200&duration=997&pause=108&center=true&vCenter=true&multiline=true&width=800&height=800&lines=hi!;i'm;eliana)](https://git.io/typing-svg)

### 👋 hey, i'm ellie! [🐱‍💻](https://notes.glosse.me)

here's what i'm currently listening to!! (or just my latest track on last.fm!):

<a href="https://last.fm/user/funnyprettynice">
![](https://github-readme-lastfm.vercel.app/?username=funnyprettynice)</a>

[![Peerlist](https://github-readme-badge.peerlist.io/api/eliana)](https://peerlist.io/eliana)

![My scrobbles](https://lastfm-recently-played.vercel.app/api?user=funnyprettynice&count=10&width=600&loved=true&show_user=header&bg_color=000000)

![Alt text](https://spotify-recently-played-readme.vercel.app/api?user=elianawashere&count=10&width=600)  

<iframe src="https://www.piperswe.me/cgi-bin/tools/now-playing/eliana?iframe" width="800" height="825" style="border: 0;"></iframe>

<iframe src="https://www.piperswe.me/cgi-bin/tools/now-playing/<listenbrainz username>?iframe" width="800" height="125" style="border: 0;"></iframe>
