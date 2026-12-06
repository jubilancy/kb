---
title: "bearblog info"
description: "Sections: Bear Blog Information, Embedding Blog Post Lists, Syntax, Optional Filters and Parameters, 1. tag: Filters posts by specific tags. (and 44 more). 10 links."
info: "Use when you want to scan the owner's saved items on this subject."
category: "list"
tags: ["static-sites", "list", "astro", "quartz", "web-and-dev"]
concepts: ["bearblog info", "Bear Blog Information", "Embedding Blog Post Lists", "Syntax", "Optional Filters and Parameters", "1. `tag`: Filters posts by specific tags.", "Posts with tag \"news\" and \"opinion\"", "2. `limit`: Limits the number of posts to display."]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["quartz/kb/research/bearblog-info.md (lines 6-515)"]
aliases: ["bearblog-info"]
related: ["[[astro-quartz-and-static-sites]]"]
word-count: 1738
draft: false
---

<!-- source: quartz/kb/research/bearblog-info.md (lines 6-515) -->

Here is your original content reformatted in clean, well-structured
Markdown for use on your Bear Blog site. All content is preserved and
organized for clarity:

---

## Bear Blog Information

### Embedding Blog Post Lists

The blog post embed allows you to inject a list of blog posts into
your content dynamically. This can be done in any content on your blog
including posts, the homepage, and footer. This feature supports various
filters and settings to customize the output.

### Syntax

The base syntax for embedding posts is:

```
text{{ posts }}
```

Additional filters and parameters can be appended following a
separator `|`.

### Optional Filters and Parameters

### 1. `tag`: Filters posts by specific tags.

```
text## Posts with tag "news"
{{ posts|tag:news }}

## Posts with tag "news" and "opinion"
{{ posts|tag:news,opinion }}
```

### 2. `limit`: Limits the number of posts to display.

```
text## Check out my last 5 posts
{{ posts|limit:5 }}
```

### 3. `order`: Orders the posts by publication date. Posts are descending by default.

```
text## Ordered ascending
{{ posts|order:asc }}

## Or descending
{{ posts|order:desc }}
```

### 4. `description`: Controls the visibility of the `meta_description` of the post.

```
text## Show excerpt
{{ posts|description:True }}
```

*Note: Additional CSS work will be required to format the blog
list with descriptions correctly. The embedded posts have a classname of
`embed`.*

### 5. `content`: Controls the visibility of the full content of the post.

```
text## Show full post content
{{ posts|limit:3|content:True }}
```

*Note: Content can only be active on pages and the homepage (not
posts). Additional CSS work will be required to format the blog list
with descriptions. The embedded posts have a classname of
`embed`.*

### 6. `image`: Controls the visibility of the `meta_image` of the post.

```
text## Show image
{{ posts|limit:3|image:True }}
```

*Note: Additional CSS work will be required to format the blog
list with images correctly. The embedded posts have a classname of
`embed`.*

---

Using `description`, `image`, or
`content` filters is recommended for people comfortable with
CSS. This CSS will do 90% of the work in styling the content; the rest
is up to you:

```
cssul.embedded.blog-posts li {
  display: flex;
  flex-flow: row wrap;
}
```

**Patterns can be combined in any order:**

```
text{{ posts|tag:"tagname"|limit:5|order:asc|description:True }}
```

**Spaces around filter delimiters are optional:**

```
text{{ posts|limit:5 }}
{{ posts | limit:5 }}
```

---

### Example on this site:

```
text### Most recent posts
{{ posts|limit:5 }}
```

---

### Using the Post Template

If each of your blog posts is similar, it may be worth setting up the
structure in your post template (found in the posts section of your
dashboard). Removing boilerplate content and setting your own parameters
will allow you to move posts over more efficiently.

---

### Neat Bear Features

