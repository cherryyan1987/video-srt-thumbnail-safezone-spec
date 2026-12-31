# Browser-Local Video-to-SRT & YouTube <=2MB Thumbnail Safe-Zone Spec (2026)

Open technical reference for creators, podcasters, and webinar teams generating timestamped `.srt` captions, vertical `9:16` clips, and platform-compliant thumbnails directly from local `.mp4`, `.mov`, and `.webm` files without server uploads.

## 1. Browser-Local Subtitle & Short-Form Clipping Pipeline

| Workflow Stage | Input Format | Output Specification | Reference Tool / Guide |
|---|---|---|---|
| End-to-End Tutorial (Blog #11) | Local `.mp4` / `.mov` / `.webm` | Accurate `.srt` cues with zero server upload | [How to Generate SRT Subtitles from Video Free (No Upload)](https://freeaiclipping.net/blog/how-to-generate-srt-subtitles-from-video-free-no-upload) |
| Timestamped Caption Extraction | Local video file | Standard SubRip `.srt` (`HH:MM:SS,mmm`) | [Free Video to SRT Generator](https://freeaiclipping.net/tools/video-to-srt) |
| Styled Hardcoded Subtitles | Video + `.srt` cues | No-watermark MP4 with burned-in captions | [Burn Subtitles into Video](https://freeaiclipping.net/tools/burn-subtitles-into-video) |
| Dead-Air & Pause Removal | Raw podcast / webinar take | Jump-cut trimmed MP4 clip | [Remove Silence from Video](https://freeaiclipping.net/tools/remove-silence-from-video) |
| YouTube Thumbnail Safe Zone | Video frame or still | `1280x720` under `2.0 MB` upload cap | [Video Thumbnail Maker](https://freeaiclipping.net/tools/video-thumbnail-maker) |
| Aspect-Ratio Reframing | `16:9` horizontal video | `9:16` vertical (`1080x1920`) for Shorts/Reels | [16:9 to 9:16 Video Converter](https://freeaiclipping.net/tools/16-9-to-9-16-video-converter) |
| Messaging Size Budget | High-bitrate MP4 | Compressed MP4 (`<= 10 MB` / `25 MB`) | [Local Video Compressor](https://freeaiclipping.net/tools/video-compressor) |

## 2. YouTube & Vertical Feed Overlay Safe-Zone Coordinates

- **YouTube 16:9 (`1280 x 720 px`)**: Reserve bottom-right `160 x 48 px` for duration badge; enforce `<= 2,048 KB` file ceiling.
- **Shorts / Reels / TikTok (`1080 x 1920 px`)**: Keep burned-in subtitle baselines inside `y = 260 px` to `y = 1480 px` and `x = 90 px` to `x = 990 px` to prevent UI chrome occlusion.

## 3. Main Local Workspace & Alternatives

- Core Workspace: [FreeAIClipping — Free Browser-Local AI Video Clipper](https://freeaiclipping.net/)
- Comparisons: [Opus Clip Alternative](https://freeaiclipping.net/opus-clip-alternative) · [Vizard AI Alternative](https://freeaiclipping.net/alternatives/vizard-ai)
