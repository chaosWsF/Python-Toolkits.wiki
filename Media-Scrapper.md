_Under development_

## About `ffmpeg`

**Convert to GIF with `ffmpeg`**:
- Use `ffmpeg` to convert the video file (e.g., `clip.mp4`) to a GIF.
- This complex filter creates optimized GIFs:
  ```bash
  ffmpeg -i clip.mp4 -vf "fps=10,scale=320:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" -loop 0 output.gif
  ``` 

**Convert Apple unsupported format into mp4**:
```bash
ffmpeg -i "yourfile.mkv" -c:v libx264 -preset medium -crf 23 -c:a aac "output.mp4"
```

The H.264 codec requires dimensions that are divisible by 2, and if your video has an odd height or width, 

```bash
ffmpeg -i input.webm -vf "pad=1374:848:0:0" -c:v libx264 -c:a aac output.mp4
```

**Combine video and audio**:
```bash
ffmpeg -i "input_video.mp4" -i "input_audio.mp3" -c:v copy -c:a aac -map 0:v:0 -map 1:a:0 "output.mp4"
```

