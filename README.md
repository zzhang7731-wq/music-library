# Royalty-Free Music Library

A curated collection of royalty-free background music for video production.
All tracks sourced from [Mixkit](https://mixkit.co/).

## Categories

| Directory | Category | Use Case | Tracks |
|-----------|----------|----------|--------|
| `corporate-tech/` | Corporate / Tech | Product intros, tech demos | 12 |
| `ambient-calm/` | Ambient / Calm | Voiceover background, slow scenes | 12 |
| `upbeat-energetic/` | Upbeat / Energetic | Feature highlights, transitions | 12 |
| `piano-acoustic/` | Piano / Acoustic | Emotional storytelling, outros | 12 |
| `cinematic-epic/` | Cinematic / Epic | Openings, dramatic reveals | 12 |

## Usage

```bash
git clone https://github.com/zzhang7731-wq/music-library.git
cd music-library

# Browse a category
ls corporate-tech/

# Use in FFmpeg
ffmpeg -i video.mp4 -i music-library/corporate-tech/105.mp3 \
  -filter_complex "[1:a]volume=0.3[bgm]" -map 0:v -map "[bgm]" \
  -c:v copy -shortest output.mp4
```

## Metadata

`index.json` contains track metadata (ID, duration, file size, category) for programmatic selection.

## License

All tracks from [Mixkit](https://mixkit.co/) under the Mixkit Free License:
- ✅ Commercial use allowed
- ✅ No attribution required
- ❌ Cannot resell tracks as standalone files

Full terms: https://mixkit.co/license/
