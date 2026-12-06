---
title: "Short notes: HTML and CSS research"
description: "{style=\"flex: 1; style=center\"}. 33 links."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["widgets", "reference", "notes", "web-and-dev"]
concepts: ["flexbox"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["quartz/kb/research/flexbox.md (lines 6-195)"]
aliases: []
related: []
word-count: 279
draft: false
---

## flexbox

<!-- source: quartz/kb/research/flexbox.md (lines 6-195) -->

::: {#header-container}
:::

::: {#head-container}
:::

:::::::::::::::::::::::::::::::::::::: flex-container
:::::::::::: item1
item 1

::: {}
![\[IMAGE_ALT_TEXT\]](https://status.cafe/users/eliana/badge.png)
:::

::: {}
![\[IMAGE_ALT_TEXT\]](https://status.cafe/assets/button.png)
:::

::: {}
![\[IMAGE_ALT_TEXT\]](https://img.shields.io/badge/eliana-pink)
:::

::: {}
![](https://status.cafe/users/eliana/badge.png)
:::

::: {}
![](https://status.cafe/assets/button.png)
:::

::: {}
![](https://basementcommunity.com/buttons/8831.gif){width="88"
height="31"}
:::

::: {}
![](https://moods.imood.com/display/uname-_eliana/fg-FAFAD2/bg-330066/imood.gif)
:::

::: {}
![](https://moods.imood.com/internet/current.gif)
:::

::: {}
![](https://forum.agoraroad.com/data/addonflare/awardsystem/icons/180.gif)
:::
::::::::::::

:::::: item2
item 2

::: {style="flex: 1; style=center"}
```text
⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠿⠃⢠⡆⠀⠀⢽⣬⣭⣭⣛⣻⢿⠿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡿⢋⣡⠆⢀⣾⣿⡄⠀⠀⠙⣿⣿⣿⣟⢭⣷⣧⣤⣋⠻⡿⣿⣿⣿⣿⣿⢟⣛⡻⡿⠿⠿⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⢟⢋⣕⣿⠏⠀⣾⣿⠛⠀⠀⠀⠀⠀⠚⠛⣟⣳⣯⣭⣿⣿⣾⣶⣕⢽⠿⠿⠏⠛⠋⢿⣾⣿⣿⢨⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⣿⣿⡟⢱⣿⣏⣹⠟⠀⠀⣿⡀⠀⠀⠀⠀⠀⠀⠀⣩⣷⣿⣿⣿⣿⡿⠙⠉⠀⠀⠀⠀⠀⣀⡄⢸⣿⠿⣣⣾⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⣿⣿⠃⠸⡿⠌⠻⡃⠀⠸⠓⠀⠀⣠⡶⣐⣅⢀⣼⣿⣿⣿⠃⣿⣿⡀⠀⠀⠀⠀⠀⣰⣾⣿⡃⢸⣵⣾⣿⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⣿⣿⠠⠀⠀⠀⠈⢃⠀⢀⣤⠤⣰⡿⠙⡝⢡⣿⣿⢟⡵⠃⠀⣿⡿⠁⠀⠀⠀⠀⠀⣸⣿⣟⠀⢻⣿⡿⣿⢿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⠟⠃⠁⠀⠀⠀⠀⣐⣪⡭⠖⢳⣟⠃⢤⣤⣀⣿⣵⣿⣡⣤⣧⣯⣶⣶⣖⡄⠀⠀⠀⣿⠿⠀⠀⣿⣿⡼⡿⣇⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⣷⡰⡆⢶⣶⠆⠀⠸⣿⣾⢦⡟⣎⣿⣿⡿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣦⡀⢨⠍⠀⠀⢀⣀⣙⣿⣿⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⡏⣱⠷⣼⡿⠀⡐⠄⠈⢋⣾⠀⣸⣯⣷⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣻⢷⠀⠀⢀⡠⣿⣿⣿⣕⡽⡿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⠇⣿⢂⣿⢇⠴⠒⠲⠀⢜⣵⢣⣿⣿⠿⠛⠫⠟⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣷⣠⠀⢻⣷⡹⣿⣿⣿⢷⣿⣮⣻⣿
⣿⣿⣿⣿⣿⣿⢏⢲⣏⣪⡂⣿⣷⣶⣆⣸⣿⠏⣼⠛⠁⠀⠀⠀⢲⣜⣿⣿⣿⣿⣿⡯⠋⠁⡈⠻⣿⡿⠀⢈⣿⣷⢫⣮⣿⢸⣿⣷⣯⣷
⣿⣿⣿⣿⣿⠟⠀⣫⡾⣵⡇⢟⠿⠛⢣⣿⠏⠂⠁⠀⠁⡀⣦⠀⢈⣿⣿⣿⣿⣿⡟⠀⡀⠀⢸⡄⢻⠃⢠⣎⢈⣭⣶⠉⣽⡸⣿⣿⣿⣿
⣿⣿⣿⣿⢏⣴⣾⠟⢰⣿⠁⡎⠳⡄⣾⠃⣧⢰⣦⣷⠂⢲⠤⢇⣼⣿⣿⣿⣿⣿⠗⣤⣃⠀⣼⠃⠀⠀⢸⠯⣿⡿⢿⣿⡟⣿⡎⣭⡽⣟
⣿⣿⢟⣭⣾⡿⢋⡄⠾⣋⣴⠃⠀⠁⡏⠢⢹⠘⣿⣿⣴⣘⣂⣚⣿⣿⣿⣿⣿⣿⣆⠿⢋⢴⣿⠀⠀⠀⣼⢴⣿⣇⣸⣿⣷⣿⠓⠻⢧⣿
⣭⣼⣿⣛⣁⣒⣬⣵⣾⡿⠃⠀⠀⢀⣄⣰⢺⠀⢿⣿⣟⢛⣹⣿⣿⣿⣿⣿⣿⣿⣿⣾⢯⣿⠁⠀⠀⢀⣿⣯⣟⠿⣿⠿⣣⣵⣧⢎⢦⡺
⠛⠿⣿⣿⣿⣿⣿⣿⠟⢡⢟⡶⣄⠀⣿⡌⢻⡿⠀⠙⠿⣽⣽⣿⣿⣿⣿⣟⡛⣿⣿⣿⡿⠏⠀⠀⠀⢸⣿⣿⡱⠆⡈⡐⠶⣸⣿⣷⡻⣿
⠀⢸⣷⠮⢍⠙⠉⣁⡴⣻⣅⡎⠍⡸⡹⣿⣌⢷⠀⠀⠀⠈⠙⠿⢿⣿⡟⣬⣕⠥⢢⣿⣿⣿⣷⠀⠀⠈⣿⣿⣿⠳⠟⡙⠊⢻⢻⣿⣿⣿
⠀⠉⣠⣴⣿⣿⢟⣿⢿⣻⣼⣧⢒⡕⢜⣮⣽⢧⣱⣠⣔⡀⢀⠀⠰⢤⣾⡟⣛⣧⡌⣿⣼⣶⣾⡇⠀⢀⢿⣿⣿⣄⠤⣡⣶⣠⣏⣿⣿⣿
⠀⢸⣿⣿⣿⣧⣻⣽⣿⣿⣿⣿⡞⢛⣣⣧⠙⠞⣿⣦⣻⣽⣏⣣⣶⣻⣿⣾⠿⣻⠻⢕⡟⣹⣷⣿⡄⢙⡘⣿⣿⡟⠴⢿⡏⣿⡼⡼⣿⣿
⠀⢸⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣇⠀⢱⣻⠷⡉⠀⣿⣿⣿⣿⣾⣿⡿⠿⣆⢾⢿⣫⣽⡼⡜⣧⢻⠟⢨⡇⢋⢤⣿⣇⣷⢿⣿
⠀⠈⣻⣿⣿⣿⣿⠻⣟⣻⡝⢿⣿⣿⣿⣿⣿⠀⠈⡇⢩⣅⢰⣿⣿⣿⣿⣯⣾⡿⣿⣮⣨⡿⠿⡟⠑⣷⡸⣆⢐⢩⣵⢎⣾⣿⣿⢸⣾⣿
⠀⢀⡘⢿⣿⠻⢿⣮⡙⣷⢻⣆⠻⣟⣻⣯⠋⠀⠀⠓⢈⡞⢸⣿⣿⣿⣿⣿⣿⡓⢸⢫⣴⣶⢏⣽⢇⠸⢿⣮⣬⠞⡣⣿⣿⣿⣿⢻⣧⣿
⣾⣿⠇⠀⠉⠙⠳⢮⡝⣈⠛⣞⣧⡙⠧⠃⠀⠀⠀⠀⣤⣅⣿⣿⣿⣿⣿⡿⠕⣴⣋⣸⣟⢹⣞⣀⡶⠀⠨⠿⣿⣷⣙⡪⡻⣿⡏⡀⣿⣿
⡩⠇⣼⢰⣤⣀⡀⠀⠀⠀⠒⠀⠒⠙⠃⠀⠀⠀⠀⣼⢟⣾⣿⣿⣿⠛⠉⠀⠀⣿⣿⣿⡏⡌⢋⢭⠚⢡⣿⡍⢦⠹⢷⢿⢮⠉⢴⡇⣿⣿
⡍⡜⣷⠀⠈⠙⠻⠿⣶⢄⢤⣤⣤⣤⡶⠀⠀⢠⡆⢡⣿⣿⣿⣿⢗⣶⣶⡄⠀⢻⣿⣿⡇⢻⡾⡫⣪⣿⣿⣿⡆⢰⡆⠝⣞⠇⡌⡇⣿⣿
⣼⣿⣟⡿⣤⣄⢀⠀⠀⠈⠃⠉⢁⣀⣤⡴⠝⠃⣠⣿⣿⣿⣿⡟⠈⣿⠁⢹⠋⢼⣿⣿⡇⣥⣴⣾⣿⣿⣿⡿⡁⡄⢿⡄⢘⣇⣧⢠⣯⣿
```
:::

:::: {}
::: iframe
[![](https://lastfm.freetls.fastly.net/i/u/300x300/dbb8d45e500042dab7de9e1c651250f4.png){style="height: 80px; border: solid var(--b) 4px; margin: 2px;"}](https://www.last.fm/music/The+Gun+Club/_/Yellow+Eyes+-+Remastered+2023){style="float: left;"
target="_blank"}

[\@funnyprettynice](https://www.last.fm/user/funnyprettynice){target="_blank"}\'s
last scrobble was

***[Yellow Eyes - Remastered
2023](https://www.last.fm/music/The+Gun+Club/_/Yellow+Eyes+-+Remastered+2023){target="_blank"}***

by **[The Gun
Club](https://www.last.fm/music/The+Gun+Club){target="_blank"}**.
:::
::::
::::::

::::::::::::::::::::::: item3
item 3

::::::: widget-block
::::: {}
:::: iframe
::: {#moon-box}
[![](/images/moon/moon11.png){#moon
style="transform:rotate(-51.43deg)"}](https://dimden.dev/){target="_blank"}
[?](https://lune.dimden.dev/moon.mp4){.yellow target="_blank"
style="float:right;text-decoration: none;"}
[+](https://dimden.dev/moonwidget){.yellow target="_blank"
style="float:left;text-decoration: none;margin-right:5px"}

Phase: [Quarter]{#moonphase .yellow}\
[Azimuth:]{title="How many degrees from North" style="cursor:help"}
[115°48\' ]{#azimuth .yellow title="How many degrees from North"} [
~~⧂~~ ]{#compass}\
[Altitude:]{title="How many degrees from horizon" style="cursor:help"}
[-6°15\']{#altitude .yellow title="How many degrees from horizon"}
[▴]{#rising .yellow}\
[Time in Ukraine: [20:42:08]{#time
.yellow}](https://dimden.dev/clockroom.html){#time-in-ukraine
target="_blank" style="display:none"} [widget by
dimden.dev](https://dimden.dev/){#widget-by style="" target="_blank"}\
:::
::::
:::::

::: {}
![Flag
Counter](https://s01.flagcounter.com/mini/cuiW/bg_FFFFFF/txt_000000/border_CCCCCC/flags_1/)
:::
:::::::

:::: widget-block
::: {}
[![It\'s tamaNOTchi! Click to
feed!](https://tamanotchi.world/i2/27088)](https://tamanotchi.world/27088c)
:::
::::

:::: widget-block
::: {}
![Latest Song
Shield](https://img.shields.io/endpoint?color=blueviolet&url=https://lastfm-last-played.biancarosa.com.br/funnyprettynice/latest-song?format=shields.io)
:::
::::

::::: widget-block
::: {}
[![Current mood of
\_eliana](https://moods.imood.com/display/uname-_eliana/fg-330066/trans-1/imood.gif)](https://www.imood.com/users/_eliana)
:::

::: {}
[![Mood of the
Internet](https://moods.imood.com/internet/current.gif)](https://www.imood.com/imood)
:::
:::::

::::::: widget-block
::::: {#statuscafe}
::: {#statuscafe-username}
:::

::: {#statuscafe-content}
:::
:::::

::: {}
[![Status
Cafe](https://status.cafe/assets/button.png)](https://status.cafe)
:::
:::::::

:::: widget-block
::: {}
[![Web Clap by
FC2](//clap.fc2.com/images/button/orange/brjejekqhrjwkfj?url=https%3A%2F%2Fasdf.nekoweb.org&lang=en){style="border:none;"}](//clap.fc2.com/post/brjejekqhrjwkfj/?url=https%3A%2F%2Fasdf.nekoweb.org){target="_blank"}
:::
::::

::: {}
![web
counter](https://www.hitwebcounter.com/counter/counter.php?page=1234567&style=0006&nbdigits=5&type=ip&initCount=0 "Visitor Counter"){border="0"}
:::
:::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::

::: {#footer-container}
:::
