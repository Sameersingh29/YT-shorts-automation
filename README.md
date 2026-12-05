# 🎬 YT Shorts Automation

Fully automated, $0/month pipeline that turns long-form podcasts into viral YouTube Shorts — AI clip selection, captions, thumbnails, and daily uploads via GitHub Actions.

## How It Works

1. Downloads podcast videos from Google Drive
2. Transcribes with word-level timestamps (faster-whisper)
3. Picks the best moments with Gemini (viral + informative mix)
4. Crops to 9:16 with Hormozi-style animated captions (FFmpeg)
5. Generates thumbnails, titles, descriptions, hashtags
6. Uploads 1 clip/day at 7 PM IST + live analytics dashboard

Everything runs on free tiers: Gemini Flash, FFmpeg, faster-whisper, GitHub Actions, Drive (15 GB), YouTube Data API, GitHub Pages.

## Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/yt-shorts-automation.git
cd yt-shorts-automation
pip install -r requirements.txt
python scripts/setup_google_auth.py   # interactive auth wizard
```

Add `GEMINI_API_KEY=your_key` to `.env` ([get a free key](https://aistudio.google.com/app/apikey)).

Verify setup:

```bash
python scripts/check_apis.py          # all APIs & credentials
python scripts/check_drive_access.py  # Drive folder access
```

Then:

```bash
python process_video.py               # process first video
python upload_clip.py --slot morning  # upload a clip
```

> **Two-account note:** Downloads use a service account (share the source folder with it). Uploads use your YouTube OAuth account — share the queue folder (Editor) with that account if it differs from your Drive account.

## Deploy to GitHub Actions

Add these repo secrets (`Settings → Secrets → Actions`): `GOOGLE_SERVICE_ACCOUNT_JSON`, `GEMINI_API_KEY`, `YOUTUBE_CLIENT_SECRET_JSON`, `YOUTUBE_REFRESH_TOKEN`, `DRIVE_SOURCE_FOLDER_ID`, `DRIVE_QUEUE_FOLDER_ID`.

Workflows run automatically: **Process Video** every 3 days, **Upload Clip** daily at 7 PM IST (13:30 UTC).

## Output Format

1080×1920 vertical, blurred background fill, word-by-word pop captions (Montserrat Extra Bold), 30–45s clips.

## Troubleshooting

| Error | Fix |
|---|---|
| "All videos processed" | Old failed run — clear `data/processed_videos.json` |
| `storageQuotaExceeded` | Share queue folder (Editor) with your YouTube OAuth account |
| "File not found" (404) | Run `python scripts/check_drive_access.py`, share queue folder with the OAuth account |
| `invalid_scope` | Re-run `python scripts/setup_google_auth.py` (option 2) |
| `invalid_grant` (7-day expiry) | Publish the OAuth app in Google Cloud Console → re-run setup (option 2) → update `YOUTUBE_REFRESH_TOKEN` |

## License

MIT
