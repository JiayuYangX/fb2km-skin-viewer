# foobar2000 mobile Skin Viewer

[English](README.md) | [简体中文](README.zh.md)

## Overview

A tool for previewing foobar2000 mobile skins. It is a single executable: run it
and it serves the skin over HTTP on `127.0.0.1`, then opens the preview page in
your browser.

The app's behaviour is reproduced as well as its rendering: how the playlist
advances, how a button responds when pressed, how labels and pictures are laid
out. A skin can be checked under close to real interaction.

## Highlights

- **Rendering that matches the device** - subskins, template tags, named colours and
  fonts are resolved the way the app resolves them, so a layout that looks right
  here looks right on the phone.
- **Live reload** - save a layout or replace a picture and the preview catches up on
  its own, fetching again only the file that changed.
- **Real data** - it plays an `.m3u8`, so titles, artwork, bitrate and ReplayGain
  come from actual files instead of placeholders.
- **Every layout** - lists all canvases in a skin and previews each at its native
  size, with the canvas dimensions next to the name.
- **One file** - a single `fbsv.exe`, no install, no runtime to add.
- **Double-click to open** - `fbsv --register` puts it in the Open with list for `.fbskin`.

![The viewer](screenshots/ui.png)

## Usage

### Commands

```
fbsv.exe                          the folder it sits in, plus the built-in skins
fbsv.exe <folder>                 a skin folder
fbsv.exe <skin.fbskin>            a packaged skin
fbsv.exe <folder> <track>         with a track, filling the now playing screen
fbsv.exe <folder> <list.m3u8>     with a playlist
```

A folder, a `.fbskin` or a track can also be dropped onto `fbsv.exe`.

### Options

```
-h, --help                 this text
-V, --version              print the version
--no-open                  serve only, no browser
--single                   refuse to start while another copy runs
--top                      keep the console above other windows
--debug                    open with ?debug in the address
--register                 add .fbskin to the Open with list
--extract <pkg> [dir]      write the package out as a folder
--unregister               remove it again
-s, --skin <path>          open this as the skin, whatever it looks like
-a, --audio <path>         queue this as a track (may repeat)
-l, --list <path>          queue this playlist (may repeat)
--dev auto|WxH             follow the layout's size, or fix the screen
--st auto|px               work the status bar height out, or set it
--bar 0|1                  draw the status bar
--theme auto|dark|light    colour scheme
--lang zh|en               interface language
--layout <name>            pick this subskin by name, over fbsv.ini
--port <n>                 listen here instead of a free port
--new                      start even though another copy is serving
```

### File association

`fbsv --register` makes the viewer an option for `.fbskin` files, so a skin can be
opened by double-clicking it instead of dragging it onto the page. It writes only
under `HKEY_CURRENT_USER`, needs no administrator rights, and can be undone with
`fbsv --unregister`.

Windows will not let a program make itself the default quietly, so the first time
you still choose it once: right-click a `.fbskin`, Open with, Choose another app,
and pick the viewer. After that a double-click opens the skin.

### Extracting a package

`fbsv --extract skin.fbskin [folder]` writes a package back out as plain files. It
handles both containers: the current ZIP-based format 2, and the format 1 packages
the old designer produced, which are a run of `DGC` records rather than a zip. Entry
names are checked before writing - absolute paths, drive letters and `..` are refused -
so an old package cannot scatter files outside the target folder.

With no folder given, the package name decides: `Eclipse-Dark.fbskin` becomes
`Eclipse-Dark/` next to it.

### Interface

The page has four regions:

```
header     open skin folder | open package | skin | layout | status | language | theme
bar        open audio | open playlist | clear | prev play next stop | seek | clocks
           | order | repeat | stop after current
sidebar    the playlist, one row per track
preview    the skin itself, scaled to fit
```

- the header reports how many skins and layouts are loaded
- a row shows the title above the artist; clicking it plays that track
- with no track the seek bar keeps only its rail and both clocks read `--:--`,
  matching the skin's own idle arm
- the theme button cycles system, light and dark; the language switches between
  Chinese and English

### Drag and drop

| dropped | result |
|---|---|
| audio files, on a list row | inserted at the marker, in the order dropped |
| audio files, elsewhere | appended |
| `.fbskin` / `.zip` | opened as a skin package |
| a playlist | not accepted, use the open playlist button |
| anything else | not accepted |

A refusal, or a package that cannot be opened, shows one line at the bottom of
the page and changes nothing else.

