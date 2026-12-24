---
license: mit
task_categories:
- text-classification
- automatic-speech-recognition
tags:
- youtube
- youtube-transcript
- youtube-mp3
- youtube-mp4-1080p
- youtube-heatmap
- rag
- whisper
- n8n
- apify
- jistudio
pretty_name: YouTube MP3, 1080p MP4, Transcripts & Heatmap Dataset (2026)
size_categories:
- n<1K
---

# YouTube MP3, 1080p MP4, Transcripts & Viral Heatmap Dataset (2026)

Public verified sample dataset (**3 extraction records**) generated with [`jistudio/youtube-transcript-scraper`](https://apify.com/jistudio/youtube-transcript-scraper) — zero-login Android InnerTube extraction running at **256 MB RAM** with cross-IP Apify Storage MP3/MP4 download links (no `googlevideo.com` 403 errors).

## Quick Links & 10 Ready-to-Run 1-Click Presets
- **Main All-in-One Actor:** https://apify.com/jistudio/youtube-transcript-scraper
- **MP3 & Audio:** [192kbps MP3 Downloader](https://console.apify.com/actors/tasks/xgoWMcvZvdpSHhQTv) · [YouTube to MP3 Converter](https://console.apify.com/actors/tasks/x45HJ24oCFV7nsfmv) · [YouTube Music + Lyrics + MP3](https://console.apify.com/actors/tasks/A5ZRzgDIvWPzGIC1S)
- **HD Video & Streams:** [1080p HD MP4 Downloader](https://console.apify.com/actors/tasks/yKOh8wnVr8U3l36Od) · [Video + MP3 + Transcript Bundle](https://console.apify.com/actors/tasks/rODGKm1qcOBqEXUfX) · [4K Stream URLs Extractor](https://console.apify.com/actors/tasks/1LsbTRPiegyfC2Jex)
- **Transcripts, Subtitles & Search:** [Transcript, SRT & Heatmaps](https://console.apify.com/actors/tasks/DBgWX0u8GJ1Vrg83I) · [Batch Transcripts for AI RAG](https://console.apify.com/actors/tasks/PEa2aSydqqeFfFZbu) · [Multi-Lang Captions & Subtitles](https://console.apify.com/actors/tasks/8JsnHV08tuuCb29dS) · [YouTube Search Results Scraper](https://console.apify.com/actors/tasks/9c01EWclCKfIiaA57)

## Python Quickstart (Transcripts, Heatmaps & 192k MP3)
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("jistudio/youtube-transcript-scraper").call(run_input={
    "mode": "transcript_and_heatmap",
    "videoUrls": ["https://www.youtube.com/watch?v=dQw4w9WgXcQ"],
    "preferredLanguage": "en",
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["title"], "| words:", item["transcriptWordCount"], "| peaks:", item["goldenPeaks"][:2])
```

## n8n / cURL HTTP Trigger (192k MP3 or 1080p MP4)
```bash
curl -X POST "https://api.apify.com/v2/acts/jistudio~youtube-transcript-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode":"video_download","downloadFormat":"audio_mp3","videoUrls":["https://www.youtube.com/watch?v=dQw4w9WgXcQ"]}'
```

## Dataset Files Included
- `data.jsonl` & `data.csv` — full verified extraction schemas (`transcriptText`, `srtSubtitles`, `goldenPeaks`, `shortsOptimalAudioHook`, `downloadUrl`)
- `dataset-metadata.json` — Croissant / schema metadata
