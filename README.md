# ClipForge

A lightweight Windows desktop clipping studio for YouTube & Twitch VODs — built by **ToolCraft Lab**.

Grab exact timestamp segments from long YouTube and Twitch streams in up to **4K (2160p)** quality without downloading the entire multi-hour VOD. Built to remove a real editing bottleneck: waiting forever for a massive stream file just to cut a 30–60 second clip for YouTube Shorts, TikTok, Instagram Reels, or CapCut.

---

## Features

- **Exact timestamp clipping** — Enter `HH:MM:SS` start and end times and ClipForge downloads and trims only that segment.
- **Up to 4K, CapCut-ready MP4** — Choose any resolution up to 2160p (4K). ClipForge inspects codecs with `ffprobe` and remuxes or converts to `H.264 + AAC` so clips drop straight onto your timeline without unsupported-format errors.
- **Zero-setup tool manager** — Automatically detects `yt-dlp` and `FFmpeg` if they are already on your PC, or downloads them into its own local tools folder in one click. Includes one-click `yt-dlp` updates.
- **Browser cookie support** — Use cookies from Firefox, Chrome, Edge, or Brave (or an exported `cookies.txt` file) for age-restricted or login-required videos.
- **Built-in update checker** — Alerts you inside the app whenever a new release drops.
- **Instant cancel & cleanup** — Stop any active download immediately with full process cleanup and temporary file removal.
- **Self-contained Windows installer** — Ships with the .NET 8 runtime bundled (`win-x64`) via Inno Setup. Nothing extra to install.

---

## Download & Installation (Windows 10/11, 64-bit)

1. Go to the **[Latest Release](https://github.com/mhmd-ahsan/ClipForge-Releases/releases/latest)** and download **`ClipForge.zip`**.
2. Extract the ZIP archive and run the installer.
3. Launch **ClipForge**. On first run, if `yt-dlp` or `FFmpeg` are missing on your system, click **Install Required Tools Automatically**.

---

## Free vs Pro

| Feature | Free | ClipForge Pro (Lifetime) |
| :--- | :---: | :---: |
| Timestamp section clipping | ✅ | ✅ |
| Video quality up to 4K (2160p) | ✅ | ✅ |
| CapCut-ready H.264 + AAC output | ✅ | ✅ |
| Daily clip limit | **5 clips / day** | **Unlimited** |
| Priority updates & support | ❌ | ✅ |

You can unlock Pro anytime with a one-time lifetime license key in **Settings → ClipForge Pro License**.

---

## Settings & Troubleshooting Tips

### Browser Cookies
Leave **Browser cookies** on **`None (no login)`** for normal public videos. Only change it when a video requires sign-in or age verification.

> **Important:** If you select **Chrome, Edge, or Brave** while that browser is open, Windows locks its cookie database and the download will fail with *"Could not read browser cookies."*
> **Fix:** Either switch back to **None**, close the browser completely before downloading, use **Firefox**, or export a `cookies.txt` file (using an extension like *Get cookies.txt LOCALLY* while logged into YouTube) and select it in Settings.

### Output Folder & Tools
- **Output folder:** Set your preferred save location once in **Settings → Output folder**.
- **Required tools:** If `yt-dlp` or `FFmpeg` ever need updating after a YouTube change, open **Settings → Update yt-dlp**.

---

## Support & Bug Reports

- **Report a bug or request a feature:** [Open an Issue](https://github.com/mhmd-ahsan/ClipForge-Releases/issues)
- **Support ongoing updates:** [Patreon](https://www.patreon.com/StreamCutterPro/join)

---

## Acknowledgements & Disclaimer

ClipForge is powered by [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org/).

**Disclaimer:** ClipForge is built for clipping your own streams/VODs or content you have permission from the rights holder to download and edit. Please respect YouTube's and Twitch's Terms of Service and copyright rules.