## Playback control

### States

There are three states, and every way of loading audio ends in one of them:

| state | trigger | result |
|---|---|---|
| open | start-up, first file into an empty list, playlist into a stopped player | loaded at 0 and waiting, nothing plays |
| play | clicking a row, previous or next, automatic advance | switches and starts |
| keep | adding audio with a track loaded, reordering, removing, clearing | the playback state is unchanged |

- a file given at start-up is displayed only, not played
- adding a track during playback or pause neither restarts nor rewinds it
- opening a playlist replaces the list; a loaded track keeps sounding, and the
  player moves to the new first row after a stop
- clearing the list leaves the music playing; the next stop returns to the top
- without repeat, the last track stops when it ends

### Behaviour

The following were tuned against the device:

- long pressing play/pause (0.6 s) stops and rewinds
- a pressed button shows its `-hot` picture and acts on release
- previous and next move through the list and wrap at the ends
- one track, shuffle and repeat in the order dropdown follow the app's
  precedence; shuffle randomises previous, next and automatic advance
- stop after current stops when the track ends
- a skin's `*if` branches select on a track playing, a next track existing and
  the radio being on

### Formats

| container | tags | replaygain |
|---|---|---|
| FLAC | vorbis comments | `REPLAYGAIN_*` |
| MP3 | ID3v2.3 / 2.4 | `TXXX:replaygain_*` |
| M4A / MP4 | `ilst` atoms (`©nam`, `©ART`, `©alb`, `©day`, `----`) | `----:com.apple.iTunes:replaygain_*` |
| OGG / Opus / WAV / WavPack / AIFF / DSF | via TagLib | vorbis comments |

Embedded artwork is read from the same containers (FLAC `PICTURE`, MP3 `APIC`,
MP4 `covr`) and shown on the now playing screen; without artwork the skin's own
placeholder is used. Files carrying ReplayGain get a Web Audio gain stage.

## Skin rendering

### Folders and packages

A skin is a folder containing `skindef.txt`, or a `.fbskin` package. A package
is a zip whose entries are stored, not compressed; it is read into memory and
served from there, never written to disk. A single wrapper folder inside the
package is skipped.

Both can be open at once: open a folder, then a packaged subskin inside it, and
the list merges them without duplicates.

### Live reload

After a file in the skin folder changes, switching skins shows the new version
without a restart.

### Built-in skins

`White Skin` and `Black Skin` are always listed, white by default. Pictures a
skin lacks come from the built-in package.

### Layout files

`skindef.txt` lists the layouts, each pointing at a `.txt` describing elements.
If the preview is empty, check the skin and layout counts in the header first;
usually the skin lists no layout.

### Layout elements

- elements: `rect`, `line`, `label`, `image`, `art`, `pos`, `btn`
- branches: `*if` / `*elseif` / `*else` / `*end`
- button actions: `playnpause`, `skipback`, `skipnext`, `stop`, `play`,
  `pause`, `shuffle`, `repeat`, `stopaftercurrent`, `menu`, `onetrack`
- a `[position]` draws the knob and bar pictures the skin names; when the skin
  names none, nothing is drawn

### Text styles

- `[font-x]`, `[color-x]` and `[rgb-r,g,b]` colour the text that follows; a
  skindef font's own bold and italic take precedence; labels naming no font fall
  back to `genericfont`
- `[b]` uses weight 500 (Roboto Medium) and 700 is left to Bold, measured from
  device screenshots: 2.0 px of stroke, 3.0 px for Bold
- label type starts at 0.81 of the label box height and shrinks until the text
  fits; the figure comes from comparing rendered widths with a device screenshot
  at the same scale
- templates open a style run with `[b]`/`[i]` and close it with `[-b]`/`[-i]`
  anywhere in the label
- placeholders such as `%title%` are filled from the tags that were read; the
  data set is chosen by the label's own `[infosource-nextplaying]`
- the canvas is painted with the skin's `backgroundcol`, so a layout that does
  not cover it never shows the page colour; layout colour names are short forms
  of the skindef keys, `background` resolving to `backgroundcol`

### Title formatting

