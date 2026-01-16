## Setup

1. Run `get_secret_key.py` to generate a key.
2. Create `.env` with:
   ```
   FLASK_SECRET_KEY=your_key_here
   FLASK_PORT=5000
   ```
3. Run: `python video_scrapper/app.py`

## About yt-dlp

### Update

If you install it with pip, then 

```bash
pip install -U "yt-dlp[default,curl-cffi]"
```

### Usage Examples

Embed subtitles: 

```bash
yt-dlp -f "bestvideo+bestaudio" --merge-output-format mp4 --embed-subs --sub-langs en <URL>
```

- `--embed-subs`: Downloads the subtitles (if available) and embeds them into the final MP4 file during merging. The separate subtitle file is automatically deleted afterward (clean and efficient).
- `--list--subs`: List all available subtitle languages.
- `--sub-langs en`: Specifies English subtitles. Change to your preferred language code (e.g., `fr` for French, `de` for German). Use `--sub-langs all` for all available languages, or `--sub-langs "en,fr,zh-CN"` for multiple.
- `-f "bestvideo+bestaudio" --merge-output-format mp4`: Forces FFmpeg to remux (not re-encode) into MP4 where possible, or fall back gracefully.

For auto CC, 

```bash
yt-dlp -f "bestvideo+bestaudio" --merge-output-format mp4 --embed-subs --write-auto-subs --sub-langs en <URL>
```

## Using yt-dlp+aria2c for m3u8

`yt-dlp <m3u8_URL> --downloader aria2c --downloader-args "-c -j 16 -x 16"`

Handling miscellaneous outputs from aria2 via 

`yt-dlp <m3u8_URL> --downloader aria2c --downloader-args "-c -j 12 -x 1 --summary-interval=1 --console-log-level=info"`

If cookies are required, 

`yt-dlp <m3u8_URL> --cookies-from-browser firefox --downloader aria2c --downloader-args "-c -j 16 -x 8"`

For live stream, 

`yt-dlp --downloader ffmpeg --hls-use-mpegts <m3u8_URL>`

### Tools

1. Tried formatting outputs of YoutubeDL in `deprecated/download_m3u8.py`
2. Added `app.py` built by Flask as webUI that 
   + Run `get_secret_key.py` to get secret key
   + Record `FLASK_SECRET_KEY` and `FLASK_PORT` in `.env`
   + has a bar of the download progress and the percentage of downloaded part
   + has a log section to catch exception and other outputs, enumerating them (1,2,3,...)
   + has a input bar to accept aria2c arguments
   + makes a folder for downloaded files under ~/Downloads/Videos, which needs to check folder existence
3. Added `simple_downloader.py` for batch downloading with provided list of links
