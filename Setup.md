# Setup Guide

## Python Environment
- Install `Python>=3.9`.
- Use `requirements.txt` for Python packages:
  ```bash
  pip install -r requirements.txt
  ```

## System Prerequisites
- **ffmpeg**: Essential for video processing in `video_scrapper`.
  - **macOS**:
    ```bash
    brew install ffmpeg
    ```
  - **Windows**:
    ```bash
    winget install Gyan.FFmpeg
    ```
  - Check version: `ffmpeg -version` (6.0+ recommended).

## Troubleshooting
- If `yt-dlp` fails with "ffmpeg not found," ensure `ffmpeg` is in your PATH.
