# EasyTranscriber – YouTube transcripts (MCP server)

YouTube transcripts, AI summaries, search, channels, playlists and comments for
AI agents, through one remote MCP server.

- Endpoint: `https://mcp.easytranscriber.com/mcp` (Streamable HTTP)
- Auth: `Authorization: Bearer et_...` (create a free key at
  [easytranscriber.com/dashboard/api-keys](https://www.easytranscriber.com/dashboard/api-keys))
- Docs: [easytranscriber.com/docs/mcp](https://www.easytranscriber.com/docs/mcp)

This repository holds the client manifests and the agent skill. The server
itself is hosted; there is nothing to run locally.

## Install

**Claude Code**

```bash
claude mcp add --transport http easytranscriber https://mcp.easytranscriber.com/mcp \
  --header "Authorization: Bearer et_your_api_key"
```

Or as a plugin (adds the skill too):

```text
/plugin marketplace add EasyTranscriber/easytranscriber-mcp
/plugin install easytranscriber@easytranscriber
```

**Cursor and other JSON-config clients**

```json
{
  "mcpServers": {
    "easytranscriber": {
      "url": "https://mcp.easytranscriber.com/mcp",
      "headers": { "Authorization": "Bearer et_your_api_key" }
    }
  }
}
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/EasyTranscriber/easytranscriber-mcp
```

**Agent skill only**

```bash
npx skills add EasyTranscriber/easytranscriber-mcp
```

## Tools

`get_transcript`, `summarize_video`, `search_youtube`, `resolve_channel`,
`search_channel`, `get_channel_videos`, `get_channel_latest`,
`get_playlist_videos`, `get_comments`, `check_credits`. Costs and usage tips are
in [skills/easytranscriber/SKILL.md](skills/easytranscriber/SKILL.md).

## Pricing

Credit-based. Cached transcripts, credit checks, channel lookups and the latest
uploads are free. A new transcript is 1 credit (2 for videos over 2 hours); a
summary is 1 credit. Free accounts get 5 credits plus 1 a day (up to 5). Plans:
[easytranscriber.com/pricing](https://www.easytranscriber.com/pricing).

## Registry entries

- Official MCP Registry: `com.easytranscriber/mcp` ([server.json](server.json))
- Glama: [glama.json](glama.json)
- Claude Code plugin: [.claude-plugin/](.claude-plugin/) and [.mcp.json](.mcp.json)
- Cursor plugin: [.cursor-plugin/](.cursor-plugin/) and [mcp.json](mcp.json)
- Gemini CLI extension: [gemini-extension.json](gemini-extension.json)

EasyTranscriber is an independent tool and is not affiliated with YouTube or Google.

## License

MIT for the files in this repository.
