# foobar2000 mobile Skin Viewer

[English](README.md) | [简体中文](README.zh.md)

A single-file Windows previewer for foobar2000 mobile skins. Point it at a skin
folder or a `.fbskin` and it renders the layouts in the browser, with playback
driving the labels so they show real values.

## What it does

- Opens a skin folder or a packaged `.fbskin`; several skins can be loaded at once
  and switched in the header
- Renders the way the device does: UTF-16 subskins, template tags
  (`$if`, `$if2`, `$if3`, `$ifgreater`, `$len2`, `$left`, `$upper`, `$caps`, ...),
  named colours and fonts, artwork, seek bar, buttons, and `*if` branches
- Lists every layout with its canvas size and previews it at native scale
- Plays an `.m3u8` playlist, so title, artist, album, artwork and bitrate come from
  real files instead of placeholders
- Reloads when the skin changes - per-file stamps, so only the picture that changed
  is fetched again
- Drag and drop: audio onto a row inserts it there, onto the page appends; a
  `.fbskin` opens as a skin
- Two UI languages, light and dark page theme, and a few built-in skins for testing

## Quick start

```
fbsv.exe                        the folder it sits in, plus the built-in skins
fbsv.exe <skin folder>
fbsv.exe <skin.fbskin>
fbsv.exe <folder> <list.m3u8>
```

## Options

```
--no-open    serve only, no browser
--single     do not start while another copy is running
--top        keep the console above other windows
--debug      append ?debug to the address that is opened
```

## The page

```
header     open skin folder | open package | skin | layout | status | language | theme
bar        open audio | open playlist | transport | seek | clocks | order | repeat
sidebar    the playlist, one row per track
preview    the skin, scaled to fit
```

## What it does not do

- It is not a player: audio is decoded to drive the skin, but there is no library,
  no tagging, no output device selection
- It approximates the device; it is not an emulator, and some device-only behaviour
  is not modelled
- Windows only

## Build

`bash build.sh` under MSYS2 / mingw-w64. Output is `build/fbsv.exe`; the version
string comes from the newest git tag.