[List of neat
Bear features you may not know about.](https://docs.bearblog.dev/neat-bear-features/)

---

### Dashboard Styling

You can modify the look of your dashboard in “Customize dashboard” in
your account section. For example, adding the following CSS:

```
cssbody { max-width: 1024px; }
button { padding: 10px 15px; background-color: #eceff4; border-radius: 10px; border: 0; }
```

will style your dashboard accordingly.

---

### Embedded Post Lists

You can add filtered post lists to any content on your blog. Details
here: [Embedding
blog post lists](https://docs.bearblog.dev/embedding-blog-post-lists/).  
Example:

```
textLast 3 posts {{ posts|limit:3 }}
```

---

### Helpful Links

- Roadmap: <https://docs.bearblog.dev/roadmap/>
- Not seeing your post?: <https://docs.bearblog.dev/not-seeing-your-post/>
- Code of Conduct: <https://docs.bearblog.dev/code-of-conduct/>

---

### Mathematical Notation

You can write LaTeX mathematical notation in any content field. More
details here: <https://docs.bearblog.dev/mathematical-notation/>.  
Example:

```
texEnergy conversion in the Sun: 4 \, \text{H} \rightarrow \text{He} + 2 \, \text{e}^+ + 2 \, \nu_e + \gamma
```

---

### Edit robots.txt

Edit your `robots.txt` file in *Settings > Advanced
settings*. Example to block ChatGPT from accessing your blog:

```
textUser-agent: GPTBot
Disallow: /
```

---

### Insert Blog and Post Attributes

The following attributes can be inserted dynamically in blog or post
content:

```
text{{ blog_title }} {{ blog_description }} {{ blog_link }} {{ blog_created_date }} {{ blog_last_modified }} ago {{ blog_last_posted }} ago

{{ post_title }} {{ post_description }} {{ post_link }} {{ post_published_date }} {{ post_last_modified }} ago
```

Example:

> This post ({{ post_title }}) was last edited {{ post_last_modified }}
> ago.

> This post (Neat Bear features) was last edited 1 year, 1 month
> ago.

---

### Existing Tag List

To make looking up tags easier, the ► Attributes section above the
post text area is populated with tags previously used on your
blog.  
Suggest more features here: <https://bear.nolt.io/>

---

### Navigation

The navigation section uses standard markdown for links.
Examples:

```
text[Home](/) [Blog](/blog/) [RSS](/feed/)
[Home](/) [Projects](/projects/)
[Home](/) [Example](https://example.com/)
[Home](/) [Example](tab:https://example.com)
[Subsection 2 link](#subsection-2)
```

---

### Important Links

- CSS tutorials: <https://www.w3schools.com/Css/>
- CSS inspiration: <https://www.cssbed.com/>
- Bear Blog styling: <https://docs.bearblog.dev/styling/>
- Bear markdown cheatsheet: <https://herman.bearblog.dev/markdown-cheatsheet/>
- Tag filter example: <https://eliana.bearblog.dev/blog/?q=TAGNAME>

---

### Notes

- To make a page a post, set `is_page FALSE`.
- List of recent posts with links (dates and titles) available for
  reference.

---

### Hosting Your CSS File Like a CDN

### Option 1: GitHub Pages

- Create a new repository.
- Upload your CSS file.
- Enable GitHub Pages on the repo.
- Copy the link to your CSS file from GitHub Pages.

### Option 2: Neocities

- Upload your CSS file to Neocities site.
- Copy the link from the file manager.

### Option 3: Other Services

- Use services like CodePen or JSFiddle (less recommended).

### Linking Your Hosted CSS

Add this in your HTML:

```
xml<link rel="stylesheet" href="https://your-hosting-service-url.net/path-to/your-style.css" />
```

Replace with your actual URL.  
Example GitHub Pages link:

```
xml<link rel="stylesheet" href="https://raw.githubusercontent.com/your-username/your-repo-name/master/your-style.css" />
```

---

### Summary

- Host CSS on GitHub Pages or Neocities.
- Copy the link.
- Use this link in your HTML to include the style.

Let me know if you need help preparing a CDN-style link!

---

This formatting keeps all your original content, links, code, and
examples intact while improving readability and structure for Bear Blog
use. Let me know if further adjustments or a specific style is
needed!Here is your content reformatted into clean, well-structured
Markdown for Bear Blog, preserving everything exactly while making it
easier to read and use:

---

## Bear Blog Documentation and Features

### Embedding Blog Post Lists

You can dynamically inject a list of blog posts into any content on
your blog including posts, the homepage, and footer. This feature
supports various filters and settings you can use to customize the
output.

### Syntax

```
text{{ posts }}
```

### Optional Filters

Additional filters can be appended using the pipe (`|`)
separator.

1. **tag** — Filter posts by tags:

   ```
   text{{ posts|tag:news }}
   {{ posts|tag:news,opinion }}
   ```
2. **limit** — Limit number of posts displayed:

   ```
   text{{ posts|limit:5 }}
   ```
3. **order** — Order posts by publication date
   (descending by default):

   ```
   text{{ posts|order:asc }}
   {{ posts|order:desc }}
   ```
4. **description** — Show post
   `meta_description` excerpt:

   ```
   text{{ posts|description:True }}
   ```

   *Requires CSS for proper formatting. Embedded posts have class
   `embed`.*
5. **content** — Show full content (only on
   pages/home):

   ```
   text{{ posts|limit:3|content:True }}
   ```

   *Requires CSS, and only works on pages/home.*
6. **image** — Show post `meta_image`:

   ```
   text{{ posts|limit:3|image:True }}
   ```

   *Requires CSS for styling.*

Filters can be combined in any order:

```
text{{ posts|tag:"tagname"|limit:5|order:asc|description:True }}
```

Spaces around delimiters are optional:

```
text{{ posts|limit:5 }}
{{ posts | limit:5 }}
```

### CSS Helper for Styling

```
cssul.embedded.blog-posts li {
  display: flex;
  flex-flow: row wrap;
}
```

### Example Usage

```
text### Most recent posts
{{ posts|limit:5 }}
```

---

### Using the Post Template

If your blog posts follow a similar structure, configure your post
template in the dashboard’s posts section. Removing boilerplate and
adding parameters streamlines post creation.

---

### Neat Bear Features

Discover lesser-known Bear features [here](https://docs.bearblog.dev/neat-bear-features/).

---

### Dashboard Styling Example

Customize your dashboard with CSS in the account’s “Customize
dashboard” section:

```
cssbody { max-width: 1024px; }
button {
  padding: 10px 15px;
  background-color: #eceff4;
  border-radius: 10px;
  border: 0;
}
```

---

### Navigation Links Examples

Standard markdown is used for navigation:

```
text[Home](/) [Blog](/blog/) [RSS](/feed/)
[Home](/) [Projects](/projects/)
[Home](/) [Example](https://example.com/)
[Home](/) [Example](tab:https://example.com)
[Subsection 2 link](#subsection-2)
```

---

### Mathematical Notation via LaTeX

Write LaTeX in any content field. Example:

```
tex4 \, \text{H} \rightarrow \text{He} + 2 \, \text{e}^+ + 2 \, \nu_e + \gamma
```

More info: [Mathematical
Notation](https://docs.bearblog.dev/mathematical-notation/).

---

### Edit robots.txt

Edit in *Settings > Advanced settings*. To block
ChatGPT:

```
textUser-agent: GPTBot
Disallow: /
```

---

### Insert Blog and Post Attributes

Use these attributes dynamically in content:

```
text{{ blog_title }} {{ blog_description }} {{ blog_link }} {{ blog_created_date }}
{{ blog_last_modified }} ago {{ blog_last_posted }} ago

{{ post_title }} {{ post_description }} {{ post_link }}
{{ post_published_date }} {{ post_last_modified }} ago
```

Example:

> This post ({{ post_title }}) was last edited {{ post_last_modified }}
> ago.

---

### Existing Tag List

The attributes section above the post editor populates with
previously used tags for easy selection.  
Suggest new features at <https://bear.nolt.io/>.

---

### Important Links

- [Embedding
  blog post lists](https://docs.bearblog.dev/embedding-blog-post-lists/)
- [Neat Bear
  features](https://docs.bearblog.dev/neat-bear-features/)
- [Bear Blog
  styling](https://docs.bearblog.dev/styling/)
- [Markdown
  cheatsheet](https://herman.bearblog.dev/markdown-cheatsheet/)
- [CSS tutorial](https://www.w3schools.com/Css/)
- [CSS inspiration](https://www.cssbed.com/)

---

### Hosting Your CSS File as a CDN

### Option 1: GitHub Pages

- Create a repo and upload CSS file.
- Enable GitHub Pages.
- Use raw link from GitHub Pages.

Example link in HTML:

```
xml<link rel="stylesheet" href="https://raw.githubusercontent.com/your-username/your-repo-name/master/your-style.css" />
```

### Option 2: Neocities

- Upload CSS on Neocities.
- Use the provided file URL.

### Option 3: Other Services

- CodePen, JSFiddle, etc. (less preferred).

---

Let me know if you want me to help prepare CDN links or additional
formatting!

1. <https://docs.bearblog.dev/embedding-blog-post-lists/>

## links — bear blog info

1. <https://bear.nolt.io/>
2. <https://bearblog.dev/>
3. <https://bearblog.dev/eliana/dashboard/posts/wZkGzuWFIKZPuLqAPMgN/>
4. <https://bearblog.dev/eliana/dashboard/posts/jSFfJCLYEmpdcyXNZKsH/>
5. <https://bearblog.dev/eliana/dashboard/posts/bGPBviSfJsrIVcwxpvID/>
6. <https://bearblog.dev/eliana/dashboard/posts/nHakHwidaJzHsqzKBrEK/>
7. <https://bearblog.dev/eliana/dashboard/posts/jFTXMPCaxvsAyQbRrRAD/>
8. <https://bearblog.dev/eliana/dashboard/posts/yzvyauDQzqEroJHmHDUW/>
9. <https://bearblog.dev/eliana/dashboard/posts/nqhdUYocvQVbIZkvMXyC/>
10. <https://bearblog.dev/eliana/dashboard/posts/FMjoRCuomFELPejAeZJv/>
11. <https://bearblog.dev/eliana/dashboard/posts/ZMdvnvoUdtsRsnmQMvkM/>
12. <https://bearblog.dev/eliana/dashboard/posts/mnDtTsecrtFLBxKGnnkq/>
13. <https://bearblog.dev/eliana/dashboard/posts/qUELNgESHmBRHWAnkXHI/>
14. <https://bearblog.dev/eliana/dashboard/posts/BWGYfSMVSbLQzqTmCgyk/>
15. <https://bearblog.dev/eliana/dashboard/posts/vQZUmPdDhMUwYfkhBVeI/>
16. <https://bearblog.dev/eliana/dashboard/posts/pqmcRQTBVbMNUQscxcjy/>
17. <https://bearblog.dev/eliana/dashboard/posts/kkQYYkaeMSpuLkMHzdpN/>
18. <https://bearblog.dev/eliana/dashboard/posts/BMfKGLAktTvpWRYuYfNP/>
19. <https://bearblog.dev/eliana/dashboard/posts/kGrzqBcumGBWhPCTYBwM/>
20. <https://bearblog.dev/eliana/dashboard/posts/HmxvqnkuRGpGioYvkosY/>
21. <https://bearblog.dev/eliana/dashboard/posts/vJfwDrxAdtwZEGVtoXRP/>
22. <https://bearblog.dev/eliana/dashboard/posts/egDSsRnbtBWZySLPIxPp/>
23. <https://bearblog.dev/eliana/dashboard/posts/WimqDqomuPCFXyqPgPee/>
24. <https://docs.bearblog.dev/embedding-blog-post-lists/>
25. <https://docs.bearblog.dev/>
26. <https://docs.bearblog.dev/neat-bear-features/>
27. <https://docs.bearblog.dev/embedding-blog-post-lists/>.
28. <https://docs.bearblog.dev/roadmap/>
29. <https://docs.bearblog.dev/not-seeing-your-post/>
30. <https://docs.bearblog.dev/code-of-conduct/>
31. <https://docs.bearblog.dev/mathematical-notation/>.
32. <https://docs.bearblog.dev/styling/>
33. <https://eliana.bearblog.dev/p/footer/>
34. <https://eliana.bearblog.dev/blog/?q=TAGNAME>
35. <https://example.com/>
36. <https://herman.bearblog.dev/markdown-cheatsheet>
37. <https://herman.bearblog.dev/>
38. <https://herman.bearblog.dev/blog/>
39. <https://herman.bearblog.dev/feed/>
40. <https://herman.bearblog.dev/projects/>
41. <https://herman.bearblog.dev/markdown-cheatsheet/>
42. <https://raw.githubusercontent.com/your-username/your-repo-name/master/your-style.css>”
43. <https://www.cssbed.com/>
44. <https://www.w3schools.com/Css/>
45. <https://your-hosting-service-url.net/path-to/your-style.css>”
46. <https://your-hosting-service-url.net/path-to/your-style.css>
