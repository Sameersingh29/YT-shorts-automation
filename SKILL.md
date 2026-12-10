---
name: yt-shorts-automation
description: Turns long-form podcast videos into scheduled YouTube Shorts — AI clip selection, Hormozi-style word-pop captions, thumbnails, SEO metadata, and one-click upload. Use when the user asks to turn a podcast or long video into Shorts/Reels, repurpose long-form video into short clips, or automate daily YouTube Shorts uploads.
when_to_use: |
  - "turn this podcast into Shorts", "clip this video", "make viral clips from my episode"
  - "repurpose a long video into short clips", "automate my Shorts posting"
  - "schedule daily YouTube Shorts uploads"
  - Do NOT use for: generating AI video from scratch, or editing video with no clip-selection goal
argument-hint: Provide a path to a local video file (or a Google Drive file ID), and optionally an output directory.
---

# YT Shorts Automation

Turns one long-form podcast video into up to 10 vertical 30–45s Shorts: the best
moments are selected by you (the agent), rendered locally with FFmpeg into
1080×1920 clips with animated word-pop captions, paired with thumbnails and SEO
metadata, then uploaded to YouTube from the buyer's own channel.

## Where each step runs

| Step | Runs on |
|---|---|
| Transcription | Agensi cloud (ElevenLabs Speech to Text) |
| Clip selection + metadata | You (the agent) — no LLM API key needed |
| Rendering, captions, thumbnails | **The buyer's machine** (Python + FFmpeg) |
| YouTube upload + scheduling | **The buyer's machine** using the buyer's own Google OAuth |

## Requirements — this skill runs locally on the buyer's machine

State and verify these before starting. Do not proceed past Step 0 without them.

1. **Python 3.10+** and **FFmpeg** compiled with `libass` and `gblur`
   (verify: `ffmpeg -filters | grep -E "ass|gblur"`).
2. Install Python deps: `pip install -r requirements.txt`
   (`faster-whisper` is only a fallback — not needed when the Agensi tool below is available).
3. **Font:** Montserrat ExtraBold at `templates/fonts/Montserrat-ExtraBold.ttf`
   (download from Google Fonts if missing).
4. **Disk:** ~3 GB free per 2-hour source video (temp video + clips are cleaned up afterwards).
5. **Google credentials (buyer-owned; Agensi cannot hold these):** only needed for the
   Drive download/upload and YouTube publish steps. Set per `.env.example`:
   `GOOGLE_SERVICE_ACCOUNT_JSON`, `YOUTUBE_CLIENT_SECRET_JSON`, `YOUTUBE_REFRESH_TOKEN`,
   `DRIVE_SOURCE_FOLDER_ID`, `DRIVE_QUEUE_FOLDER_ID`. Run `python scripts/setup_google_auth.py`
   (interactive wizard) to obtain YouTube OAuth credentials.
   If the buyer supplies a local video file and wants files delivered instead of uploaded,
   no Google credentials are required.
6. **Agensi MCP connection** for the transcription tool.
7. Install note: the skill folder must be named `yt-shorts-automation`
   (e.g. `~/.claude/skills/yt-shorts-automation/`) to match the `name` field.

## Agensi tools used

- **ElevenLabs Speech to Text** (`elevenlabs:v1.speech-to-text`) — word-level timestamps,
  speaker labels; accepts video files and YouTube links. ~$0.0048/min
  (a 2-hour podcast ≈ $0.58).
- Alternate if ElevenLabs is unavailable: **Fish Audio Transcribe Audio**
  (`fishaudio:speech-to-text`) — $0.0014/min, transcripts up to 60 min (chunk longer videos).
- Optional: if an Agensi text/LLM tool is available to you, you may delegate Step 3's
  scoring call to it using the same schema. The default path is agent-native (you score the
  clips yourself) and costs nothing.

## Workflow

### Step 0 — Verify environment

Check Python, FFmpeg filters, the caption font, and whether Agensi is connected.
Report anything missing and how to fix it before continuing.

### Step 1 — Get the source video

- Local file: use the given path.
- Google Drive: `python -c "from src.drive_handler import download_file; ..."` with
  `DRIVE_SOURCE_FOLDER_ID`, or `python process_video.py --video-id <DRIVE_ID>` for the
  full Drive→queue pipeline.

