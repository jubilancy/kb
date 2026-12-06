---
title: "bear blog infotxt"
description: "TEMPLATE If each of your blog posts are similar, it may be worth setting."
info: "Use when you want the owner's saved reference notes on this subject."
category: "reference"
tags: ["static-sites", "reference", "astro", "quartz", "web-and-dev"]
concepts: ["bear blog infotxt", "Markup kept from the source (tags the Markdown converter drops)"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["quartz/kb/research/bear-blog-infotxt.md (lines 6-235)"]
aliases: ["bear-blog-infotxt"]
related: ["[[astro-quartz-and-static-sites]]", "[[bearblog-info]]"]
word-count: 1132
draft: false
---

<!-- source: quartz/kb/research/bear-blog-infotxt.md (lines 6-235) -->

bear blog info

BEAR BLOG INFO

https://docs.bearblog.dev/embedding-blog-post-lists/
[https://docs.bearblog.dev/embedding-blog-post-lists/]
[https://docs.bearblog.dev/embedding-blog-post-lists/
[https://docs.bearblog.dev/embedding-blog-post-lists/]] USING THE POST
TEMPLATE If each of your blog posts are similar, it may be worth setting
up the structure in your post template (found on the posts section of
your dashboard). Removing the boilerplate content and setting your own
parameters will allow you to move posts over more efficiently. ʕ ꈍᴥꈍʔ
BEAR DOCS [https://docs.bearblog.dev/ [https://docs.bearblog.dev/]] Home
[https://docs.bearblog.dev/ [https://docs.bearblog.dev/]] NEAT BEAR
FEATURES https://docs.bearblog.dev/neat-bear-features/
[https://docs.bearblog.dev/neat-bear-features/]
[https://docs.bearblog.dev/neat-bear-features/
[https://docs.bearblog.dev/neat-bear-features/]] Listed below are a few
neat features of Bear that you probably don’t know about. DASHBOARD
STYLING You can now modify the way your dashboard looks in Customise
dashboard in your account section of your dashboard. For example, adding
the following CSS: body { max-width: 1024px; } button { padding: 10px
15px; background-color: #eceff4; border-radius: 10px; border: 0; } will
make your dashboard look like this:

---

EMBEDDED POST LISTS You can now add filtered post lists to any
content on your blog. This is covered in detail here
[https://docs.bearblog.dev/embedding-blog-post-lists/
[https://docs.bearblog.dev/embedding-blog-post-lists/]]. Last 3 posts {{
posts|limit:3 }} Last 3 posts * Roadmap
[https://docs.bearblog.dev/roadmap/
[https://docs.bearblog.dev/roadmap/]] * Not seeing your post?
[https://docs.bearblog.dev/not-seeing-your-post/
[https://docs.bearblog.dev/not-seeing-your-post/]] * Code of Conduct
[https://docs.bearblog.dev/code-of-conduct/
[https://docs.bearblog.dev/code-of-conduct/]]

---

MATHEMATICAL NOTATION You can now write mathematical notation in
LaTeX in any content field. This is covered in more detail here
[https://docs.bearblog.dev/mathematical-notation/
[https://docs.bearblog.dev/mathematical-notation/]]. Energy conversion
in the Sun 4 , + 2 , ^+ + 2 , _e + Energy conversion in the Sun
4H→He+2e++2νe+γ

---

EDIT ROBOTS.TXT You can now edit your robots.txt file in Settings
> Advanced settings. For example, you can block ChatGPT from
accessing your blog by adding: User-agent: GPTBot Disallow: /

---

INSERT BLOG AND POST ATTRIBUTES The following attributes can be
inserted in any blog or post content: {{ blog_title }} {{
blog_description }} {{ blog_link }} {{
https://eliana.bearblog.dev/p/footer/
[https://eliana.bearblog.dev/p/footer/] }} {{ blog_created_date }} {{
blog_last_modified }} ago {{ blog_last_posted }} ago {{ post_title }} {{
post_description }} {{ post_link }} {{ post_published_date }} {{
post_last_modified }} ago Eg: This post ({{ post_title }}) was last
edited {{ post_last_modified }} ago. This post (Neat Bear features) was
last edited 1 year, 1 month ago.

---

EXISTING TAG LIST To make looking up tags that have already been used
on the blog easier, in the ► Attributes above the post text area the
tags example will be populated with tags that have been previously used
on your blog.

---

Feel free to suggest more features here [https://bear.nolt.io/
[https://bear.nolt.io/]] 275 Powered by Bear ʕ•ᴥ•ʔ
[https://bearblog.dev/ [https://bearblog.dev/]] ʕ ꈍᴥꈍʔ BEAR DOCS
[https://docs.bearblog.dev/ [https://docs.bearblog.dev/]] Home
[https://docs.bearblog.dev/ [https://docs.bearblog.dev/]] NAVIGATION The
navigation section uses standard markdown
[https://herman.bearblog.dev/markdown-cheatsheet
[https://herman.bearblog.dev/markdown-cheatsheet]] for handling links.
The following is a set of 2 links, the first linking to the root / and
the second linking to the list of posts /blog/: To have the blog list as
your homepage, leave the content (everything below the ___) of your
homepage empty. Home [/] Blog [/blog/] RSS [/feed/] Home
[https://herman.bearblog.dev/ [https://herman.bearblog.dev/]] Blog
[https://herman.bearblog.dev/blog/ [https://herman.bearblog.dev/blog/]]
RSS [https://herman.bearblog.dev/feed/
[https://herman.bearblog.dev/feed/]]

---

To add a page as a link, set up the page in Posts and use the link as
the link address: Home [/] Projects [/projects/] Home
[https://herman.bearblog.dev/ [https://herman.bearblog.dev/]] Projects
[https://herman.bearblog.dev/projects/
[https://herman.bearblog.dev/projects/]]

---

Adding external links works similarly: Home [/] Example
[https://example.com] Home [https://herman.bearblog.dev/
[https://herman.bearblog.dev/]] Example [https://example.com/
[https://example.com/]]

---

And finally, using custom Bear markdown syntax for adding external
links: Home [/] Example [tab:https://example.com] Home
[https://herman.bearblog.dev/ [https://herman.bearblog.dev/]] Example
[https://example.com/ [https://example.com/]]

---

For linking to content on the same page (internal linking) you can
specify the id of a heading or subheading as a hash-value. Eg: #
Subsection 2 will automatically have an id of subsection-2. This can be
linked to like this: Subsection 2 link Powered by Bear ʕ•ᴥ•ʔ
[https://bearblog.dev/ [https://bearblog.dev/]]

---

https://docs.bearblog.dev/embedding-blog-post-lists/
[https://docs.bearblog.dev/embedding-blog-post-lists/]
[https://docs.bearblog.dev/embedding-blog-post-lists/
[https://docs.bearblog.dev/embedding-blog-post-lists/]] For linking to
content on the same page (internal linking) you can specify the id of a
heading or subheading as a hash-value. Eg: # Subsection 2 will
automatically have an id of subsection-2. This can be linked to like
this: Subsection 2 link IMPORTANT LINKS * https://www.w3schools.com/Css/
[https://www.w3schools.com/Css/] [https://www.w3schools.com/Css/
[https://www.w3schools.com/Css/]] * https://www.cssbed.com/
[https://www.cssbed.com/] [https://www.cssbed.com/
[https://www.cssbed.com/]] * https://docs.bearblog.dev/styling/
[https://docs.bearblog.dev/styling/] [https://docs.bearblog.dev/styling/
[https://docs.bearblog.dev/styling/]] * tags filter:
https://eliana.bearblog.dev/blog/?q=TAGNAME
[https://eliana.bearblog.dev/blog/?q=TAGNAME] *
https://herman.bearblog.dev/markdown-cheatsheet/
[https://herman.bearblog.dev/markdown-cheatsheet/]
[https://herman.bearblog.dev/markdown-cheatsheet/
[https://herman.bearblog.dev/markdown-cheatsheet/]]

---

turn is_page FALSE for it to become post * 12 Jul, 2025New post
https://bearblog.dev/eliana/dashboard/posts/wZkGzuWFIKZPuLqAPMgN/
[https://bearblog.dev/eliana/dashboard/posts/wZkGzuWFIKZPuLqAPMgN/] * 09
Jul, 2025New post
[https://bearblog.dev/eliana/dashboard/posts/jSFfJCLYEmpdcyXNZKsH/
[https://bearblog.dev/eliana/dashboard/posts/jSFfJCLYEmpdcyXNZKsH/]] *
09 Jul, 2025footer
[https://bearblog.dev/eliana/dashboard/posts/bGPBviSfJsrIVcwxpvID/
[https://bearblog.dev/eliana/dashboard/posts/bGPBviSfJsrIVcwxpvID/]] *
09 Jul, 2025New post
[https://bearblog.dev/eliana/dashboard/posts/nHakHwidaJzHsqzKBrEK/
[https://bearblog.dev/eliana/dashboard/posts/nHakHwidaJzHsqzKBrEK/]] *
08 Jul, 2025New post
[https://bearblog.dev/eliana/dashboard/posts/jFTXMPCaxvsAyQbRrRAD/
[https://bearblog.dev/eliana/dashboard/posts/jFTXMPCaxvsAyQbRrRAD/]] *
08 Jul, 2025bookmarks
[https://bearblog.dev/eliana/dashboard/posts/yzvyauDQzqEroJHmHDUW/
[https://bearblog.dev/eliana/dashboard/posts/yzvyauDQzqEroJHmHDUW/]] *
07 Jul, 2025New post
https://bearblog.dev/eliana/dashboard/posts/nqhdUYocvQVbIZkvMXyC/
[https://bearblog.dev/eliana/dashboard/posts/nqhdUYocvQVbIZkvMXyC/] * 07
Jul, 2025guestbook
[https://bearblog.dev/eliana/dashboard/posts/FMjoRCuomFELPejAeZJv/
[https://bearblog.dev/eliana/dashboard/posts/FMjoRCuomFELPejAeZJv/]] *
07 Jul, 2025mood
[https://bearblog.dev/eliana/dashboard/posts/ZMdvnvoUdtsRsnmQMvkM/
[https://bearblog.dev/eliana/dashboard/posts/ZMdvnvoUdtsRsnmQMvkM/]] *
07 Jul, 2025live chat
[https://bearblog.dev/eliana/dashboard/posts/mnDtTsecrtFLBxKGnnkq/
[https://bearblog.dev/eliana/dashboard/posts/mnDtTsecrtFLBxKGnnkq/]] *
07 Jul, 2025find me/socials
[https://bearblog.dev/eliana/dashboard/posts/qUELNgESHmBRHWAnkXHI/
[https://bearblog.dev/eliana/dashboard/posts/qUELNgESHmBRHWAnkXHI/]] *
07 Jul, 2025resources
[https://bearblog.dev/eliana/dashboard/posts/BWGYfSMVSbLQzqTmCgyk/
[https://bearblog.dev/eliana/dashboard/posts/BWGYfSMVSbLQzqTmCgyk/]] *
07 Jul, 2025sitemap
[https://bearblog.dev/eliana/dashboard/posts/vQZUmPdDhMUwYfkhBVeI/
[https://bearblog.dev/eliana/dashboard/posts/vQZUmPdDhMUwYfkhBVeI/]] *
07 Jul, 2025test
[https://bearblog.dev/eliana/dashboard/posts/pqmcRQTBVbMNUQscxcjy/
[https://bearblog.dev/eliana/dashboard/posts/pqmcRQTBVbMNUQscxcjy/]] *
07 Jul, 2025buttons page of my interests
[https://bearblog.dev/eliana/dashboard/posts/kkQYYkaeMSpuLkMHzdpN/
[https://bearblog.dev/eliana/dashboard/posts/kkQYYkaeMSpuLkMHzdpN/]] *
01 Jul, 2025pages index
[https://bearblog.dev/eliana/dashboard/posts/BMfKGLAktTvpWRYuYfNP/
[https://bearblog.dev/eliana/dashboard/posts/BMfKGLAktTvpWRYuYfNP/]] *
30 Dec, 2022tags
[https://bearblog.dev/eliana/dashboard/posts/kGrzqBcumGBWhPCTYBwM/
[https://bearblog.dev/eliana/dashboard/posts/kGrzqBcumGBWhPCTYBwM/]] *
30 Dec, 2022about me
[https://bearblog.dev/eliana/dashboard/posts/HmxvqnkuRGpGioYvkosY/
[https://bearblog.dev/eliana/dashboard/posts/HmxvqnkuRGpGioYvkosY/]] *
30 Dec, 2022post index
[https://bearblog.dev/eliana/dashboard/posts/vJfwDrxAdtwZEGVtoXRP/
[https://bearblog.dev/eliana/dashboard/posts/vJfwDrxAdtwZEGVtoXRP/]] *
30 Dec, 2022credits
[https://bearblog.dev/eliana/dashboard/posts/egDSsRnbtBWZySLPIxPp/
[https://bearblog.dev/eliana/dashboard/posts/egDSsRnbtBWZySLPIxPp/]] *
30 Dec, 2022music
[https://bearblog.dev/eliana/dashboard/posts/WimqDqomuPCFXyqPgPee/
[https://bearblog.dev/eliana/dashboard/posts/WimqDqomuPCFXyqPgPee/]]

---

---

---

---

---

To make your CSS file accessible like a CDN, you can host it on
GitHub Pages or a similar service. OPTION 1: GITHUB PAGES 1. Create a
new repository on GitHub for your CSS file. 2. Upload your CSS file to
the repository. 3. Create a GitHub Pages site from this repository,
which will host your CSS file publicly. 4. Copy the link to your CSS
file from the GitHub Pages site.

---

OPTION 2: NEOCITIES 1. Upload your CSS file to your Neocities site.
2. Copy the link to your CSS file from the Neocities file manager.

---

OPTION 3: OTHER SERVICES You can also use services like CodePen,
JSFiddle, or other code-sharing platforms to host your CSS file.
However, GitHub Pages and Neocities are free and more suitable for
hosting static CSS files.

---

USING YOUR CSS FILE AS A LINK: Once you have hosted your CSS file,
you can link it in your HTML like this:
Replace https://your-hosting-service-url.net/path-to/your-style.css
[https://your-hosting-service-url.net/path-to/your-style.css] with the
actual URL of your hosted CSS file.

---

EXAMPLE CDN-STYLE LINK: If you’re hosting on GitHub Pages, your link
might look like this: Replace your-username, your-repo-name, and your-style.css with your
actual GitHub account information and CSS file name.

---

SUMMARY: * Host your CSS file on a service like GitHub Pages or
Neocities. * Copy the link to your CSS file. * Use this link in your
HTML to include your custom style.

---

Let me know if you need help finding the link or if you’d like me to
help you prepare a CDN-style link!

## Markup kept from the source (tags the Markdown converter drops)

```
<link href="https://your-hosting-service-url.net/path-to/your-style.css
[https://your-hosting-service-url.net/path-to/your-style.css]" rel="stylesheet"/>
<link href="https://raw.githubusercontent.com/your-username/your-repo-name/master/your-style.css
[https://raw.githubusercontent.com/your-username/your-repo-name/master/your-style.css]" rel="stylesheet"/>
```
