_Under development_

## About `ffmpeg`

**Convert to GIF with `ffmpeg`**:
- Use `ffmpeg` to convert the video file (e.g., `clip.mp4`) to a GIF.
- This complex filter creates optimized GIFs:
  ```bash
  ffmpeg -i clip.mp4 -vf "fps=10,scale=320:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" -loop 0 output.gif
  ``` 
