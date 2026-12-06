---
title: "Short notes: Cheat sheets"
description: "Sections: Markdown Cheat Sheet, Text Formatting, Lists, Links and Images, Code Blocks, Blockquotes, Tables (GFM), Miscellaneous, Tmux Cheat Sheet (and 7 more)."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["cheat-sheets", "reference", "notes", "cheat", "web-and-dev"]
concepts: ["Markdown Cheat Sheet", "Tmux Cheat Sheet", "web scripting programming"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/references/Markdown Cheat Sheet.md (lines 7-106)", "llm-raw-1/references/Tmux Cheat Sheet.md (lines 7-60)", "llm-raw-1/references/web-scripting-programming.md (lines 1-9)"]
aliases: []
related: []
word-count: 697
draft: false
---

## Markdown Cheat Sheet

<!-- source: llm-raw-1/references/Markdown Cheat Sheet.md (lines 7-106) -->

```yaml
title: Markdown Cheat Sheet
description: "A quick reference for common Markdown syntax, including text formatting, lists, code blocks, and extended features."
compartir: true
tags: [markdown, language, cheat-sheet, writing]
```

This cheat sheet provides a quick reference for \[\[Markdown\]\] syntax. For explanations of flavors and philosophy, see the main \[\[Markdown\]\] note.

### Text Formatting

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text** or __Bold text__
*Italic text* or _Italic text_
~~Strikethrough text~~

`inline code`
```

### Lists

**Unordered List**
```markdown
- Item A
- Item B
  - Sub-item 1
  - Sub-item 2
```

**Ordered List**
```markdown
1. First item
2. Second item
3. Third item
```

**Task List (GFM)**
```markdown
- [x] Completed task
- [ ] Incomplete task
```

### Links and Images

```markdown
<!-- Link -->
[Link text](https://www.example.com "Link title")

<!-- Image -->
![Alt text for image](./images/image.jpg "Image title")
```

### Code Blocks

Use triple backticks with an optional language identifier.

````markdown
```python
def my_function():
    return "Hello"
```
````

### Blockquotes

```markdown
> This is a blockquote.
> It can span multiple lines.
```

### Tables (GFM)

```markdown
| Header 1 | Header 2 | Header 3 |
|:---------|:--------:|---------:|
| Align L  | Center   | Align R  |
| Cell 1   | Cell 2   | Cell 3   |
```

### Miscellaneous

**Horizontal Rule**
```markdown
---
```

**Footnotes**
```markdown
Here is some text with a footnote.[^1]

[^1]: This is the footnote's content.
```

**Admonitions (Common Extension)**
```markdown
> [!note]
> A note with some information.

> [!warning]
> A warning that requires attention.
```

## Tmux Cheat Sheet

<!-- source: llm-raw-1/references/Tmux Cheat Sheet.md (lines 7-60) -->

```yaml
title: Tmux Cheat Sheet
description: "A quick reference for the most common Tmux commands and key bindings for managing sessions, windows, and panes."
compartir: true
tags: [tmux, cli, cheat-sheet, tools, productivity]
```

This cheat sheet provides a quick reference for \[\[Tmux\]\] commands. All key bindings are preceded by the prefix key (`Ctrl+b` by default).

### Session Commands (from Shell)

```bash
# Start a new session
tmux new -s <session_name>

# List existing sessions
tmux ls

# Attach to the last session
tmux attach

# Attach to a named session
tmux attach -t <session_name>

# Kill a session
tmux kill-session -t <session_name>
```

### Key Bindings (inside Tmux)

Press `Ctrl+b` then one of the following keys.

#### Session Control

- `d`: Detach from the current session.
- `(`: Switch to the previous session.
- `)`: Switch to the next session.
- `$`: Rename the current session.

#### Window Management

- `c`: Create a new window.
- `w`: List windows in an interactive menu.
- `,`: Rename the current window.
- `&`: Kill the current window (with confirmation).
- `p`: Switch to the previous window.
- `n`: Switch to the next window.
- `0-9`: Switch to window by number.

#### Pane Management

- `%`: Split the current pane vertically (into left and right panes).
- `"`: Split the current pane horizontally (into top and bottom panes).
- `o`: Switch to the next pane in the current window.
- `;`: Toggle between the current and previous pane.
- `x`: Kill the current pane (with confirmation).
- `z`: Toggle zoom for the current pane (fullscreen).
- `Arrow Keys`: Navigate between panes (`Ctrl+b` then `Up`, `Down`, etc.).
- `[`: Enter copy mode to scroll up and copy text. Press `q` to exit.

## web scripting programming

<!-- source: llm-raw-1/references/web-scripting-programming.md (lines 1-9) -->

### Web Scripting & Programming

- [VectorPortal](https://vectorportal.com/?ref=web-reference): Download 30,000+ free vector images, illustrations, and backgrounds for personal or commercial use at VectorPortal.com.
- [Design.dev](https://design.dev/?ref=web-reference): Web Design & Development Resources. Copy-paste CSS & JS patterns with accessibility baked in.
- [css.dev](https://css.dev/?ref=web-reference): Open-source AI skills that stop your coding agent from writing CSS slop and make it write modern, accessible CSS instead.
- [Web Developer](https://webdeveloper.com/?ref=web-reference): Build with AI. Ship with confidence. Tools, skills, and quality checks for modern web developers.
- [Intro to PHP](https://webreference.com/php): An introduction to and overview of the PHP language, the basics of its syntax and usage, its beginner friendliness and power for large web applications.
- [WDVL](https://wdvl.com/Authoring/SSI): Mastering the Art of Online Magazine Creation
