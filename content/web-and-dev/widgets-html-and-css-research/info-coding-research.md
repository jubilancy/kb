---
title: "info coding research"
description: "Sections: info: coding research, INSPECT ELEMENT GUIDE, Enable Regular Expression Search."
info: "Use when you want to scan the owner's saved items on this subject."
category: "list"
tags: ["widgets", "list", "web-and-dev"]
concepts: ["info coding research", "info: coding research", "INSPECT ELEMENT GUIDE", "Enable Regular Expression Search", ".___. (o,o) m15o’s {‘\"’} chilling by the shore -“-”- -", "Coding", "DeepSeek Chat: Ultimate Coding Cheat Sheet", "Safari Screenshot & Page Saver Extensions"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["quartz/kb/research/info-coding-research.md (lines 6-147)"]
aliases: ["info-coding-research"]
related: ["[[widgets-embeds-and-code-snippets]]", "[[info-my-html]]"]
word-count: 1154
draft: false
---

<!-- source: quartz/kb/research/info-coding-research.md (lines 6-147) -->

## info: coding research

Here is your content organized into clearly separated sections for notes and coding, with everything preserved exactly as you sent it, just structured for clarity and readability:

## INSPECT ELEMENT GUIDE

To grab links to images from a website using the browser’s Inspect Element tool, follow these steps:  
**STEP-BY-STEP GUIDE:**

- Open the website in your browser (Chrome, Firefox, Edge, etc.).
- Right-click on the image you want to get the link for, then select Inspect (or Inspect Element).
- The Developer Tools panel opens, highlighting the HTML element for that image.
- Look for the <img> tag in the HTML. It will look something like:
- ```
  text<img src="https://example.com/images/image1.jpg" alt="description" />
  ```
- Copy the value of the src attribute — that is the direct link to the image.
- To copy, right-click on the src URL inside the HTML, then select Copy link address or Copy.

**ADDITIONAL TIPS:**

- Sometimes images are set as background images via CSS, like:
- ```
  text.element { background-image: url('https://example.com/images/bg.jpg'); }
  ```
- To find those, look at the Styles panel in DevTools and find background-image properties.
- You can also search for all <img> tags in the Elements panel:
  - Press Ctrl + F (or Cmd + F on Mac) in DevTools and type <img to find all images on the page.

**SUMMARY:**

- Right-click image → Inspect
- Find <img src="…">
- Copy the URL from src

Let me know if you’d like me to walk through a specific example!

## Enable Regular Expression Search

- Click the .* icon (or press Alt + R) to activate Regular Expression search mode.
- Enter the search pattern:
- ```
  text^\d+\n
  ```

**Explanation:**

- ^ asserts start of a line.
- \d+ matches one or more digits.
- \n matches the newline (end of the line).
- Leave the Replace box empty (to delete those lines).
- Click Replace All (or press Alt + Enter).

This will remove all lines that contain only numbers.

# .___. (o,o) m15o’s {‘"’} chilling by the shore -“-”- -

# Coding

The HTML code that controls the spacing between lines (like double spacing) is related to the <p> tags with the attribute data-spacing="single". Here’s an example snippet from your code:

```
xml<p data-spacing="single">about</p>
```

**Note:**  
The attribute data-spacing="single" itself does not automatically control spacing. It’s a custom attribute, and unless there’s CSS or JavaScript that specifically targets it, it won’t affect spacing.  
To actually change the spacing, you need to add CSS that targets p[data-spacing="single"] and set the line-heightproperty.  
**EXAMPLE OF THE CSS THAT AFFECTS SPACING:**

```
cssp[data-spacing="single"] {
  line-height: 2; /* double spacing */
}
```

**SUMMARY:**

- The HTML part: <p data-spacing="single"> — this is just a marker.
- The spacing control: comes from CSS that targets this attribute and sets line-height.

Would you like me to help you write the full CSS or explain further?

# DeepSeek Chat: Ultimate Coding Cheat Sheet

CODE WRITING

- Generate code from scratch (Python, JavaScript, C++, Java, etc.)
- Write functions/classes based on your requirements
- Implement algorithms (sorting, pathfinding, machine learning, etc.)
- Create scripts (automation, web scraping, data processing)

DEBUGGING & FIXES

- Explain errors – Paste your error message for a breakdown
- Fix broken code – Share your code snippet, and I’ll correct it
- Optimize slow code – Improve efficiency (time/space complexity)

CODE EXPLANATION

- Explain complex code – I’ll break it down line by line
- Teach concepts (OOP, recursion, async/await, pointers, etc.)
- Compare approaches – Different ways to solve a problem

DOCUMENTATION & COMMENTS

- Add comments to existing code
- Generate docstrings (Python, JSDoc, etc.)
- Summarize code functionality for README files

API & WEB DEVELOPMENT

- Help with REST APIs (Flask, FastAPI, Express, Django)
- Frontend (HTML/CSS/JS, React, Vue, Svelte)
- Backend (Node.js, Python, SQL/NoSQL databases)

DATA SCIENCE & AI

- Pandas/Numpy – Data cleaning, manipulation, analysis
- Machine Learning – Scikit-learn, TensorFlow, PyTorch examples
- Data visualization (Matplotlib, Seaborn, Plotly)

SYSTEM & DEVOPS

- Linux/Bash scripting – Automate tasks
- Cloud (AWS, GCP, Azure) – CLI commands & setup help
- Docker & Kubernetes – Config file generation & debugging

COMPETITIVE PROGRAMMING & DSA

- Solve LeetCode/HackerRank problems – Explain optimal approaches
- Data Structures (arrays, trees, graphs, hash tables)
- Algorithms (DFS/BFS, DP, greedy, binary search)

VERSION CONTROL (GIT)

- Git commands – Fix merge conflicts, rebase, stash
- GitHub workflows – CI/CD, PR reviews, .gitignore help

CODE CONVERSION

- Translate code between languages (Python → JavaScript, etc.)
- Upgrade/downgrade syntax (Python 2 → Python 3)

**PRO TIPS:**

1. Be specific – Include language, error logs, or expected output.
2. Share code snippets – I can analyze and modify them directly.
3. Ask for optimizations – “Can this be faster/more efficient?”
4. Request examples – “Show me how to use reduce() in JavaScript.”

Save this cheat sheet! You can come back anytime and say:

- “Help me debug this Python loop.”
- “Write a React component for a dropdown menu.”
- “Explain how Kafka works.”

Happy coding! 💻🔥 Would you like me to help with a specific coding task now?

# Safari Screenshot & Page Saver Extensions

- CleanShot X (via Mac app, with Safari support)
  - Full-page screenshots, scrolling capture, annotation
  - Integrates smoothly with Safari on Mac
- Awesome Screenshot & Screen Recorder (via Safari Extension)
  - Capture entire webpage or selected area
  - Annotate, blur, save as PNG or PDF
- Snagit (by TechSmith)
  - Supports Safari on Mac
  - Advanced scrolling captures, annotations, video recordings
- Pixar (formerly Web Clipper for Safari)
  - Save entire pages for reading later
  - Annotate and organize saved pages
- SingleFile (via Safari extension)
  - Save complete web pages as a single HTML file
  - Ideal for offline reading

**NOTE:**  
Safari extensions are available through the Safari Extensions Gallery or the Mac App Store. Some tools may require installing a companion app (like Snagit or CleanShot X). Would you like links or guidance on installing them?

# My Coding

- Image hosting on Tumblr: max 150 photo posts per day, max 30 images per post → 150×30=4500150×30=4500
- Neocities idea: Having pages scrolled at footer back to extract

# JavaScript to Extract Images (Code Snippet)

```
javascript// Extract all <img> src URLs
const imgTags = Array.from(document.querySelectorAll('img')).map(img => img.src);

// Extract all background-image URLs
const bgImages = Array.from(document.querySelectorAll('*')).map(el => {
  const bg = window.getComputedStyle(el).backgroundImage;
  if (bg && bg !== 'none') {
    // Remove the url("...") wrapper
    return bg.slice(4, -1).replace(/"/g, '');
  }
}).filter(Boolean);

// Combine and remove duplicates
const allImages = [...new Set([...imgTags, ...bgImages])];
console.log(allImages);
```

# FreeImage Host Script

```
xml<script async src="//freeimage.host/sdk/pup.js" data-url="https://freeimage.host/upload"></script>
```

All content preserved and structured into topics for easy reading. If you want specific sections expanded or combined differently, just let me know!

# IMAGE EXTRACTION

```
 var imageUrls = Array.from(document.images).map(img => img.src);
 console.log(imageUrls);
```

```
