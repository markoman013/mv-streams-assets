# MV Streams Formatters

Custom stream formatters for [AIOStreams](https://github.com/Viren070/AIOStreams), made for Nuvio and Stremio and tested on Android TV, Google TV, Android and iOS.

| Formatter | Style | Folder |
|---|---|---|
| **MV BW Formatter** | Lowkey, monochrome text symbols | [`mv-bw-streams-formatter`](./mv-bw-streams-formatter) |
| **MV Emoji Formatter** | Real emoji icons | [`mv-emoji-streams-formatter`](./mv-emoji-streams-formatter) |

## Install

**Easiest:** install from the AIOStreams Community page. Updates arrive automatically.

- [MV BW Formatter on AIOStreams Community](https://community.aiostreams.org/i/mq5hf1aj96/mv-formatter)

**Manually:** open the formatter's `.json` file, copy the `name` and `description` values, and paste them into AIOStreams under **Formatter → Custom**. You can also use it with other addons that allow formatters outiside of AIOStreams. 

## What it shows

**Name line:** stream type, cache status, library/preload status, resolution and quality.

```
⚡☁️   1080ᴘ   WEB-DL
```

**Description lines:**

| Line | MV BW icon | Shows |
|---|---|---|
| Title | ✎ | Title, country, season/episode |
| Video | ✦ | HDR / DV / IMAX tags, codec |
| Audio | ♫ | Audio tags and channels |
| Size | ◈ | File size, folder size ❖, bitrate |
| Languages | ⛿ | Audio languages and subtitles (forced, SDH, dub marked) |
| Edition | ☆ | Director's Cut, Extended, IMAX, SeaDex best release and more |
| Source | » | Addon, release group, P2P seeders ❦ |
| Message | ℹ | Notes from the addon |

Lines with nothing to show are hidden.

## Name line icons

| Icon | Meaning |
|---|---|
| ⚡ | Cached on your debrid service |
| ⏳ | Not cached yet |
| 🏴‍☠️⁽ᵖ²ᵖ⁾ | P2P torrent |
| 🌐⁽ʷᵉᵇ⁾ | Direct web link |
| ☁️ | Already in your debrid library |
| 🔄 | Preloading |
| ⬇️ | Needs downloading first |

## Versions

Each formatter has its own `CHANGELOG.md` with the changes in every version.
