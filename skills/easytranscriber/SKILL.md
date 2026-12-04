---
name: easytranscriber
description: Get YouTube transcripts, AI summaries, search results, channel uploads, playlist videos and comments through the EasyTranscriber MCP server. Use when the user shares a YouTube link or asks to transcribe, summarize, search or analyse YouTube videos or channels.
license: MIT
metadata:
  homepage: https://www.easytranscriber.com/docs/mcp
  openclaw:
    primaryEnv: EASYTRANSCRIBER_API_KEY
    requires:
      env: [EASYTRANSCRIBER_API_KEY]
---

# EasyTranscriber

EasyTranscriber is a remote MCP server for YouTube data at
`https://mcp.easytranscriber.com/mcp` (Streamable HTTP). Every tool call needs
the header `Authorization: Bearer <EASYTRANSCRIBER_API_KEY>`. A free account
gets 5 credits plus 1 a day (up to 5); create a key at
https://www.easytranscriber.com/dashboard/api-keys.

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `check_credits` | Current credit balance | free |
| `resolve_channel` | @handle, URL or UC… ID to channel details | free |
| `get_channel_latest` | About 15 latest uploads of a channel | free |
| `get_transcript` | Full transcript of a video, with speech-to-text when there are no captions | free if cached, else 1 credit (2 over 2 hours; 4-hour maximum) |
| `summarize_video` | AI summary in one of 65 languages | 1 credit |
| `search_youtube` | Search YouTube for videos or channels (up to 10 results) | 1 credit |
| `search_channel` | Search videos within one channel | 1 credit |
| `get_channel_videos` | A channel's uploads, 50 per page | 1 credit per page |
| `get_playlist_videos` | A playlist's videos, 50 per page | 1 credit per page |
| `get_comments` | Comments on a video | 1 credit per page |

## How to use it well

1. Run `check_credits` before bulk work.
2. For a channel's recent videos, use `get_channel_latest` (free) instead of `get_channel_videos`.
3. Transcribe first, then summarize: `get_transcript` → `summarize_video`.
4. Cite timestamps from the transcript when you quote a video.
5. Credits are refunded automatically when the server fails.

EasyTranscriber is an independent tool and is not affiliated with YouTube or Google.
