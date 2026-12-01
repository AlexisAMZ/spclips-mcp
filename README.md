# SPclips MCP server

[![SPclips MCP connector](https://glama.ai/mcp/connectors/com.spclips/spclips/badges/score.svg)](https://glama.ai/mcp/connectors/com.spclips/spclips)

Turn Twitch and Kick clips into 9:16 vertical videos for TikTok, YouTube Shorts and Instagram Reels, straight from your AI assistant.

SPclips is a hosted [Model Context Protocol](https://modelcontextprotocol.io) server. Connect it to Claude, ChatGPT, Cursor, VS Code or any MCP client, then ask in plain language: find the best moments of a stream, get framed 9:16 MP4s, tweak the edit, make a cover, write the caption.

| | |
|---|---|
| **Endpoint** | `https://spclips.com/api/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with PKCE and dynamic client registration: paste the URL, sign in, approve |
| **Plan** | Free sign-up. The tools need [SPclips Pro](https://spclips.com?utm_source=github&utm_medium=readme&utm_campaign=spclips-mcp) or higher; `get_account_status` works on any account |
| **Official MCP Registry** | `io.github.AlexisAMZ/spclips` |
| **Docs** | [spclips.com/connector](https://spclips.com/connector?utm_source=github&utm_medium=readme&utm_campaign=spclips-mcp) |

This repository holds the public side of the connector: setup for each client, the registry file, example prompts and the list of tools. The SPclips service itself is not open source.

## Connect it

No install, no API key. Each client below opens the SPclips sign-in page the first time you use a tool. No account yet? You can create one during sign-in.

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → **Add custom connector**, name it `SPclips`, paste `https://spclips.com/api/mcp`, then **Connect**.

### Claude Code

```bash
claude mcp add --transport http spclips https://spclips.com/api/mcp
```

Then run `/mcp` in Claude Code to sign in.

### ChatGPT

Add a custom MCP connector (developer mode) with the server URL `https://spclips.com/api/mcp` and OAuth sign-in. The menu names change often on ChatGPT's side: look for "Add custom MCP server" in the apps or plugins settings.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project), also in [clients/cursor.json](clients/cursor.json):

```json
{
  "mcpServers": {
    "spclips": {
      "url": "https://spclips.com/api/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`, also in [clients/vscode.json](clients/vscode.json), or use **MCP: Add Server** → HTTP and paste the URL:

```json
{
  "servers": {
    "spclips": {
      "type": "http",
      "url": "https://spclips.com/api/mcp"
    }
  }
}
```

### Clients that only run local (stdio) servers

Bridge the remote server with [mcp-remote](https://www.npmjs.com/package/mcp-remote), also in [clients/mcp-remote.json](clients/mcp-remote.json):

```json
{
  "mcpServers": {
    "spclips": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://spclips.com/api/mcp"]
    }
  }
}
```

## What you can ask

- "Find the 5 best moments of this Twitch VOD and tell me which ones aren't clipped yet: `<VOD link>`"
- "Turn these 3 clips into 9:16 and give me the MP4s: `<links>`"
- "Open with a white flash, add a hook at the top and cut the silences."
- "Make a cover for this clip titled 'Clutch of the year'."
- "Write a TikTok caption and a hook for this clip."
- "What are my streamers' most-viewed clips this week?"
- "What plan am I on, and what export quality do I get?"

More in [examples/prompts.md](examples/prompts.md).

**You stay in control.** Anything that publishes, cancels or deletes is shown to you as a preview first and only runs once you agree. The connector never spends money and never touches your plan or payment details.

## Tools

42 tools. Read-only tools only look things up. Tools marked *preview first* show what they will do and wait for your go-ahead.

### Account and streamers

| Tool | What it does | |
|---|---|---|
| `get_account_status` | Your plan and export limits | read-only |
| `list_connected_accounts` | Linked Twitch, Kick, TikTok, Instagram and YouTube accounts | read-only |
| `list_followed_streamers` | Streamers you follow for "clips taking off" alerts | read-only |
| `follow_streamer` | Add a Twitch or Kick streamer to your feed | |
| `unfollow_streamer` | Remove a streamer from your feed or alerts | preview first |
| `search_channels` | Find Twitch or Kick channels by name | read-only |
| `get_streamer_clips` | Most-viewed clips of streamers over a day, week, month or all time | read-only |
| `list_my_clips` | Clips of your linked Twitch or Kick channel | read-only |

### Find the moments

| Tool | What it does | |
|---|---|---|
| `resolve_clip` | Public details of a Twitch or Kick clip from its link | read-only |
| `get_vod` | Public details of a Twitch VOD | read-only |
| `find_moments` | Best moments of a Twitch VOD, ranked from chat activity and reactions | read-only |
| `get_chat_excerpt` | Chat messages of a VOD around a given time | read-only |
| `check_clip_brief` | Check a planned clip against a campaign's rules (length, hashtags, credits) | read-only |

### Make the clips

| Tool | What it does | |
|---|---|---|
| `prepare_clips` | Prepare 1 to 10 projects ready to open in the SPclips studio | |
| `process_clips` | Process 1 to 10 clips on SPclips servers: cam detection, 9:16 crop, check, render | |
| `get_clip_results` | Progress and result of processed clips | read-only |
| `get_clip_download` | Download link of the final 9:16 MP4 and its cover | read-only |
| `get_clip_edit` | The current edit of a clip, in full | read-only |
| `edit_clip` | Edit a clip in plain language: flash, hook, captions, cuts, zooms, text, sound effects, color | |
| `create_cover` | Make a cover (thumbnail) in the SPclips studio style | |
| `get_studio_link` | A link that opens the clip in the SPclips studio | read-only |
| `list_projects` | Your saved studio projects | read-only |
| `delete_project` | Delete a studio project | preview first |

### Write and publish

| Tool | What it does | |
|---|---|---|
| `write_caption` | Posting caption with hashtags for TikTok, Reels or Shorts | read-only |
| `write_hook` | The short hook line shown at the top of the video | read-only |
| `list_scheduled_posts` | Your scheduled posts | read-only |
| `schedule_post` | Schedule a processed clip on TikTok, Instagram Reels or YouTube Shorts (Ultra plan, in testing) | preview first |
| `reschedule_post` | Move a scheduled post | preview first |
| `cancel_scheduled_post` | Cancel a scheduled post | preview first |
| `list_journal_posts` | Your publishing log: platform, streamer, title, date, views | read-only |
| `add_journal_post` | Log a post | |
| `update_journal_views` | Update the views of a logged post | |
| `delete_journal_post` | Remove a post from the log | preview first |

### Teams

| Tool | What it does | |
|---|---|---|
| `get_team` | Your team, its channel and who works on which clip | read-only |
| `create_team` | Create a team for a Twitch or Kick channel | |
| `create_team_invite` | Invite code valid for 7 days | |
| `join_team` | Join a team with an invite code | |
| `set_team_channel` | Change the channel the team works on | |
| `list_team_clips` | Clips shared on the team board | read-only |
| `share_clip_to_team` | Share a clip on the team board | |
| `remove_team_clip` | Remove a clip from the team board | preview first |
| `leave_team` | Leave the team, or delete it if you created it | preview first |

## Limits

- Clips processed on SPclips servers through the connector: 50 per account per day.
- Twitch chat tools need the VOD to still exist and not be subscriber-only.
- Kick has no public VOD chat, so `find_moments` and `get_chat_excerpt` work on Twitch only.

## Privacy and support

- Privacy policy: [spclips.com/legal](https://spclips.com/legal)
- Connected apps can be revoked at any time in your SPclips account, under Connected apps.
- Support: contact@spclips.com

## En français

SPclips transforme tes clips Twitch et Kick en vidéos 9:16 pour TikTok, YouTube Shorts et Instagram Reels, depuis ton assistant IA. Ajoute le serveur `https://spclips.com/api/mcp` comme connecteur personnalisé, connecte-toi, puis demande en langage courant. Le connecteur demande la formule SPclips Pro ; l'inscription est gratuite. Documentation : [spclips.com/fr/connecteurs](https://spclips.com/fr/connecteurs?utm_source=github&utm_medium=readme&utm_campaign=spclips-mcp).

## License

The files in this repository (docs, configs, examples) are under the [MIT License](LICENSE). The SPclips service and its code are not covered by it.
