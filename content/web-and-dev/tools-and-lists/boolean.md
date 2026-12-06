---
title: "boolean"
description: "Sections: Core Boolean Operators, Advanced Google Search Operators, Expert-Level Operators and Combinations, Pro-Search Stacking Examples."
info: "Use when you want to scan the owner's saved items on this subject."
category: "list"
tags: ["tools", "list", "apps", "note", "web-and-dev"]
concepts: ["boolean", "Core Boolean Operators", "Advanced Google Search Operators", "Expert-Level Operators and Combinations", "Pro-Search Stacking Examples"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/note/search/boolean.md (lines 4-111)"]
aliases: ["note/search/boolean"]
related: ["[[web-tools-and-utilities]]", "[[kiwix]]"]
word-count: 340
draft: false
---

<!-- source: llm-raw-1/note/search/boolean.md (lines 4-111) -->

## Core Boolean Operators

- **"Exact phrase"** — Search for an exact match.

    Example: **`"chief marketing officer"`**

- **(minus)** — Exclude words or domains from results.

    Example: **`marketing -agency`**

- **OR** — Include results for either term.

    Example: **`"influencer" OR "brand ambassador"`**

- **( )** — Group ideas or terms together.

    Example: **`("CEO" OR "Founder") ("EdTech" OR "SaaS")`**

- — Wildcard operator (unknown words).

    Example: **`"Head of * Department"`**

## Advanced Google Search Operators

- **site:** — Limit search to a specific domain.

    Example: **`site:linkedin.com "business development director"`**

- **filetype:** — Search for files by extension: PDF, DOCX, XLSX, PPTX, CSV.

    Example: **`filetype:pdf "annual report" "Tesla"`**

- **intitle:** — Find results with a keyword in the page title.

    Example: **`intitle:"research paper" "nanotechnology"`**

- **inurl:** — Match results with keywords in the page URL.

    Example: **`inurl:contacts "marketing"`**

- **AROUND(X):** — Locate words appearing close to each other.

    Example: **`"Elon Musk" AROUND(5) "SpaceX"`**

- **before:/after:** — Filter results by publication date.

    Example: **`"AI ethics" after:2023 before:2025`**

## Expert-Level Operators and Combinations

- **related:** — Show sites similar to a given domain.

    Example: **`related:nytimes.com`**

- **cache:** — See Google’s cached version of a page.

    Example: **`cache:bbc.com`**

- **define:** — Quickly find word definitions.

    Example: **`define:blockchain`**

- **source:** — Use with Google News to limit results to a publication.

    Example: **`"quantum computing" source:nature`**

- **inanchor:** — Find pages that link using specific anchor text.

    Example: **`inanchor:"download whitepaper"`**

- **link:** — Show pages linking to a specific URL (limited support).

    Example: **`link:harvard.edu`**

- **location:** — Geographically focus results (used mostly in news searches).

    Example: **`"CEO interview" location:london`**

## Pro-Search Stacking Examples

- To **find decision-maker emails**:

    `textsite:linkedin.com/in "marketing director" "@gmail.com" OR "@company.com"`

- To **download research papers legally**:

    `textfiletype:pdf "machine learning" site:researchgate.net OR site:arxiv.org`

- To **discover competitor documents**:

    `textsite:competitor.com filetype:xlsx "pricing" OR "budget"`

- To **pull verified leads**:

    `text("CEO" OR "Founder") "contact" "email" site:linkedin.com OR site:crunchbase.com`

- To **find hidden public files online**:

    `text(filetype:xls OR filetype:csv OR filetype:pdf) "confidential" OR "internal use"`

Hope this helps

-Izhaan [Credit Source](https://syedizhaan.notion.site/Boolean-Search-by-Izhaan-28eb425f915b80cc8c6df527873ecc86)
