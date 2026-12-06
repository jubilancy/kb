---
title: "Short notes: Terminal setup and config"
description: "Sections: my terminal setup, ~:.zshrc, guide export backup your terminal config, climd, CLI."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["terminal", "reference", "notes", "web-and-dev"]
concepts: ["my terminal setup", "~:.zshrc", "guide export backup your terminal config", "climd"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["quartz/kb/guides/my_terminal_setup.md (lines 1-154)", "quartz/kb/guides/~:.zshrc.md (lines 1-40)", "quartz/kb/guides/guide-export-backup-your-terminal-config.md (lines 1-27)", "quartz/kb/research/climd.md (lines 6-17)"]
aliases: []
related: []
word-count: 543
draft: false
---

## my terminal setup

<!-- source: quartz/kb/guides/my_terminal_setup.md (lines 1-154) -->

=== SYSTEM & SHELL ===
OS: 26.3.1
Shell: /bin/zsh

=== HOMEBREW PACKAGES (Installed via Brew) ===
brotli
c-ares
ca-certificates
cairo
certifi
chromaprint
dav1d
deno
ffmpeg
flyctl
fontconfig
freetype
fribidi
gdk-pixbuf
gettext
gh
giflib
gifski
glib
gmp
graphite2
harfbuzz
icu4c@78
jpeg-turbo
lame
leptonica
libarchive
libb2
libnghttp2
libnghttp3
libngtcp2
libpng
librsvg
libtiff
libunistring
libuv
libvpx
libx11
libxau
libxcb
libxdmcp
libxext
libxrender
little-cms2
lz4
lzo
monolith
mpdecimal
node
openjpeg
openssl@3
opus
pandoc
pango
pcre2
pipx
pixman
python@3.14
readline
sdl2
simdjson
sqlite
svt-av1
tesseract
tree
uvwasi
webp
x264
x265
xorgproto
xz
yt-dlp
zstd
basictex
maccy
qlmarkdown
searchlink

=== HOMEBREW CASKS (GUI Apps like QLMarkdown) ===
basictex
maccy
qlmarkdown
searchlink

=== PYTHON PACKAGES (In your current .venv) ===
Package            Version
------------------ ---------
beautifulsoup4     4.14.3
certifi            2026.2.25
charset-normalizer 3.4.6
greenlet           3.3.2
idna               3.11
pip                26.0.1
playwright         1.58.0
pyee               13.0.1
requests           2.32.5
soupsieve          2.8.3
typing_extensions  4.15.0
urllib3            2.6.3

=== OH MY ZSH PLUGINS ===
plugins=(git zsh-syntax-highlighting zsh-autosuggestions)

=== CUSTOM SCRIPTS (~/bin) ===
all-notes
bin-link
check-extract.sh
clean.py
convert-urls copy.zsh
convert-urls.zsh
convert.py
csv_to_geojson.py
deep_paste.json
deep-extract.sh
dictionary
epub-notes
epub-notes.sh
fixed_merger.sh
geocode_missing.py
geocode_script.py
get_sounds.py
get_tiktok_titles.py
gpush
gpush_inc
iceberg-full.zsh
isbn_lookup_pro.py
isbn_lookup.py
jina-downloader.zsh
lib
md_merger.sh
merge_final.py
missing_to_csv.py
parse_locations.py
parse_paste.py
pick_merge.sh
quick_scrape.py
README.md
requirements.txt
safe_md_merger.sh
scrape_dynamic.py
scrape_titles.py
scripts
show_missing.py
simple_merger.sh
start-extract.sh
tiktok-sounds-scraper.py
universal_merger.sh
url-parsing-lib.py

## ~:.zshrc

<!-- source: quartz/kb/guides/~:.zshrc.md (lines 1-40) -->

➜  ~ cat -n ~/.zshrc

     1    # PATH configuration (your custom paths first)
     2    export PATH=$HOME/bin:$HOME/.local/bin:/usr/local/bin:$PATH
     3    export PATH="/opt/homebrew/bin:$PATH"
     4    # Path to your Oh My Zsh installation.
     5    export ZSH="$HOME/.oh-my-zsh"
     6  
     7    # Set name of the theme to load
     8    ZSH_THEME="robbyrussell"
     9  
    10    # Uncomment the following line to use case-sensitive completion.
    11    # CASE_SENSITIVE="true"
    12  
    13    # Plugins (zsh-syntax-highlighting MUST be last)
    14    plugins=(git zsh-syntax-highlighting zsh-autosuggestions)
    15  
    16    # Source Oh My Zsh (must be last)
    17    source $ZSH/oh-my-zsh.sh
    18  
    19    export PATH="$PATH:$(npm bin -g)"
    20    export PATH="/opt/homebrew/bin:$PATH"
    21  
    22    # bun completions
    23    [ -s "/Users/eliana/.bun/_bun" ] && source "/Users/eliana/.bun/_bun"
    24  
    25    # bun
    26    export BUN_INSTALL="$HOME/.bun"
    27    export PATH="$BUN_INSTALL/bin:$PATH"
    28  
    29    export NVM_DIR="$HOME/.nvm"
    30    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
    31    [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
    32  
    33    merge() {
    34      cat *.html *.md > combined.html 2>/dev/null || echo "No HTML/MD files found."
    35    }
    36  
➜  ~

## guide export backup your terminal config

<!-- source: quartz/kb/guides/guide-export-backup-your-terminal-config.md (lines 1-27) -->

Last login: Sun Mar 29 16:40:40 on ttys001
(.venv-global) ➜  ~ {
  echo "=== SYSTEM & SHELL ==="
  echo "OS: $(sw_vers -productVersion)"
  echo "Shell: $SHELL"

  echo -e "\n=== HOMEBREW PACKAGES (Installed via Brew) ==="
  brew list

  echo -e "\n=== HOMEBREW CASKS (GUI Apps like QLMarkdown) ==="
  brew list --cask

  echo -e "\n=== PYTHON PACKAGES (In your current .venv) ==="
  pip list

  echo -e "\n=== OH MY ZSH PLUGINS ==="
  grep "^plugins=" ~/.zshrc

  echo -e "\n=== CUSTOM SCRIPTS (~/bin) ==="
  ls ~/bin
} > my_terminal_setup.txt
(.venv-global) ➜  ~ cp ~/.zshrc zshrc_backup.txt
(.venv-global) ➜  ~ brew bundle dump --describe --force
✔︎ JSON API cask.jws.json                             Downloaded   15.4MB/ 15.4MB
✔︎ JSON API formula.jws.json                          Downloaded   32.0MB/ 32.0MB
(.venv-global) ➜  ~

## climd

<!-- source: quartz/kb/research/climd.md (lines 6-17) -->

### CLI

>> /Users/elianatamrat/.zprofile  
echo ’eval “\((/usr/local/bin/brew
shellenv)"' >> /Users/elianatamrat/.zprofile
eval "\)(/usr/local/bin/brew shellenv)”  
- Run **brew help** to get started  
- Further documentation:  
<https://docs.brew.sh>
