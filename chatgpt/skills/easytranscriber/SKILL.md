---
name: easytranscriber
description: Read, summarize and search YouTube videos with EasyTranscriber. Use when the user shares a YouTube link or asks to transcribe, summarize, compare or search YouTube videos, channels or playlists.
---

# EasyTranscriber

EasyTranscriber gives you YouTube transcripts, AI summaries, search results,
channel and playlist videos, and comments. The user signs in with their
EasyTranscriber account the first time a tool needs it. A free account gets
5 credits plus 1 a day (up to 5).

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `check_credits` | Current credit balance | free |
| `resolve_channel` | @handle, URL or channel ID to channel details | free |
| `get_channel_latest` | About 15 latest uploads of a channel | free |
| `get_transcript` | Full transcript of a video, with speech-to-text when there are no captions | free if already transcribed, else 1 credit (2 over 2 hours; 4-hour maximum) |
| `summarize_video` | AI summary in one of 65 languages | 1 credit |
| `search_youtube` | Search YouTube for videos or channels (up to 10 results) | 1 credit |
| `search_channel` | Search videos within one channel | 1 credit |
| `get_channel_videos` | A channel's uploads, 50 per page | 1 credit per page |
| `get_playlist_videos` | A playlist's videos, 50 per page | 1 credit per page |
| `get_comments` | Comments on a video | 1 credit per page |

## How to use it well

1. Run `check_credits` before work that needs many calls.
2. For a channel's recent videos, use `get_channel_latest` (free) instead of `get_channel_videos`.
3. To answer questions about a video, get the transcript and answer from it; quote timestamps.
4. Use `summarize_video` when the user asks for a summary, especially in another language.
5. Credits are refunded automatically when the server fails.

EasyTranscriber is an independent tool and is not affiliated with YouTube or Google.