Title formatting is evaluated by `web/tf.js`, a common subset checked against
[titleformat-rs](https://github.com/ystreet/titleformat-rs) and the reference
document: around sixty functions, `[...]` conditional sections, `'` quoting,
`$puts`/`$get` and the truth rules. Anything it cannot parse falls back to the
sample text.

## Status

Written with AI assistance - the code, the layouts it renders and this document. The
feature set is frozen: bug reports that come with a way to reproduce them are
welcome, new features are not planned.

## Building

### Dependencies

A C++20 compiler is required. TagLib comes from MSYS2:

```sh
pacman -S mingw-w64-ucrt-x86_64-taglib
```

### Script

```sh
bash build.sh                 # build into build/ only
bash build.sh /c/Tools        # build, then copy to that folder
bash build.sh 'D:\bin'        # forward or back slashes both work
bash build.sh --help
```

The destination is an argument; nothing is hard coded. The script locates the
MSYS2 toolchain itself and runs from the repository root.

### Manual build

```sh
windres page.rc -O coff -o build/page_res.o
g++ -std=c++20 -O2 -DTAGLIB_STATIC -static -o build/fbsv.exe viewer.cpp build/page_res.o \
    -lws2_32 -lshell32 -lole32 -luuid -lz \
    /ucrt64/lib/libtag.a /ucrt64/lib/libz.a
```

### Resources

The page and its assets are compiled into the resource section:

| resource | file |
|---|---|
| `PAGE_HTML` | page.html |
| `APP_CSS` | app.css |
| `TF_JS` | tf.js |
| `APP_JS` | app.js |
| `ROBOTO_*` | the six woff2 subsets |
| `APP_ICON`, `APP_ICON_PNG`, `BRAND_PNG` | icon.ico, icon.png, brand.png |
| `DEFAULT_BLACK`, `DEFAULT_WHITE` | the built-in skin packages |

`load_web_assets()` fills a table from `WEB_ASSETS` through `read_resource()`
(`FindResource`/`LoadResource`); `serve_web_asset()` answers `/`, `/app.css`,
`/tf.js`, `/app.js` and `/fonts/*` from that table. Adding an asset takes three
changes: the file in `web/`, one `RCDATA` line in `page.rc`, and one row in
`WEB_ASSETS`.

## Settings file

`fbsv.ini` next to `fbsv.exe` carries what the command line cannot: interface
language and theme, the simulated screen, and which subskin shape to prefer. The
program only reads it, never writes, so it survives upgrades. Copy
[`fbsv.ini.example`](fbsv.ini.example) to `fbsv.ini` and uncomment what you need - the template is the
reference, reproduced here:

```
# fbsv settings. Keep this file next to fbsv.exe as plain fbsv.ini.
# Lines are "key = value"; # and ; start a comment. The program never writes here.

# ---- interface ----
#lang  = zh                     ; zh | en, default follows the system
#theme = auto                   ; auto | dark | light

# ---- preview ----
#dev    = auto                  ; auto | 1080x1920
#status = auto                  ; auto | 74
#bar    = 1                     ; 1 | 0

# ---- startup ----
#port   = 17800
#single = off                   ; off = hand the file to a running instance
#open   = on                    ; open a browser on start
#debug  = off
#top    = off

# ---- preferred subskins, most wanted first ----
# A subskin is shaped for a screen, so entries are shapes, not names.
# The first entry that has a subskin close enough wins; with nothing matching,
# the skin's first subskin is used. ratio from the skin: WxH declaration.
#layout = 9:16
#layout = 4:3
#tolerance = 15                 ; percent; how close counts as the same shape
```

Command line flags win over the file, so a one-off `--single` does not need an edit.

## Files

```
viewer.cpp       server, tag readers, session state, argument handling
page.rc          resource list, icon and version block
app.manifest     execution level and DPI settings
web/page.html    page markup
web/app.css      styles
web/tf.js        title formatting evaluator
web/app.js       renderer: parsing, drawing, interaction, playback
web/fonts/       Roboto subsets and licence
assets/          icon, header mark, built-in skin packages
build/           build output, not tracked
build.sh         build script
```

`web/` is served; `assets/` is compiled in only.

## Notes

- the server listens on `127.0.0.1` only
- audio tags, artwork and gains come from TagLib; playback is the browser's job,
  so what plays depends on what it can decode
- playlists (`.m3u`, `.m3u8`, `.pls`) are read directly: one path per line,
  resolved against the list, `#` starting a comment
- `.fbskin` packages are read into memory; entries must be stored, not compressed
- title formatting is a subset; anything it cannot parse falls back to the sample
  text
- with a Chromium-based default browser the page is opened with
  `--autoplay-policy=no-user-gesture-required`, so the first play needs no click
- when the program runs elevated, a browser that is not may fail to reach the
  address; starting it normally avoids that