### Step 2 — Transcribe via Agensi

Call ElevenLabs Speech to Text on the video. You need **word-level timestamps**
(captions are word-pop animated, so plain sentence text is not enough).

Convert the tool's JSON into segments with `{start, end, text, words: [{start, end, word}]}`
and save as `temp/transcript.json` — this is the format `src/video_processor.py` expects.
Only the agent-native fallback below changes this step:

- **Fallback (no Agensi connection):** `python -c "from src.transcriber import transcribe; ..."`
  uses local faster-whisper (downloads a ~150 MB model on first run, CPU-only).

### Step 3 — Select clips (agent-native)

Split the transcript into 5 roughly equal chunks. From each chunk pick up to 2 clips
(10 per video), then deduplicate overlaps keeping the higher `viral_score + info_score`.

For every clip return exactly this JSON schema:

```json
{
  "clip_number": 1,
  "start_time": "00:12:34",
  "end_time": "00:13:12",
  "duration_seconds": 38,
  "type": "viral | informative | mixed",
  "viral_score": 8,
  "info_score": 6,
  "hook": "first 5-8 attention-grabbing words of the clip",
  "summary": "one-sentence description of the moment",
  "key_words": ["3-5 words to highlight in captions"],
  "suggested_title": "catchy title with emoji, max 80 chars"
}
```

Selection criteria:
- Duration 30–45 seconds, clips must not overlap, and each must be a self-contained
  moment that makes sense without context.
- Start at the natural beginning of a thought; end at a conclusion or punchline.
- **Viral:** hot takes, surprising revelations, emotional peaks, quotable statements.
- **Informative:** key insights, actionable advice, unique perspectives.

Default topic lens (tune to the content): money, finance, investing, motivation,
self-improvement, stoicism, philosophy, cars, supercars, luxury, entrepreneurship,
business, discipline, mindset.

### Step 4 — Render clips (local FFmpeg, on the buyer's machine)

Run the repo's renderer, which implements the exact visual recipe:

```bash
python -c "from src.video_processor import process_all_clips; ..."
```

What it produces per clip: 1080×1920 vertical, source frame scaled to 1080-wide
(≈608 px tall), centered with blurred background fill, and burned-in ASS captions —
Montserrat ExtraBold 60 px, white with gold highlight on `key_words` plus power words
(money, discipline, mindset, secret, …), 3 words per group, pop animation 130%→100%
over 150 ms, positioned 420 px above the bottom edge.

### Step 5 — Thumbnails and metadata

- Thumbnail (non-fatal if it fails): grab a frame at 1/3 of the clip and overlay the
  title and hook — `src/thumbnail_generator.py` (Pillow, 1280×720).
- Metadata — you generate it (SEO rules): title ≤ 80 chars with 1–2 emojis and a
  curiosity gap; description starts with the hook, 2–3 lines of context, ends with a
  like/follow CTA (≤ 300 chars before hashtags); 10 tags mixing broad + niche;
  ≤ 5 hashtags, `#Shorts` always first.

### Step 6 — Publish

- With Google credentials: `python upload_clip.py --slot morning|evening|auto`
  uploads the next queued clip and schedules it (default 7 PM IST; `src/youtube_uploader.py`
  sets title, description, tags, thumbnail, and schedule time).
- Without credentials: deliver the rendered clips, thumbnails, and `meta_NN.json`
  files to the buyer's chosen output folder.
- Queue and upload history live in `data/` (`processed_videos.json`, `queue.json`,
  `analytics.json`). For daily automation, schedule the two entry points via cron or
  GitHub Actions — see the repo README; the skill itself runs on the buyer's machine.

## Configuration knobs (src/config.py)

`MIN_CLIP_DURATION` (30s), `MAX_CLIP_DURATION` (45s), `CLIPS_PER_VIDEO` (10),
`PODCAST_TOPICS`, `SCHEDULE_TIMES_IST` ("19:00"), output dimensions and caption style.

## Boundaries

- Never upload or publish without the buyer's explicit confirmation.
- Never log, copy, or commit the buyer's OAuth secrets or tokens.
- Only process videos the buyer owns or has a license to repurpose.
- Thumbnail failure must never fail the clip — skip and continue.
- If a transcription tool call fails, retry once, then fall back to Fish Audio, then
  to local faster-whisper.
