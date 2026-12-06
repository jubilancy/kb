---
title: "Short notes: Frameworks and tooling"
description: "Sections: Github, .gitattributes, Zola, Useful Commands, Table of Contents, react js, React JS, Adding Prettier to Node, What You'll Build/Achieve (and 7 more)."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["programming", "reference", "notes", "web-and-dev"]
concepts: ["Github", "Zola", "react js", "Adding Prettier to Node"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/development/Github.md (lines 5-88)", "llm-raw-1/development/Zola.md (lines 6-87)", "llm-raw-1/note/react-js.md (lines 1-57)", "llm-raw-1/tutorials/Adding Prettier to Node.md (lines 10-100)"]
aliases: []
related: []
word-count: 968
draft: false
---

## Github

<!-- source: llm-raw-1/development/Github.md (lines 5-88) -->

```yaml
title: GitHub
compartir: false
```

### `.gitattributes`

```
# Apply override to all files in the directory
*.md linguist-detectable

# Auto detect text files and perform LF normalization
* text=auto eol=lf

# The above will handle all files NOT found below
# Documents
*.doc      diff=astextplain
*.DOC      diff=astextplain
*.docx     diff=astextplain
*.DOCX     diff=astextplain
*.dot      diff=astextplain
*.DOT      diff=astextplain
*.pdf      diff=astextplain
*.PDF      diff=astextplain
*.rtf      diff=astextplain
*.RTF      diff=astextplain
*.md       text diff=markdown
*.mdx      text diff=markdown
*.tex      text diff=tex
*.adoc     text
*.csv      text
*.txt      text
*.sql      text
*.epub     diff=astextplain

# Graphics
*.png      binary
*.jpg      binary
*.jpeg     binary
*.gif      binary
*.tif      binary
*.tiff     binary
*.ico      binary
# SVG treated as text by default.
*.svg    binary
# If you want to treat it as binary,
# use the following line instead.
# *.svg      text
*.eps      binary

# Scripts
*.bash     text eol=lf
*.sh       text eol=lf
# These are explicitly windows files and should use crlf
*.bat      text eol=crlf
*.cmd      text eol=crlf
*.ps1      text eol=crlf

# Serialisation
*.json     text
*.toml     text
*.xml      text
*.yaml     text
*.yml      text

# Archives
*.7z       binary
*.gz       binary
*.tar      binary
*.tgz      binary
*.zip      binary

# Text files where line endings should be preserved
*.patch    -text

# Lua Source files
*.lua       text

# Luadoc output
*.html      text diff=html
*.css       text diff=css

# Exclude files from exporting
.gitattributes export-ignore
.gitignore     export-ignore
.gitkeep       export-ignore
```

## Zola

<!-- source: llm-raw-1/development/Zola.md (lines 6-87) -->

```yaml
title: Zola
description: "Zola is a fast static site generator in a single binary with everything built-in."
compartir: true
```

[Zola](https://www.getzola.org/) is a fast \[\[Static Site Generators|static site generator\]\] (SSG) contained in a single binary with everything built-in, it has no other dependencies. It is _by far_ my preferred way to build static websites.

SSGs use dynamic templates to transform content into static HTML pages. Static sites are thus very fast and require no databases, making them easy to host. Content is written in \[\[Markdown\]\].

### Useful Commands

```sh
# Initiate Zola project
zola init

# Serve Zola website
zola serve

# Build check
zola check

# Build w/ Options
zola --root /path/to/project --config config.staging.toml build --base-url $DEPLOY_URL --output-dir $DOCUMENT_ROOT
```

### Table of Contents

```html
<style>
details {
  border: 1px solid #aaa;
  border-radius: 4px;
  padding: 0.5em 0.5em 0;
}

summary {
  font-weight: bold;
  margin: -0.5em -0.5em 0;
  padding: 0.5em;
}

details[open] {
  padding: 0.5em;
}

details[open] summary {
  border-bottom: 1px solid #aaa;
  margin-bottom: 0.5em;
}
</style>

{% if page.toc %}
<details open>
{# <details> #}
  <summary>
    Table of Contents
  </summary>

  <ul class="sublist-toc">
    {% for h1 in page.toc %}
    <li>
      <a href="{{ h1.permalink | safe }}">{{ h1.title }}</a>
      {% if h1.children %}
      <ul class="sublist-toc">
        {% for h2 in h1.children %}
        <li>
          <a href="{{ h2.permalink | safe }}">{{ h2.title }}</a>

          <ul class="sublist-toc">
            {% for h3 in h2.children %}
            <li>
              <a href="{{ h3.permalink | safe }}">{{ h3.title }}</a>
            </li>
            {% endfor %}
          </ul>

        </li>
        {% endfor %}
      </ul>
      {% endif %}
    </li>
    {% endfor %}
  </ul>
</details>
{% endif %}
```

## react js

<!-- source: llm-raw-1/note/react-js.md (lines 1-57) -->

### React JS

**Channel Directory**
- Libraries, Tools, and Platforms
- Regional Servers & Communities

There are a lot of tools, libraries, and communities that often get asked about in Reactiflux often with the intent of creating a channel for it. We would rather direct people to the existing communities for the frequently asked about topics so that we do not fragment their community. You can find external links to those below:

--------------------------------------------------------------
**Libraries, Tools, and Platforms:**

**MobX:**
- Homepage:
- GitHub:
- Gitter:
- Hashnode:

**Storybook:**
- Discord:

**NextJS:**
- Github Discussions:

**Node:**
- Nodiflux (Official Reactiflux Sister Server):

**TypeScript:**
- TypeScript Discord:

**Firebase:**
- Firebase Community Slack:

**Testing Library**
- Testing Library Discord:

**ReasonML**
- ReasonML Discord:

**GraphQL**
- GraphQL Discord:

**Regional Servers and Communities:**

**Seattle React Community:**
- Discord:

**NYC Tech Slack:**
- Slack:

**DC Tech Slack:**
- Slack:

**Poimandres Community (React Three Fiber, Zustand, Jotai, and more):**
- Discord:

**AWS Amplify**
- Discord:

## Adding Prettier to Node

<!-- source: llm-raw-1/tutorials/Adding Prettier to Node.md (lines 10-100) -->

```yaml
title: Add Prettier to Your Node Project
description: Set up automatic code formatting in Node.js projects using Prettier.
date: 2024-07-01
difficulty: Beginner
compartir: true
category: Tutorials
tags: [tutorial]
```

Maintaining consistent code style across a project can be challenging, especially when working in a team. Enter [Prettier](https://prettier.io/), an opinionated code formatter that automatically formats your code to ensure consistency.

### What You'll Build/Achieve

You'll configure Prettier to automatically format your Node.js project code, ensuring consistent style across your entire codebase with simple npm commands.

### Prerequisites

- Node.js installed on your system
- An existing Node.js project with `package.json`

### 1. Install Prettier

Install Prettier as a development dependency:

```shell
npm install --save-dev --save-exact prettier
```

### 2. Create Configuration File

Create an empty configuration file:

```shell
node --eval "fs.writeFileSync('.prettierrc','{}\n')"
```

Or create a custom configuration file:

```json title=".prettierrc"
{
  "$schema": "https://json.schemastore.org/prettierrc.json",
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "semi": false,
  "singleQuote": true,
  "quoteProps": "consistent",
  "trailingComma": "none",
  "bracketSpacing": false,
  "bracketSameLine": true,
  "arrowParens": "always",
  "proseWrap": "never",
  "endOfLine": "lf",
  "embeddedLanguageFormatting": "auto",
  "singleAttributePerLine": false,
  "overrides": [
    {
      "files": ".prettierrc",
      "options": {
        "parser": "json"
      }
    }
  ]
}
```

### 3. Create Ignore File

Create a `.prettierignore` file to exclude specific files:

```plaintext title=".prettierignore"
build
public
package-lock.json
```

### 4. Add NPM Scripts

Add formatting scripts to your `package.json`:

```json title="package.json"
"scripts": {
    "check": "npx prettier . --check",
    "format": "npx prettier . --write"
}
```

### Verification

You'll know it worked when you can run `npm run format` and see your code automatically reformatted according to Prettier's rules.

### Common Issues

**Problem**: "Cannot find module 'prettier'" error  
**Solution**: Make sure you ran the install command in your project directory with `package.json`

**Problem**: Prettier formats files you don't want changed  
**Solution**: Add those files or directories to your `.prettierignore` file
