# Base64 Playlist Decoder

A clean, client-side web utility for decoding Base64-encoded posts, playlists, and media links.

Everything runs entirely in your browser — no data is uploaded.

## Features

- Decodes standard and URL-safe Base64
- Encodes any text (UTF-8) to Base64, with an optional URL-safe mode
- Handles whitespace, line breaks, and missing padding
- Extracts all HTTP/HTTPS links from decoded content
- Detects audio, video, YouTube playlists, and Spotify links
- Download decoded text or generate an M3U playlist from found links
- Auto-decode as you type/paste
- Dark, responsive UI

## Usage

1. Open `index.html` in any modern browser (or host the repo on GitHub Pages).
2. Paste a Base64 string.
3. Click **Decode** (or just paste — it auto-decodes).
4. View the decoded text and any extracted links.
5. Copy, download as `.txt`, or export found links as an `.m3u` playlist.

## GitHub Pages

Enable GitHub Pages in the repo settings (Settings → Pages → Deploy from branch → `main` / root) to host it live.

## License

MIT — free to use and modify.

## WygVerify

Standalone multi-line IPTV account checker.

- Paste multiple lines (full URLs or `server user pass`)
- Check Live runs the relay and builds a report
- Only successful (Active) accounts are kept
- Download or copy the report

Live: https://wyglaf.com/wygverify/  
Source: `wygverify.html`
