---
title: "Use dark theme_GetStaticPathsRequired_`getStaticPa"
description: "Sections: Use dark theme, Complete src/pages/blog/[...page].astro, Key fixes, Repeat for other collections, Quick command to copy all (and 1 more)."
info: "Use when you want the owner's saved reference notes on this subject."
category: "reference"
tags: ["static-sites", "reference", "astro", "quartz", "web-and-dev"]
concepts: ["Use dark theme_GetStaticPathsRequired_`getStaticPa", "Use dark theme", "Complete `src/pages/blog/[...page].astro`", "Blog", "Key fixes", "Repeat for other collections", "Quick command to copy all", "Markup kept from the source (tags the Markdown converter drops)"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["Use dark theme_GetStaticPathsRequired_`getStaticPa.md (lines 1-150)"]
aliases: []
related: ["[[astro-quartz-and-static-sites]]"]
word-count: 479
draft: false
---

<!-- source: Use dark theme_GetStaticPathsRequired_`getStaticPa.md (lines 1-150) -->

![](https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png)
## Use dark theme
GetStaticPathsRequired
`getStaticPaths()` function required for dynamic routes.
getStaticPaths() function is required for dynamic routes. Make sure that you export a getStaticPaths function from your dynamic route.
[See Docs Reference](https://docs.astro.build/en/reference/errors/get-static-paths-required/)
See [https://docs.astro.build/en/guides/routing/\#dynamic-routes](https://docs.astro.build/en/guides/routing/#dynamic-routes) for more information on dynamic routes.
If you meant for this route to be server-rendered, set export const prerender = false; in the page.
blog/[...page].astro
Open in editor
---
// src/pages/blog/...page.astro
import { getCollection } from "astro:content";
import Paginator from "@/components/Paginator.astro";
// ... other imports
const currentPage = Number(Astro.url.searchParams.get("page") ?? "1");
const ALL_POSTS = await getCollection("blog"); // ← Changed from "post"
const postsPerPage = 10;
const totalPages = Math.ceil(ALL_POSTS.length / postsPerPage);
const posts = ALL_POSTS.slice(
(currentPage - 1) * postsPerPage,
currentPage * postsPerPage
);
---
Stack Trace
GetStaticPathsRequired: `getStaticPaths()` function is required for dynamic routes. Make sure that you `export` a `getStaticPaths` function from your dynamic route.
at validateDynamicRouteModule (file:///Users/eliana/minor-magnitude/node_modules/astro/dist/core/routing/validation.js:19:11)
at callGetStaticPaths (file:///Users/eliana/minor-magnitude/node_modules/astro/dist/core/render/route-cache.js:19:3)
at getProps (file:///Users/eliana/minor-magnitude/node_modules/astro/dist/core/render/params-and-props.js:14:29)
at matchRoute (file:///Users/eliana/minor-magnitude/node_modules/astro/dist/vite-plugin-astro-server/route.js:37:13)
at process.processTicksAndRejections (node:internal/process/task_queues:105:5)
at async run (file:///Users/eliana/minor-magnitude/node_modules/astro/dist/vite-plugin-astro-server/request.js:38:28)
at async runWithErrorHandling (file:///Users/eliana/minor-magnitude/node_modules/astro/dist/vite-plugin-astro-server/controller.js:64:5)
at async handleRequest (file:///Users/eliana/minor-magnitude/node_modules/astro/dist/vite-plugin-astro-server/request.js:34:3)
**You need to add `getStaticPaths()`** to `src/pages/blog/[...page].astro` for pagination to work with dynamic routes. Here's the complete fixed file:[^1]
### Complete `src/pages/blog/[...page].astro`
```astro
---
// src/pages/blog/[...page].astro
import { getCollection } from "astro:content";
import Paginator from "@/components/Paginator.astro";
import PostPreview from "@/components/blog/PostPreview.astro";
import { collectionDateSort } from "@/utils/date";
interface Props {
page: number;
}
// REQUIRED: getStaticPaths for dynamic routes
export async function getStaticPaths({ paginate }: any) {
const allPosts = await getCollection("blog");
const sortedPosts = allPosts.sort(collectionDateSort);
const postsPerPage = 10;
return paginate(sortedPosts, {
pageSize: postsPerPage,
params: { collection: "blog" },
});
}
const { page } = Astro.props;
const currentPage = Number(page);
const allPosts = await getCollection("blog");
const postsPerPage = 10;
const totalPages = Math.ceil(allPosts.length / postsPerPage);
const posts = allPosts
.sort(collectionDateSort)
.slice((currentPage - 1) * postsPerPage, currentPage * postsPerPage);
---

Blog - Page {currentPage}

# Blog

Page {currentPage} of {totalPages}

{posts.map((post) => (
))}
{totalPages > 1 && ()}

```
### Key fixes
1. **`getStaticPaths()`** – **Required** for `[...page]` pagination. Uses Astro's `paginate()` helper.[^1]
2. **Props**: `Astro.props.page` gives you the current page number.
3. **Dark theme ready**: Uses your existing Citrus classes (`max-w-4xl`, etc.).
### Repeat for other collections
**Copy this pattern** to `src/pages/favorite/[...page].astro`, `src/pages/pages/[...page].astro`, etc.:
- Change `getCollection("blog")` → `getCollection("favorite")`
- Update `baseURL` in Paginator to `"/favorite/"`, etc.
```
- Change `` and `<h1>` to match collection name.
```
### Quick command to copy all
```bash
cd src/pages
cp -r posts blog && cp -r posts favorite && cp -r posts pages && cp -r posts series
```
Then update the `getCollection()` calls in each `[...page].astro`.
Save, restart `npm run dev`, click your nav links. Do `/blog/` and others now load your content?
<span style="display:none">[^2]</span>
<div align="center">⁂</div>
[^1]: https://docs.astro.build/en/guides/content-collections/
[^2]: src-tree.txt

#### Markup kept from the source (tags the Markdown converter drops)

```
<!-- rest stays the same -->
```
