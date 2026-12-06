---
title: "Short notes: Command-line and developer tools"
description: "Sections: Windows Subsystem Linux, Navigating, Explanation."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["programming", "reference", "notes", "web-and-dev"]
concepts: ["Windows Subsystem Linux"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/tools/Windows Subsystem Linux.md (lines 5-16)"]
aliases: []
related: []
word-count: 57
draft: false
---

## Windows Subsystem Linux

<!-- source: llm-raw-1/tools/Windows Subsystem Linux.md (lines 5-16) -->

```yaml
title: Windows Subsystem for Linux
compartir: true
```

### Navigating

Source: [dev.to/aleksandrhovhannisyan/comment/lha3](https://dev.to/aleksandrhovhannisyan/comment/lha3)

```sh
cd "$(wslpath "C:\Your\Windows\Directory")"
```

### Explanation

You can copy a path from File Explorer, for example, and use the above to navigate to it in WSL. `wslpath` is a built-in utility.
