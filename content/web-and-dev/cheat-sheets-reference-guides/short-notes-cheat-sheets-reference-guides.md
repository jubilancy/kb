---
title: "Short notes: reference guides"
description: "Sections: markdown cheat sheet, Markdown Cheat Sheet, Basic Syntax, Heading, H1, H2, H3, Bold, Italic, Blockquote, Ordered List, Unordered List, Code (and 34 more)."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["cheat-sheets", "reference", "notes", "web-and-dev"]
concepts: ["markdown cheat sheet", "markdown syntax guide", "envs"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/guides/Markdown-Resources/markdown-cheat-sheet.md (lines 4-123)", "llm-raw-1/guides/Markdown-Resources/markdown-syntax-guide.md (lines 6-76)", "llm-raw-1/guides/Reference-Docs/envs.md (lines 1-5)"]
aliases: []
related: []
word-count: 529
draft: false
---

## markdown cheat sheet

<!-- source: llm-raw-1/guides/Markdown-Resources/markdown-cheat-sheet.md (lines 4-123) -->

### Markdown Cheat Sheet

Thanks for visiting [The Markdown Guide](https://www.markdownguide.org)!

This Markdown cheat sheet provides a quick overview of all the Markdown syntax elements. It can’t cover every edge case, so if you need more information about any of these elements, refer to the reference guides for [basic syntax](https://www.markdownguide.org/basic-syntax/) and [extended syntax](https://www.markdownguide.org/extended-syntax/).

#### Basic Syntax

These are the elements outlined in John Gruber’s original design document. All Markdown applications support these elements.

##### Heading

### H1
#### H2
##### H3

##### Bold

**bold text**

##### Italic

*italicized text*

##### Blockquote

> blockquote

##### Ordered List

1. First item
2. Second item
3. Third item

##### Unordered List

- First item
- Second item
- Third item

##### Code

`code`

##### Horizontal Rule

---

##### Link

[Markdown Guide](https://www.markdownguide.org)

##### Image

![alt text](https://www.markdownguide.org/assets/images/tux.png)

#### Extended Syntax

These elements extend the basic syntax by adding additional features. Not all Markdown applications support these elements.

##### Table

| Syntax | Description |
| ----------- | ----------- |
| Header | Title |
| Paragraph | Text |

##### Fenced Code Block

```
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

##### Footnote

Here's a sentence with a footnote. [^1]

[^1]: This is the footnote.

##### Heading ID

##### My Great Heading {#custom-id}

##### Definition List

term
: definition

##### Strikethrough

~~The world is flat.~~

##### Task List

- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media

##### Emoji

That is so funny! :joy:

(See also [Copying and Pasting Emoji](https://www.markdownguide.org/extended-syntax/#copying-and-pasting-emoji))

##### Highlight

I need to highlight these ==very important words==.

##### Subscript

H~2~O

##### Superscript

X^2^

## markdown syntax guide

<!-- source: llm-raw-1/guides/Markdown-Resources/markdown-syntax-guide.md (lines 6-76) -->

```yaml
tags:
  - guides
  - markdown
```

### Markdown syntax guide

#### Headers

### This is a Heading h1
#### This is a Heading h2
##### This is a Heading h6

#### Emphasis

*This text will be italic*  
_This will also be italic_

**This text will be bold**  
__This will also be bold__

_You **can** combine them_

#### Lists

##### Unordered

* Item 1
* Item 2
* Item 2a
* Item 2b
    * Item 3a
    * Item 3b

##### Ordered

1. Item 1
2. Item 2
3. Item 3
    1. Item 3a
    2. Item 3b

#### Images

![This is an alt text.](/image/Markdown-mark.svg "This is a sample image.")

#### Links

You may be using [Markdown Live Preview](https://markdownlivepreview.com/).

#### Blockquotes

> Markdown is a lightweight markup language with plain-text-formatting syntax, created in 2004 by John Gruber with Aaron Swartz.
>
>> Markdown is often used to format readme files, for writing messages in online discussion forums, and to create rich text using a plain text editor.

#### Tables

| Left columns  | Right columns |
| ------------- |:-------------:|
| left foo      | right foo     |
| left bar      | right bar     |
| left baz      | right baz     |

#### Blocks of code

```
let message = 'Hello world';
alert(message);
```

#### Inline code

This web site is using `markedjs/marked`.

## envs

<!-- source: llm-raw-1/guides/Reference-Docs/envs.md (lines 1-5) -->

### 1. twtxt
```shell
twtxt tweet "your message here"
```
https://www.perplexity.ai/search/8d74e792-f777-4b01-826b-0df49e5cc6e9
