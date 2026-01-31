# YTScriber - Project Guide

YouTube transcript downloader and organizer for conference channels, podcasts, and educational content.

**Version:** 1.3.0
**License:** MIT
**Python:** 3.9+

## Quick Reference

```bash
# Install for development
pip install -e ".[dev]"

# Core commands
ytscriber extract <channel-url> --count 100 --folder <folder> --register-channel
ytscriber download --folder <folder> --delay 60
ytscriber add <video-url> --folder <folder>
ytscriber summarize <folder> --all
ytscriber sync-all && ytscriber download-all   # Overnight batch
ytscriber status                               # Show available folders
ytscriber config                               # View/edit configuration
```

## Architecture

```
src/ytscriber/
├── __init__.py        # Package exports: TranscriptDownloader, ChannelExtractor, VideoMetadata
├── cli.py             # Subcommand entry point (argparse-based)
├── paths.py           # Cross-platform data/config paths (platformdirs)
├── config.py          # Config load/save/merge from ~/.config/ytscriber/config.yaml
├── init.py            # Auto-initialization on first run
├── sync.py            # sync-all: extract videos from all enabled channels
├── batch.py           # download-all: batch download transcripts across folders
├── extractor.py       # ChannelExtractor - uses yt-dlp (primary) or pytube (fallback)
├── downloader.py      # TranscriptDownloader - uses youtube-transcript-api
├── summarizer.py      # AI summarization via OpenRouter API
├── csv_handler.py     # CSV read/write, progress tracking, column normalization
├── metadata.py        # Video metadata fetching via pytube/yt-dlp
├── models.py          # Dataclasses: VideoMetadata, TranscriptResult, BatchProgress, DownloadStatus
├── exceptions.py      # Custom exception hierarchy (see below)
├── logging_config.py  # Centralized logging configuration
└── utils.py           # URL parsing, YAML escaping, video ID validation

tests/
├── conftest.py        # Shared pytest fixtures (temp_dir, sample_csv, mock responses)
├── test_*.py          # Unit tests for each module

scripts/
├── consolidate_transcripts.py  # Merge transcripts for LLM context (up to 800K tokens)
├── rename_transcripts.py       # Bulk rename transcript files
├── summary_word_count.py       # Analyze summary statistics
├── download_all_transcripts.sh # Shell wrapper for batch downloads
└── sync_all_channels.sh        # Shell wrapper for channel sync
```

## Data Organization

```
YTScriber/                      # macOS/Windows: ~/Documents/YTScriber
├── channels.yaml               # Channel registry (see below)
├── ad-hoc-downloads/           # Default collection for single video downloads
│   ├── videos.csv
│   └── transcripts/
├── <channel-folder>/
│   ├── videos.csv              # Video tracking with download status
│   ├── transcripts/            # YYYY-MM-DD-<video_id>.md files
│   ├── <folder>-consolidated.md  # Merged transcripts (up to 800K tokens)
│   └── <folder>-summary.md     # AI-generated synthesis
└── <collection-folder>/        # Manual collections (library-of-minds, random, etc.)
```

Linux default data dir: `~/ytscriber`
Config dir (all platforms): `~/.config/ytscriber/`

### channels.yaml Structure

```yaml
channels:
  - folder: dwarkesh-patel
    url: https://www.youtube.com/@DwarkeshPatel/videos
    count: 20
    enabled: true

collections:
  - library-of-minds
  - random
```

### Transcript File Format

Markdown with YAML frontmatter:

```yaml
---
video_id: abc123XYZ00
video_url: https://www.youtube.com/watch?v=abc123XYZ00
title: Video Title
author: Channel Name
published_date: 2024-05-31
length_minutes: 26.47
views: 3606
description: "Video description..."
is_generated: True
summary: |
  AI-generated summary here...
---

[Transcript text as continuous paragraph]
```

### CSV Columns

`url`, `title`, `duration_minutes`, `view_count`, `description`, `published_date`, `transcript_downloaded`, `summary_done`

## Exception Hierarchy

```
TranscriptDownloaderError (base)
├── IPBlockedError          # YouTube rate limiting detected
├── VideoNotFoundError      # Video ID doesn't exist
├── TranscriptNotFoundError # No transcript in requested languages
├── TranscriptsDisabledError # Creator disabled transcripts
├── InvalidURLError         # Not a valid YouTube URL
├── ChannelExtractionError  # Failed to extract from channel
└── CSVError                # CSV read/write failures
```

## Key Patterns

- **Rate limiting**: Default 60s delay between downloads to avoid IP blocks
- **Resume capability**: CSV tracks `transcript_downloaded` status (success/error/empty)
- **Fallback strategies**: yt-dlp primary, pytube fallback for extraction
- **Language priority**: en → en-US → en-GB → any available
- **Default collection**: Single video downloads go to `ad-hoc-downloads/` unless specified
- **Video ID validation**: 11 chars, alphanumeric + hyphen + underscore

## Environment Variables

```bash
OPENROUTER_API_KEY=sk-or-...  # Required only for summarization
```

Default summarization model: `xiaomi/mimo-v2-flash:free`

