# notapples


Small tools for a nicer web. I build a Windows media downloader and browser userscripts for people who prefer a graphical interface and want to know who owns the channels they watch.

[![Download yt-dlp Desktop](https://img.shields.io/badge/Download-yt--dlp%20Desktop%20(Windows)-2ea44f?style=for-the-badge)](https://github.com/notapples/ytdlp-desktop/releases/latest/download/YtDlpDesktop-win-x64.zip) [![Install Frontend Redirect](https://img.shields.io/badge/Install-Frontend%20Redirect-2ea44f?style=for-the-badge)](https://raw.githubusercontent.com/notapples/frontend-redirect/main/frontend-redirect.user.js) [![Install Telegram Channel Downloader](https://img.shields.io/badge/Install-Telegram%20Channel%20Downloader-2ea44f?style=for-the-badge)](https://raw.githubusercontent.com/notapples/telegram-channel-downloader/main/telegram-channel-downloader.user.js) [![Install Who Owns YouTube?](https://img.shields.io/badge/Install-Who%20Owns%20YouTube%3F-2ea44f?style=for-the-badge)](https://raw.githubusercontent.com/notapples/Who-Owns-YouTube/main/who-owns-youtube.user.js)

## Which tool do I need?

**[yt-dlp Desktop](https://github.com/notapples/ytdlp-desktop)** — a Windows GUI for downloading videos, audio, playlists and clips, recording livestreams and saving image galleries. [Get the Windows x64 ZIP](https://github.com/notapples/ytdlp-desktop/releases/latest), extract it and run `YtDlpDesktop.exe`.

**[Telegram Channel Downloader](https://github.com/notapples/telegram-channel-downloader)** — a userscript (recommended: [Violentmonkey](https://violentmonkey.github.io/), open source; also works with Tampermonkey) for saving selected channel attachments to a ZIP in Telegram Web K. [Install and choose file types](https://github.com/notapples/telegram-channel-downloader#install).


**[Frontend Redirect](https://github.com/notapples/frontend-redirect)** — a userscript (recommended: [Violentmonkey](https://violentmonkey.github.io/), open source; also works with Tampermonkey) that redirects popular sites to privacy-friendly frontends. [Install](https://raw.githubusercontent.com/notapples/frontend-redirect/main/frontend-redirect.user.js)

**[Who Owns YouTube?](https://github.com/notapples/Who-Owns-YouTube)** — a userscript (recommended: [Violentmonkey](https://violentmonkey.github.io/), open source; also works with Tampermonkey) that shows a warning triangle beside YouTube channel names when a channel has documented corporate ownership, private-equity backing, a minority investment, a creator buyout, or revenue licensing, with sourced details on hover or click. [Install](https://raw.githubusercontent.com/notapples/Who-Owns-YouTube/main/who-owns-youtube.user.js)

## Frequently asked questions

### Can I save just the first minute of a video on Windows?

Use [Clip… in yt-dlp Desktop](https://github.com/notapples/ytdlp-desktop#download-a-clip). You need FFmpeg and FFprobe. Some sources transfer extra data.

### Which projects run in my browser?

Frontend Redirect opens supported links in alternative frontends. Telegram Channel Downloader works in a desktop browser with Web K and respects channel saving restrictions. Who Owns YouTube? marks YouTube channels with documented ownership deals. All need a userscript manager.

### How can I tell if a YouTube channel is owned by a company or private equity?

Install Who Owns YouTube? with [Violentmonkey](https://violentmonkey.github.io/) (recommended, open source) or Tampermonkey. It marks 366 channels with documented ownership, investment, buyout, or revenue-licensing deals and shows the party, deal type, date, and sources. No triangle means no documented deal in its list, not proof of independence.

## Licenses

[yt-dlp Desktop](https://github.com/notapples/ytdlp-desktop/blob/main/LICENSE) and [Frontend Redirect](https://github.com/notapples/frontend-redirect/blob/main/LICENSE) use MIT. No separate license is specified here or for Telegram Channel Downloader.
