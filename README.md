# FFmpeg File Conversion Cheatsheet

Quick reference for common FFmpeg conversion commands.

## Image Conversions
```bash
ffmpeg -i input.png output.jpg
ffmpeg -i input.heic output.jpg
ffmpeg -i input.webp output.png
ffmpeg -i input.bmp output.png
```

## Video to Audio
```bash
ffmpeg -i input.mp4 -vn output.mp3
ffmpeg -i input.mov -vn -ar 44100 output.wav
ffmpeg -i input.mkv -vn -acodec libmp3lame output.mp3
```

## Audio Conversions
```bash
ffmpeg -i input.flac output.mp3
ffmpeg -i input.wma output.mp3
ffmpeg -i input.m4a output.wav
ffmpeg -i input.ogg output.mp3
```

## Compress Images
```bash
ffmpeg -i input.png -compression_level 9 output.png
ffmpeg -i input.jpg -q:v 2 output.jpg
```

---

Don't want to use the command line?

Try our free web tool: [FileConvertTool](https://fileconverttool.com) — 30+ formats, no signup, no watermarks.
