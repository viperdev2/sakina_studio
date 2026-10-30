# Sakina Studio

A single-file, in-browser tool that turns black-background Quran clips into calm, TikTok-ready reels. Drop in your Quran clips and some nature backgrounds, and it generates several reels in one go.

No install, no server, no account. Everything runs locally in your browser.

## How it works

1. **Add Quran clips**: videos with a black background. The black is removed (chroma-keyed) so only the text stays.
2. **Add backgrounds**: nature, sea, sky, rain, etc. Each reel picks one at random.
3. **Tweak the settings** while watching the live preview.
4. **Create reels**: each reel is rendered in real time, then you can preview, download, or share it (or download all).

## Features

- Black removal with adjustable cleanup and text brightness
- Batch creation of up to 100 reels with shuffled clip/background pairings
- Formats: TikTok 9:16 (1080×1920 or 720×1280) and square 1:1 (1080×1080)
- Text size, position, and background darkening controls
- Optional watermark (e.g. `@yourname`)
- Fade in / fade out
- Keep the original recitation audio
- Ambient sound generated in the browser (rain, fire, wind, ocean waves) or your own audio file
- Real MP4 export (H.264 + AAC) in supported browsers, with a MediaRecorder fallback
- Live WebGL preview

## Usage

Download `sakina-studio.html` and open it in **Chrome or Edge** (desktop recommended), or host it with GitHub Pages.

A status chip at the top shows which export mode your browser supports (true MP4, or WebM only).

> Rendering runs in real time, so **keep the tab open and visible** until the reels finish.

## Requirements

- A browser with WebGL2 support
- For true MP4 files: WebCodecs (recent Chrome or Edge). Other browsers fall back to MediaRecorder, which may produce WebM.
- An internet connection on first load for the font and MP4 library (see Privacy)

## Privacy

Your files never leave your device. The tool makes no network requests of its own, has no analytics, and stores nothing (no cookies, no local storage).

Two external resources are loaded when the page opens:

- the Amiri and Figtree fonts from Google Fonts
- [`mp4-muxer`](https://github.com/Vanilagy/mp4-muxer) (pinned to v5.2.1) from jsDelivr, used to build MP4 files

If the MP4 library can't load, the tool still works using the MediaRecorder fallback.

## Notes

- No videos or audio are bundled. Use only recitations and backgrounds you have the right to use.
- Long clips and high resolutions take longer, since each reel is rendered at its real duration.