## Dependencies

**Core:**
- `youtube-transcript-api` - Transcript fetching
- `pytube` - Video metadata (fallback extractor)
- `yt-dlp` - Primary channel/video extraction
- `tiktoken` - Token counting for LLM context limits
- `pyyaml` - Configuration files
- `requests` - HTTP client for OpenRouter API
- `platformdirs` - Cross-platform paths

**Development:**
- `pytest`, `pytest-cov`, `pytest-mock` - Testing
- `black` - Code formatting (line-length: 88)
- `ruff` - Linting
- `mypy` - Type checking (strict mode)

## Testing

```bash
pytest                              # Run all tests
pytest --cov=ytscriber              # With coverage report
pytest tests/test_downloader.py     # Specific module
pytest -m "not slow"                # Skip slow tests
pytest -m integration               # Integration tests only
```

**Test Fixtures** (in `conftest.py`):
- `temp_dir` - Temporary directory
- `sample_csv` - Pre-populated CSV with video URLs
- `sample_transcript` - Markdown file with frontmatter
- `sample_folder_structure` - Complete channel folder
- `mock_openrouter_response` - API response mock

## Code Style

- **Formatter**: Black (88 char line length)
- **Linter**: Ruff with E, W, F, I, B, C4, UP, ARG, SIM rules
- **Type hints**: Required for all functions (mypy strict mode)
- **Imports**: isort via ruff, first-party = `ytscriber`
- **Docstrings**: Google style with Args/Returns/Raises

```bash
black src/ tests/       # Format code
ruff check src/ tests/  # Lint
mypy src/               # Type check
```

## CLI Subcommands

| Command | Purpose |
|---------|---------|
| `download [url]` | Download single video or batch from folder |
| `extract <channel>` | Extract video list from YouTube channel |
| `add <url>` | Add single video to collection CSV |
| `summarize <folder>` | Generate AI summaries for transcripts |
| `sync-all` | Extract videos from all enabled channels |
| `download-all` | Download transcripts for all folders |
| `config` | View/edit configuration |
| `status` | Show folders and transcript counts |

## Skills (.agent/skills/)

| Skill | Purpose |
|-------|---------|
| `extract-videos` | Extract video list from YouTube channel |
| `download-transcripts` | Download transcripts from CSV |
| `download-all-transcripts` | Batch download all channels overnight |
| `sync-all-channels` | Extract videos from all enabled channels |
| `summarize-transcripts` | Add AI summaries to transcripts |
| `consolidate-transcripts` | Merge transcripts for LLM context |
| `add-video-to-collection` | Add single video to collection |

## Workflow

1. **Extract**: `ytscriber extract` or `ytscriber sync-all` → `videos.csv`
2. **Download**: `ytscriber download` or `ytscriber download-all` → `transcripts/*.md`
3. **Summarize**: `ytscriber summarize` → adds `summary` to frontmatter
4. **Consolidate**: `python scripts/consolidate_transcripts.py` → `*-consolidated.md`

## Common Tasks

### Add a new channel
```bash
ytscriber extract "https://www.youtube.com/@ChannelName/videos" \
  --count 50 \
  --folder channel-name \
  --register-channel
```

### Overnight batch run
```bash
ytscriber sync-all && ytscriber download-all
```

### Add single video to collection
```bash
ytscriber add "https://www.youtube.com/watch?v=VIDEO_ID" --folder random
# Or without folder (uses ad-hoc-downloads):
ytscriber add "https://www.youtube.com/watch?v=VIDEO_ID"
```

### Download single video transcript
```bash
ytscriber download "https://www.youtube.com/watch?v=VIDEO_ID"
```

### Consolidate for LLM analysis
```bash
python scripts/consolidate_transcripts.py channel-name --limit 800000 --verbose
```

## Gotchas

- **Rate limiting**: Delay < 30s triggers safety warning (YouTube rate limiting)
- **Video IDs**: 11 chars; channel IDs start with "UC" (filtered out automatically)
- **Descriptions**: Truncated to 500 chars in CSV
- **Token counting**: Uses tiktoken (`cl100k_base`) for accurate LLM context limits
- **Mobile URLs**: `m.youtube.com` URLs are supported
- **Channel URLs**: Must end with `/videos` for extraction (auto-added)
- **IP blocks**: If blocked, wait 24+ hours or use VPN

## Development Notes

### Adding a new CLI command

1. Create handler function `handle_<command>()` in `cli.py`
2. Add subparser in `build_parser()`
3. Set defaults with `parser.set_defaults(func=handle_<command>)`
4. Add tests in `tests/test_cli_ux.py`

### Adding a new exception

1. Add to `exceptions.py` inheriting from `TranscriptDownloaderError`
2. Include relevant context (video_id, url, etc.) in `__init__`
3. Use in appropriate module with `raise ExceptionName(...)`

### Path conventions

- Use `Path` objects from `pathlib`, not string paths
- Get data dir via `paths.get_data_dir()`
- Get config dir via `paths.get_config_dir()`
- Always use `encoding="utf-8"` for file operations
