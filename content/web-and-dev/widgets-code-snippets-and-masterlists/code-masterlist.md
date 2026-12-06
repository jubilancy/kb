---
title: "code masterlist"
description: "Sections: Markdown Image Links, HTML Image Grid, Graphics: 50 Buttons Example HTML + JS, Markdown Image Links, HTML Image Grid (and 15 more)."
info: "Use when you want the owner's saved reference notes on this subject."
category: "reference"
tags: ["widgets", "reference", "masterlist", "web-and-dev"]
concepts: ["code masterlist", "Markdown Image Links", "HTML Image Grid", "Graphics: 50 Buttons Example HTML + JS", "Graphics: 50 Buttons Example (HTML + JavaScript)", "HTML: Line Spacing Example", "CSS: Control Spacing via `line-height`", "HTML: FreeImage Host Script (async)"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["quartz/kb/research/code-masterlist.md (lines 6-506)"]
aliases: ["code-masterlist"]
related: ["[[widgets-embeds-and-code-snippets]]", "[[codes]]"]
word-count: 1410
draft: false
---

<!-- source: quartz/kb/research/code-masterlist.md (lines 6-506) -->

## code masterlist

Here is your cleaned and sorted code for markdown image links and HTML
graphics with corrections for clarity and correctness:

---

### Markdown Image Links

Use these markdown image links correctly formatted without the extra URL
repetition inside `src` attributes:

```
text![](https://pixelsafari.neocities.org/dividers/flowerfield.gif)

![](https://file.garden/aHwDA7j9PThoD4oE/indieweb.png?v=1752966952451)
```

---

### HTML Image Grid

Corrected HTML for your images grid with proper `src` values
and alt texts:

```
xml<!-- Your images grid -->
<div class="buttons-container">
  <img src="https://pixelsafari.neocities.org/dividers/flowerfield.gif" class="button-img" alt="Flowerfield" />
  <img src="https://file.garden/aHwDA7j9PThoD4oE/indieweb.png?v=1752966952451" class="button-img" alt="IndieWeb" />
</div>
```

---

### Graphics: 50 Buttons Example HTML + JS

Here is the corrected version of your HTML + JavaScript to generate 50
buttons and associated content sections.

```
xml<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>50 Buttons Example</title>
<style>
  #sections > div {
    display: none;
  }
</style>
</head>
<body>

<!-- Container for buttons -->
<div id="buttons-container"></div>

<!-- Sections (initially hidden) -->
<div id="sections"></div>

<script>
  const totalButtons = 50;
  const container = document.getElementById('buttons-container');
  const sectionsDiv = document.getElementById('sections');

  for (let i = 1; i <= totalButtons; i++) {
    // Create button
    const btn = document.createElement('button');
    btn.textContent = i;
    btn.onclick = () => showSection('section' + i);
    container.appendChild(btn);

    // Create hidden section
    const section = document.createElement('div');
    section.id = 'section' + i;
    section.style.display = 'none'; // Hidden initially
    section.innerHTML = `<h2>Section ${i}</h2><p>This is content for section ${i}.</p>`;
    sectionsDiv.appendChild(section);
  }

  // Function to show only the selected section
  function showSection(sectionId) {
    const sections = document.querySelectorAll('div[id^="section"]');
    sections.forEach(sec => sec.style.display = 'none');

    const target = document.getElementById(sectionId);
    if (target) {
      target.style.display = 'block';
    }
  }
</script>

</body>
</html>
```

---

This cleanup removes extraneous URL artifacts, fixes attribute syntax, and
ensures all elements will render and behave correctly.  
If further formatting or integration help is needed, please ask!Here is
your code with corrected and sorted markdown image links and a cleaned-up
HTML graphics example:

---

### Markdown Image Links

```
text![](https://pixelsafari.neocities.org/dividers/flowerfield.gif)

![](https://file.garden/aHwDA7j9PThoD4oE/indieweb.png?v=1752966952451)
```

---

### HTML Image Grid

```
xml<div class="buttons-container">
  <img src="https://pixelsafari.neocities.org/dividers/flowerfield.gif" class="button-img" alt="Flowerfield" />
  <img src="https://file.garden/aHwDA7j9PThoD4oE/indieweb.png?v=1752966952451" class="button-img" alt="IndieWeb" />
</div>
```

---

### Graphics: 50 Buttons Example (HTML + JavaScript)

```
xml<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>50 Buttons Example</title>
<style>
  #sections > div {
    display: none;
  }
</style>
</head>
<body>

<div id="buttons-container"></div>
<div id="sections"></div>

<script>
  const totalButtons = 50;
  const container = document.getElementById('buttons-container');
  const sectionsDiv = document.getElementById('sections');

  for (let i = 1; i <= totalButtons; i++) {
    // Create button
    const btn = document.createElement('button');
    btn.textContent = i;
    btn.onclick = () => showSection('section' + i);
    container.appendChild(btn);

    // Create section
    const section = document.createElement('div');
    section.id = 'section' + i;
    section.style.display = 'none'; // Initially hidden
    section.innerHTML = `<h2>Section ${i}</h2><p>This is content for section ${i}.</p>`;
    sectionsDiv.appendChild(section);
  }

  // Show selected section only
  function showSection(sectionId) {
    const sections = document.querySelectorAll('div[id^="section"]');
    sections.forEach(sec => sec.style.display = 'none');

    const target = document.getElementById(sectionId);
    if (target) {
      target.style.display = 'block';
    }
  }
</script>

</body>
</html>
```

---

Let me know if you want me to help integrate this or generate files!

1. <https://pixelsafari.neocities.org/dividers/flowerfield.gif>

Here are all the code snippets from your content, collected and presented
clearly:

---

### HTML: Line Spacing Example

```
xml<p data-spacing="single">about</p>
```

---

### CSS: Control Spacing via `line-height`

```
cssp[data-spacing="single"] { 
  line-height: 2; /* double spacing */
}
```

---

### JavaScript: Extract All Image URLs (from `&lt;img&gt;` and CSS `background-image`)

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

---

### HTML: FreeImage Host Script (async)

```
xml<script async src="//freeimage.host/sdk/pup.js" data-url="https://freeimage.host/upload"></script>
```

---

### HTML: 50 Buttons with Dynamic Sections (HTML + JavaScript)

```
xml<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>50 Buttons Example</title>
<style>
  #sections > div {
    display: none;
  }
</style>
</head>
<body>

<div id="buttons-container"></div>
<div id="sections"></div>

<script>
  const totalButtons = 50;
  const container = document.getElementById('buttons-container');
  const sectionsDiv = document.getElementById('sections');

  for (let i = 1; i <= totalButtons; i++) {
    // Create button
    const btn = document.createElement('button');
    btn.textContent = i;
    btn.onclick = () => showSection('section' + i);
    container.appendChild(btn);

    // Create section
    const section = document.createElement('div');
    section.id = 'section' + i;
    section.style.display = 'none'; // Initially hidden
    section.innerHTML = `<h2>Section ${i}</h2><p>This is content for section ${i}.</p>`;
    sectionsDiv.appendChild(section);
  }

  // Show selected section only
  function showSection(sectionId) {
    const sections = document.querySelectorAll('div[id^="section"]');
    sections.forEach(sec => sec.style.display = 'none');

    const target = document.getElementById(sectionId);
    if (target) {
      target.style.display = 'block';
    }
  }
</script>

</body>
</html>
```

---

### HTML: Image Grid (with class and alt attributes)

```
xml<div class="buttons-container">
  <img src="https://pixelsafari.neocities.org/dividers/flowerfield.gif" class="button-img" alt="Flowerfield" />
  <img src="https://file.garden/aHwDA7j9PThoD4oE/indieweb.png?v=1752966952451" class="button-img" alt="IndieWeb" />
</div>
```

---

### Markdown: Image Links

```
text![](https://pixelsafari.neocities.org/dividers/flowerfield.gif)

![](https://file.garden/aHwDA7j9PThoD4oE/indieweb.png?v=1752966952451)
```

---

Let me know if you’d like these saved as individual files or formatted for
a specific use!

The provided content appears to be a mix of HTML, iframe embeds, CSS
styling, and a sitemap example, along with some textual elements such as
greetings and a guestbook form. Below, the content is separated by
function and titled accordingly for clarity:  
⋅˚₊‧ hi ‧₊˚ ⋅

---

### Link Page Reference

```
xml<a href="https://links.pagecord.com/">https://links.pagecord.com/</a>
```

---

### Chart Embeds

```
xml<div class="chart-holder">
  <iframe src="https://lastfmstats.com/user/funnyprettynice/charts" width="100%" height="500" style="border: none;"></iframe>
</div>
<div class="chart-holder">
  <iframe src="https://lastfmstats.com/user/funnyprettynice/charts" width="100%" height="500" style="border: none;"></iframe>
</div>
<div class="chart-holder">
  <iframe src="https://lastfmstats.com/user/funnyprettynice/charts" width="100%" height="500" style="border: none;"></iframe>
</div>
<div class="chart-holder">
  <iframe src="https://lastfmstats.com/user/funnyprettynice/charts" width="100%" height="500" style="border: none;"></iframe>
</div>
```

---

### Status Footer with Embedded Status Frame and Footer Navigation Links

```
xml<footer>
  <p>latest status:</p>

  <iframe 
    src="https://status.cafe/user/eiana" 
    title="Status Cafe Eliana"
    loading="lazy"
    width="100%"
    height="100"
    class="status-embed"
  ></iframe>

  <nav class="footer-links">
    <a href="mailto:eliana@cutey.com">contact</a> |
    <a href="https://subscribeopenly.net/subscribe/?url=https://eliana.bearblog.dev/feed/?type=rss">subscribe to RSS feed</a>
    <span class="tooltip">what is that?</span>
  </nav>

  <a href="https://forum.agoraroad.com/">
    <img alt="Agora Road" src="https://forum.agoraroad.com/data/addonflare/awardsystem/icons/180.gif">
  </a>

  <p class="powered">
    lovingly made with <a href="https://bearblog.dev">bear ʕ•ᴥ•ʔ</a>
  </p>
</footer>
```

---

### Chat Box Embed Frames

```
xml<iframe src="https://www3.cbox.ws/box/?boxid=3547659&boxtag=rrk7xx" width="100%" height="450" allowtransparency="no" allow="autoplay" frameborder="100" marginheight="100" marginwidth="0" scrolling="auto"></iframe>

<iframe src="https://www3.cbox.ws/box/?boxid=3547659&boxtag=rrk7xx" width="100%" height="450" allowtransparency="yes" allow="autoplay" frameborder="0" marginheight="0" marginwidth="0" scrolling="auto"></iframe>
```

---

### Guestbook Form and Script Embed

```
xml<script async src="https://guestbooks.meadow.cafe/resources/js/embed_script/748/script.js"></script>

<div id="guestbooks___guestbook-form-container">
  <form id="guestbooks___guestbook-form" action="https://guestbooks.meadow.cafe/guestbook/748/submit" method="post">
    <div class="guestbooks___input-container">
      <input placeholder="your name" type="text" id="name" name="name" required>
    </div>
    <div class="guestbooks___input-container">
      <input placeholder="your website (optional)" type="url" id="website" name="website">
    </div>
    <div id="guestbooks___challenge-answer-container"></div>  
    <br/>
    <div class="guestbooks___input-container">
      <textarea placeholder="your message (plain text only)..." id="text" name="text" style="width: 100%; height: 500%; box-sizing: border-box; resize: vertical;" required></textarea>
    </div>
    <br/>
    <input type="submit" value="send <3">
    <div id="guestbooks___error-message"></div>  
  </form>
</div>
<div id="guestbooks___guestbook-made-with" style="text-align: right;">
  <small>lovingly made with <a target="_blank" href="https://guestbooks.meadow.cafe">guestbooks</a></small>
</div>  
<hr style="margin: 1em 0;"/>
<h3 id="guestbooks___guestbook-messages-header">messages</h3>
<div id="guestbooks___guestbook-messages-container"></div>
```

---

### Scrollbar Styling (CSS)

```
css/* ===== Scrollbar CSS ===== */
/* Firefox */
* {
  scrollbar-width: auto;
  scrollbar-color: #b1dd8c #ffffff;
}

/* Chrome, Edge, and Safari */
*::-webkit-scrollbar {
  width: 16px;
}

*::-webkit-scrollbar-track {
  background: #ffffff;
}

*::-webkit-scrollbar-thumb {
  background-color: #b1dd8c;
  border-radius: 10px;
  border: 3px solid #ffffff;
}
```

---

### Sitemap Idea HTML Structure

```
xml<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>site map</title>
</head>
<body>
  <!-- Top-level navigation links -->
  <p>
    <a href="...">Mastodon</a> · <a href="mailto:al@xandra.cc">al@xandra.cc</a> · <a href="/">the museum of alexandra</a>
  </p>

  <!-- Main sitemap heading -->
  <h1>site map</h1>

  <!-- Structured sitemap list -->
  <ul>
    <li>the museum: everything related to the website
      <ul>
        <li><a href="/bulletin">bulletin board</a></li>
        <li><a href="/about">about the museum</a></li>
        <li><a href="/layout">layout archive</a></li>
        <li><a href="/history">digital history</a></li>
        <li><a href="/gifts">gift gallery</a></li>
        <li><a href="/link-to-the-museum">link to the museum</a></li>
      </ul>
    </li>
    <li>the curator: learn more about the webmistress
      <ul>
        <li><a href="/curator">about the curator</a></li>
        <li><a href="/now">now</a></li>
        <li><a href="/projects">current projects</a></li>
      </ul>
    </li>
    <li>museum exhibits: pages about various topics
      <ul>
        <li><a href="/art">art gallery</a></li>
        <li><a href="/books">book ratings</a></li>
        <li><a href="/collections">collections</a></li>
        <li><a href="/games">game ratings</a></li>
        <li><a href="/life">life snapshots</a></li>
        <li><a href="/travel">travel essays</a></li>
        <li><a href="/tv-movie">tv/movie ratings</a></li>
        <li><a href="/zen">zen garden</a></li>
      </ul>
    </li>
    <li>museum wings: microsites or external pages
      <ul>
        <li><a href="/for-you">for you</a></li>
        <li><a href="/favorites">hall of favorites</a></li>
        <li><a href="/journal">curator's journal</a></li>
        <li><a href="/library">library of alexandra</a></li>
        <li><a href="..." target="_blank" rel="noopener">pixel pavilion</a></li>
      </ul>
    </li>
    <li>web events: collaborative themed events
      <ul>
        <li><a href="/halloween-2022">halloween 2022</a></li>
        <li><a href="/spring-2023">spring 2023</a></li>
        <li><a href="/pride-2023">pride 2023</a></li>
        <li><a href="/summer-2023">summer 2023</a></li>
        <li><a href="/halloween-2023">halloween 2023</a></li>
        <li><a href="/holidays-2023">holidays 2023</a></li>
        <li><a href="/spring-2024">spring 2024</a></li>
        <li><a href="/summer-2024">summer 2024</a></li>
        <li><a href="/autumn-2024">autumn 2024</a></li>
      </ul>
    </li>
    <li>joined: pixel cliques, webrings & cliques
      <ul>
        <li><a href="/charm-bracelets">charm bracelets</a></li>
        <li><a href="/afternoon-tea">afternoon tea</a></li>
        <li><a href="/fizzy-vendor">fizzy vendor</a></li>
        <li><a href="/teeny-towers">teeny towers</a></li>
        <li><a href="/webrings-cliques">webrings & cliques</a></li>
      </ul>
    </li>
    <li>exit: links out of the museum
      <ul>
        <li><a href="https://users3.smartgb.com" target="_blank" rel="noopener">guestbook</a></li>
        <li><a href="/links">links</a></li>
        <li><a href="/button-wall">button wall</a></li>
      </ul>
    </li>
  </ul>
</body>
</html>
```

---

This separation organizes the content into identifiable functions with
their respective code or markup for easy reference or integration. Let me
know if a particular part needs to be expanded or reformatted differently.

![gigglestar]([https://iili.io/KXdzp9t.gif](https://iili.io/KXdzp9t.gif))
