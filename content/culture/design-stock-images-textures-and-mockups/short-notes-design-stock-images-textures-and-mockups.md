---
title: "Short notes: Stock images, textures and mockups"
description: "Sections: graphics, unsplash images, Unsplash Links, collections i like, tags. 67 links."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["design", "reference", "notes", "culture"]
concepts: ["graphics", "unsplash images"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["graphics.md (lines 6-83)", "quartz/other/eliana's notes/art/unsplash images.md (lines 5-78)"]
aliases: []
related: []
word-count: 424
draft: false
---

## graphics

<!-- source: graphics.md (lines 6-83) -->

graphics

  GRAPHICS:

 * https://purinpixel.tumblr.com/tags [https://purinpixel.tumblr.com/tags]
 * https://graphicstorage.tumblr.com/ [https://graphicstorage.tumblr.com/]
 * https://www.tumblr.com/melonet [https://www.tumblr.com/melonet]

image hosting on tumblr
 * max 150 photo posts per day
 * max 30 images per post
 * 150 x 30 = 4500

neocities idea having pages scrolled at footer
back [https://purinpixel.tumblr.com/tagged/icons/page/1] 1
[https://purinpixel.tumblr.com/tagged/icons/page/1] 2 3
[https://purinpixel.tumblr.com/tagged/icons/page/3] 4
[https://purinpixel.tumblr.com/tagged/icons/page/4] 5
[https://purinpixel.tumblr.com/tagged/icons/page/5] next
[https://purinpixel.tumblr.com/tagged/icons/page/3]

to extract

// Extract all <img> src URLs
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

BUTTONS

 * https://graphic.neocities.org/directory
   [https://graphic.neocities.org/directory]
 * https://plumbum.neocities.org/misc [https://plumbum.neocities.org/misc]
 * https://graphic.neocities.org/emojis [https://graphic.neocities.org/emojis]
 * https://graphic.neocities.org/gems [https://graphic.neocities.org/gems]
 * https://graphic.neocities.org/hearts [https://graphic.neocities.org/hearts]
 * https://graphic.neocities.org/words [https://graphic.neocities.org/words]
 * https://graphic.neocities.org/lace [https://graphic.neocities.org/lace]

TODAY

 * https://favicons.neocities.org/links [https://favicons.neocities.org/links]
 * https://favicons.neocities.org/tech [https://favicons.neocities.org/tech]
 * https://sadgrl.online/guides/neocities-stats/
   [https://sadgrl.online/guides/neocities-stats/]
 * https://graphic.neocities.org/blinkies
   [https://graphic.neocities.org/blinkies]
 * https://shinyexe.neocities.org/tools [https://shinyexe.neocities.org/tools]
 * https://www.waifu2x.net/ [https://www.waifu2x.net/]
 * https://completionist.me/ [https://completionist.me/]
 * http://www.webmaster-tool.co.uk/ [http://www.webmaster-tool.co.uk/]
 * https://filegarden.com/ [https://filegarden.com/]
 * https://imgur.com/user/basedgirl/posts
   [https://imgur.com/user/basedgirl/posts]
 * Here are some sources from which even more .gifs can be found:
 * A directory to numerous websites that have .gifs for web design.
   [https://curlie.org/Computers/Graphics/Web/Free/Animated_GIFs/]
 * A massive collection of over 700 88x31 web buttons, with plenty to choose
   from. [https://anlucas.neocities.org/88x31Buttons.html]
 * https://www.gimp.org/ [https://www.gimp.org/]

## unsplash images

<!-- source: quartz/other/eliana's notes/art/unsplash images.md (lines 5-78) -->

```yaml
tags:
  - lists
```

### Unsplash Links
Beautiful, [free images](https://unsplash.com/license) gifted by the world’s most generous community of photographers. Better than any royalty free or stock photos.
- [Backgrounds](https://unsplash.com/backgrounds)
- [Free Images](https://unsplash.com/images)
- [Free Stock Photos](https://unsplash.com/images/stock)
- [Zoom Backgrounds](https://unsplash.com/s/photos/zoom-background)
- [LinkedIn Cover Images](https://unsplash.com/s/photos/linkedin-background)
- [Website Backgrounds](https://unsplash.com/s/photos/website-background)
- [Gradient Backgrounds](https://unsplash.com/s/photos/gradient-background)
- [Textured Backgrounds](https://unsplash.com/s/photos/texture-background)
- [Paper Texture Images](https://unsplash.com/s/photos/paper-texture)
- [White Texture Images](https://unsplash.com/s/photos/white-texture)
- [Apps & Plugins](https://unsplash.com/apps)
- [Unsplash Studio](https://unsplash.com/studio)
- [HD Wallpapers](https://unsplash.com/wallpapers)
- [4k Wallpapers](https://unsplash.com/s/photos/4k-wallpaper)
- [Desktop Wallpapers](https://unsplash.com/s/photos/desktop-wallpaper)
- [Laptop Wallpapers](https://unsplash.com/s/photos/laptop-wallpaper)
- [iPad Wallpapers](https://unsplash.com/s/photos/ipad-wallpaper)
- [MacBook Wallpapers](https://unsplash.com/s/photos/macbook-wallpaper)
- [iPhone Wallpapers](https://unsplash.com/s/photos/iphone-wallpaper)
- [Black Wallpapers](https://unsplash.com/s/photos/black-wallpaper)
- [Aesthetic Wallpapers](https://unsplash.com/s/photos/aesthetic-wallpaper)
- [Flower Wallpapers](https://unsplash.com/s/photos/flower-wallpaper)

### collections i like
- https://unsplash.com/collections/58069144/art

### tags
- [advertisement](https://unsplash.com/s/photos/advertisement)
- [animal](https://unsplash.com/s/photos/animal)
- [apparel](https://unsplash.com/s/photos/apparel)
- [archival](https://unsplash.com/s/photos/archival)
- [art](https://unsplash.com/s/photos/art)
- [art-deco](https://unsplash.com/s/photos/art-deco)
- [avian](https://unsplash.com/s/photos/avian)
- [beak](https://unsplash.com/s/photos/beak)
- [bird](https://unsplash.com/s/photos/bird)
- [clothing](https://unsplash.com/s/photos/clothing)
- [deco](https://unsplash.com/s/photos/deco)
- [doodle](https://unsplash.com/s/photos/doodle)
- [drawing](https://unsplash.com/s/photos/drawing)
- [fashion](https://unsplash.com/s/photos/fashion)
- [feathered](https://unsplash.com/s/photos/feathered)
- [grey](https://unsplash.com/s/photos/grey)
- [human](https://unsplash.com/s/photos/human)
- [illustration](https://unsplash.com/s/photos/illustration)
- [mammal](https://unsplash.com/s/photos/mammal)
- [mosaic](https://unsplash.com/s/photos/mosaic)
- [painting](https://unsplash.com/s/photos/painting)
- [plant](https://unsplash.com/s/photos/plant)
- [poster](https://unsplash.com/s/photos/poster)
- [talon](https://unsplash.com/s/photos/talon)
- [tile](https://unsplash.com/s/photos/tile)
- [vintage](https://unsplash.com/s/photos/vintage)
- [watercolour](https://unsplash.com/s/photos/watercolour)
- [winged](https://unsplash.com/s/photos/winged)
- [zoom-background](https://unsplash.com/s/photos/zoom-background)
- [linkedin-background](https://unsplash.com/s/photos/linkedin-background)
- [website-background](https://unsplash.com/s/photos/website-background)
- [gradient-background](https://unsplash.com/s/photos/gradient-background)
- [texture-background](https://unsplash.com/s/photos/texture-background)
- [paper-texture](https://unsplash.com/s/photos/paper-texture)
- [white-texture](https://unsplash.com/s/photos/white-texture)
- [4k-wallpaper](https://unsplash.com/s/photos/4k-wallpaper)
- [desktop-wallpaper](https://unsplash.com/s/photos/desktop-wallpaper)
- [laptop-wallpaper](https://unsplash.com/s/photos/laptop-wallpaper)
- [ipad-wallpaper](https://unsplash.com/s/photos/ipad-wallpaper)
- [macbook-wallpaper](https://unsplash.com/s/photos/macbook-wallpaper)
- [iphone-wallpaper](https://unsplash.com/s/photos/iphone-wallpaper)
- [black-wallpaper](https://unsplash.com/s/photos/black-wallpaper)
- [aesthetic-wallpaper](https://unsplash.com/s/photos/aesthetic-wallpaper)
- [flower-wallpaper](https://unsplash.com/s/photos/flower-wallpaper)
