---
title: "ytdlp mega cheat sheetmd"
description: "Sections: YT-DLP Mega Cheat Sheet, TikTok Commands, Basic Download Commands, Audio Extraction, Metadata and Information, File Naming and Organization (and 18 more)."
info: "Use when you need a quick reminder of commands or syntax."
category: "cheat-sheet"
tags: ["terminal", "cheat-sheet", "cheat", "web-and-dev"]
concepts: ["ytdlp mega cheat sheetmd", "YT-DLP Mega Cheat Sheet", "TikTok Commands", "Basic Download Commands", "Download single TikTok video", "Download TikTok with best quality", "Download TikTok video without watermark (when available)", "Audio Extraction"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["ytdlp-mega-cheat-sheetmd.md (lines 6-329)"]
aliases: ["ytdlp-mega-cheat-sheetmd"]
related: ["[[terminal-and-cli-guides]]"]
word-count: 910
draft: false
---

<!-- source: ytdlp-mega-cheat-sheetmd.md (lines 6-329) -->

## YT-DLP Mega Cheat Sheet

### TikTok Commands

#### Basic Download Commands

```
# Download single TikTok video
yt-dlp https://www.tiktok.com/@username/video/123456789

# Download TikTok with best quality
yt-dlp -f best https://www.tiktok.com/@username/video/123456789

# Download TikTok video without watermark (when available)
yt-dlp -f "best[height<=720]" https://www.tiktok.com/@username/video/123456789
```

#### Audio Extraction

```
# Extract audio only (MP3)
yt-dlp -x --audio-format mp3 https://www.tiktok.com/@username/video/123456789

# Extract audio with best quality
yt-dlp -x --audio-format best https://www.tiktok.com/@username/video/123456789

# Extract audio with specific bitrate
yt-dlp -x --audio-format mp3 --audio-quality 192K https://www.tiktok.com/@username/video/123456789
```

#### Metadata and Information

```
# Get video info without downloading
yt-dlp --print-json https://www.tiktok.com/@username/video/123456789

# List available formats
yt-dlp -F https://www.tiktok.com/@username/video/123456789

# Extract metadata to JSON file
yt-dlp --write-info-json https://www.tiktok.com/@username/video/123456789

# Get title, uploader, duration
yt-dlp --print "%(title)s - %(uploader)s - %(duration)s" https://www.tiktok.com/@username/video/123456789

# Check if content is video or photo slideshow
yt-dlp --print "%(duration)s" https://www.tiktok.com/@username/video/123456789
```

#### File Naming and Organization

```
# Custom filename with metadata
yt-dlp -o "%(uploader)s_%(title)s_%(id)s.%(ext)s" https://www.tiktok.com/@username/video/123456789

# Save to specific directory
yt-dlp -o "~/Downloads/TikTok/%(title)s.%(ext)s" https://www.tiktok.com/@username/video/123456789

# Include upload date in filename
yt-dlp -o "%(upload_date)s_%(uploader)s_%(title)s.%(ext)s" https://www.tiktok.com/@username/video/123456789

# Organize by uploader
yt-dlp -o "TikTok/%(uploader)s/%(title)s.%(ext)s" https://www.tiktok.com/@username/video/123456789
```

#### Batch Operations

```
# Download from URL list file
yt-dlp -a tiktok_urls.txt

# Download with rate limiting (300 videos/hour max for TikTok)
yt-dlp --sleep-interval 12 -a tiktok_urls.txt

# Download with error handling
yt-dlp --ignore-errors --continue --abort-on-error -a tiktok_urls.txt

# Download user's recent videos
yt-dlp "https://www.tiktok.com/@username" --playlist-end 50
```

#### Advanced TikTok Options

```
# Download with thumbnail
yt-dlp --write-thumbnail https://www.tiktok.com/@username/video/123456789

# Download with description
yt-dlp --write-description https://www.tiktok.com/@username/video/123456789

# Embed metadata in file
yt-dlp --embed-metadata https://www.tiktok.com/@username/video/123456789

# Download photo slideshows (duration usually <15 seconds)
yt-dlp --write-info-json -o "slideshow_%(id)s.%(ext)s" https://www.tiktok.com/@username/video/123456789

# Skip download if file exists
yt-dlp --no-overwrites https://www.tiktok.com/@username/video/123456789
```

#### TikTok Troubleshooting

```
# Verbose output for debugging
yt-dlp -vU https://www.tiktok.com/@username/video/123456789

# Use different user agent
yt-dlp --user-agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" https://www.tiktok.com/@username/video/123456789

# Retry failed downloads
yt-dlp --retries 3 https://www.tiktok.com/@username/video/123456789

# Update yt-dlp for TikTok fixes
yt-dlp --update
```

---

### Instagram Commands

#### Basic Download Commands

```
# Download single Instagram post
yt-dlp https://www.instagram.com/p/ABC123/

# Download Instagram Reel
yt-dlp https://www.instagram.com/reel/ABC123/

# Download with best quality
yt-dlp -f best https://www.instagram.com/p/ABC123/
```

#### Authentication (Required for most Instagram content)

```
# Using cookies from browser (RECOMMENDED)
yt-dlp --cookies-from-browser chrome https://www.instagram.com/p/ABC123/
yt-dlp --cookies-from-browser firefox https://www.instagram.com/p/ABC123/

# Using netrc file
yt-dlp --netrc https://www.instagram.com/p/ABC123/

# Using username/password (often broken)
yt-dlp -u your_username -p your_password https://www.instagram.com/p/ABC123/
```

#### Stories Download

```
# Download Instagram story (requires authentication)
yt-dlp --cookies-from-browser firefox https://www.instagram.com/stories/username/story_id/

# Download all stories from user
yt-dlp --cookies-from-browser firefox "https://www.instagram.com/username" --match-filter "live_status != is_live"
```

#### Audio and Format Options

```
# Extract audio only
yt-dlp -x --audio-format mp3 https://www.instagram.com/p/ABC123/

# Download specific format
yt-dlp -f mp4 https://www.instagram.com/p/ABC123/

# List available formats
yt-dlp -F https://www.instagram.com/p/ABC123/
```

#### Carousel/Multiple Media Posts

```
# Download all media from carousel post
yt-dlp https://www.instagram.com/p/ABC123/

# Download with numbering for carousel
yt-dlp -o "%(uploader)s_%(id)s_%(autonumber)02d.%(ext)s" https://www.instagram.com/p/ABC123/
```

#### Metadata and Information

```
# Get post info without downloading
yt-dlp --print-json https://www.instagram.com/p/ABC123/

# Extract metadata to file
yt-dlp --write-info-json https://www.instagram.com/p/ABC123/

# Get specific metadata fields
yt-dlp --print "%(title)s - %(uploader)s - %(like_count)s likes" https://www.instagram.com/p/ABC123/

# Get view count and engagement
yt-dlp --print "Views: %(view_count)s, Likes: %(like_count)s" https://www.instagram.com/p/ABC123/
```

#### File Organization

```
# Custom naming with date
yt-dlp -o "Instagram/%(upload_date)s_%(uploader)s_%(id)s.%(ext)s" https://www.instagram.com/p/ABC123/

# Organize by content type
yt-dlp -o "Instagram/%(extractor)s/%(uploader)s/%(title)s.%(ext)s" https://www.instagram.com/p/ABC123/

# Include hashtags in filename (if available)
yt-dlp -o "%(uploader)s_%(title)s_%(tags)s.%(ext)s" https://www.instagram.com/p/ABC123/
```

#### Batch Operations

```
# Download from URL list with authentication
yt-dlp --cookies-from-browser firefox -a instagram_urls.txt

# Download user's recent posts (requires authentication)
yt-dlp --cookies-from-browser firefox "https://www.instagram.com/username/" --playlist-end 20

# Download with rate limiting to avoid blocks
yt-dlp --sleep-interval 5 --cookies-from-browser firefox -a instagram_urls.txt
```

#### Advanced Instagram Options

```
# Download with thumbnails and metadata
yt-dlp --write-thumbnail --embed-metadata --cookies-from-browser firefox https://www.instagram.com/p/ABC123/

# Download IGTV videos
yt-dlp --cookies-from-browser firefox https://www.instagram.com/tv/ABC123/

# Download live streams (if supported)
yt-dlp --cookies-from-browser firefox https://www.instagram.com/username/live/

# Skip private/unavailable content
yt-dlp --ignore-errors --cookies-from-browser firefox -a instagram_urls.txt
```

#### Instagram Troubleshooting

```
# Verbose debugging
yt-dlp -vU --cookies-from-browser firefox https://www.instagram.com/p/ABC123/

# Clear cookies and re-authenticate
# Delete browser cookies and login again, then retry

# Use different browser for cookies
yt-dlp --cookies-from-browser edge https://www.instagram.com/p/ABC123/

# Update yt-dlp for Instagram fixes
yt-dlp --update

# Handle login-required errors
yt-dlp --cookies-from-browser firefox --ignore-errors https://www.instagram.com/p/ABC123/
```

### General Tips for Both Platforms

#### Performance Optimization

```
# Concurrent downloads (use with caution)
yt-dlp --concurrent-fragments 4

# Limit download speed
yt-dlp --limit-rate 1M

# Resume interrupted downloads
yt-dlp --continue
```

#### Error Handling

```
# Continue on errors
yt-dlp --ignore-errors

# Abort after N consecutive errors
yt-dlp --abort-on-unavailable-fragment

# Retry on failure
yt-dlp --retries 5
```

#### Configuration Files

```
# Create config file at ~/.config/yt-dlp/config
# Add commonly used options:
--embed-metadata
--write-thumbnail
--ignore-errors
--continue
```

**Note**: Always respect platform terms of service and
rate limits. Instagram requires authentication for most content, while
TikTok has rate limiting (~300 videos/hour). Keep yt-dlp updated for the
latest fixes and extractor support.

1. <https://www.reddit.com/r/youtubedl/comments/1hhu090/ytdlp_cheat_sheet_tiktok_instagram_reels_and/>
2. <https://ostechnix.com/yt-dlp-tutorial/>
3. <https://medevel.com/how-to-download-tiktok-videos/>
4. <https://til.simonwillison.net/tiktok/download-all-videos>
5. <https://stackoverflow.com/questions/71347719/set-metadata-based-on-the-output-filename-in-yt-dlp>
6. <https://www.reddit.com/r/youtubedl/comments/s7tkpf/ytdlp_possible_to_hard_code_metadata_when/>
7. <https://www.antixforum.com/forums/topic/yt-dlp-problem-on-instagram/>
8. <https://manpages.ubuntu.com/manpages/jammy/man1/yt-dlp.1.html>
9. <https://man.archlinux.org/man/extra/yt-dlp/yt-dlp.1.en>
10. <https://github.com/yt-dlp/yt-dlp/issues/11792>
11. <https://altctrlreturn.com/docs/configuration/configuration-files-in-yt-dlp>
12. <https://stackoverflow.com/questions/66593152/does-youtube-dl-library-support-download-stories-from-instagram>
13. <https://www.reddit.com/r/youtubedl/comments/15xqg3t/ytdlp_for_dummies/>
14. <https://discuss.privacyguides.net/t/how-do-i-download-all-my-saves-from-instagram/16231>
15. <https://github.com/yt-dlp/yt-dlp/wiki/FAQ>
16. <https://www.rapidseedbox.com/blog/yt-dlp-complete-guide>
17. <https://www.studocu.com/row/document/abia-state-university/mass-communication/yt-dlp-cheat-sheet-50-useful-yt-dlp-commands/102876374>
18. <https://stackoverflow.com/questions/52672560/where-do-i-put-command-arguments-in-a-youtube-dl-python-script>
19. <https://github.com/yt-dlp/yt-dlp>
20. <https://greycoder.com/yt-dlp-a-free-app-for-advanced-youtube-downloading/>
21. <https://github.com/yt-dlp/yt-dlp/issues/8493>
22. <https://news.ycombinator.com/item?id=37755063>
23. <https://github.com/yt-dlp/yt-dlp/issues/9592>
24. <https://0xacab.org/Ashish/yt-dlp/-/tree/master>
25. <https://www.rendi.dev/post/using-ffmpeg-with-yt-dlp>
26. <https://github.com/yt-dlp/yt-dlp/issues/11701>
27. <https://www.reddit.com/r/youtubedl/comments/1hjaztk/what_is_the_right_command_to_download_a_tiktok/>
28. <https://forum.endeavouros.com/t/yt-dlp-command-for-those-who-like-it-tidy/72733>
29. <https://www.reddit.com/r/youtubedl/comments/185szrz/cant_use_authentication_options_to_download/>
30. <https://www.reddit.com/r/DataHoarder/comments/1i3oacl/my_process_for_mass_downloading_my_tiktok/>
31. <https://github.com/yt-dlp/yt-dlp/wiki/extractors>
32. <https://pypi.org/project/yt-dlp/>
33. <https://www.reddit.com/r/SideProject/comments/1gjduda/i_made_a_recipe_extractor_app_from_tiktokyoutube/>
34. <https://github.com/yt-dlp/yt-dlp/issues/10129>
35. <https://www.reddit.com/r/youtubedl/comments/1bxi4qo/unable_to_download_tiktok_videosphotos_with_ytdlp/>
36. <https://github.com/yt-dlp/yt-dlp/issues/7328>
37. <https://github.com/yt-dlp/yt-dlp/issues/6035>
38. <https://www.reddit.com/r/DataHoarder/comments/10llx59/optimal_ytdlp_flags_for_downloading_a_large_video/>
39. <https://stackoverflow.com/questions/44300619/python-youtube-dl-force-login-everytime>
40. <https://stackoverflow.com/questions/73256117/youtube-dl-o-format-can-i-use-conditions>
