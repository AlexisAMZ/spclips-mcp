<p align="center">
  <a href="https://spclips.com/connector?utm_source=github&utm_medium=readme&utm_campaign=spclips-mcp">
    <img src="assets/banner.webp" width="880" alt="SPclips: Twitch and Kick clips to 9:16, straight from your assistant. A 16:9 Twitch clip next to the same clip reframed as a 9:16 video with captions and a hook.">
  </a>
</p>

<p align="center">
  A hosted MCP server that turns Twitch and Kick clips into vertical videos for TikTok, YouTube Shorts and Instagram Reels.<br>
  Ask in plain language from Claude, ChatGPT, Cursor or VS Code. Nothing to install.
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.spclips/spclips"><img src="https://glama.ai/mcp/connectors/com.spclips/spclips/badges/score.svg" alt="SPclips on Glama" height="20"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=io.github.AlexisAMZ/spclips"><img src="https://img.shields.io/badge/MCP_Registry-io.github.AlexisAMZ%2Fspclips-111114?style=flat-square" alt="Official MCP Registry: io.github.AlexisAMZ/spclips" height="20"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-111114?style=flat-square" alt="MIT license" height="20"></a>
</p>

<p align="center">
  <a href="https://spclips.com/connector?utm_source=github&utm_medium=readme&utm_campaign=spclips-mcp"><b>Docs</b></a>
  &nbsp;·&nbsp;
  <a href="#connect-your-client"><b>Connect</b></a>
  &nbsp;·&nbsp;
  <a href="#tools"><b>Tools</b></a>
  &nbsp;·&nbsp;
  <a href="examples/prompts.md"><b>Example prompts</b></a>
</p>

<br>

## One URL, then ask

```text
https://spclips.com/api/mcp
```

Add that URL as a remote MCP server in your client. The first time a tool runs, SPclips opens its sign-in page: sign in, or create a free account, and approve. That is the whole setup. No API key, no local process.

- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration
- **Plan:** free sign-up. The tools need [SPclips Pro](https://spclips.com?utm_source=github&utm_medium=readme&utm_campaign=spclips-mcp) or higher; `get_account_status` answers on any account
- **Registry name:** `io.github.AlexisAMZ/spclips`

## Connect your client

<details open>
<summary><b>Claude</b> &nbsp;web, desktop and mobile</summary>

<br>

Settings → Connectors → **Add custom connector**. Name it `SPclips`, paste `https://spclips.com/api/mcp`, then **Connect** and sign in.

</details>

<details>
<summary><b>Claude Code</b></summary>

<br>

```bash
claude mcp add --transport http spclips https://spclips.com/api/mcp
```

Then run `/mcp` inside Claude Code to sign in.

</details>

<details>
<summary><b>ChatGPT</b></summary>

<br>

Add SPclips as a custom MCP connector with the URL `https://spclips.com/api/mcp` and OAuth sign-in. Depending on your ChatGPT plan and version, the option sits in Settings under Apps or Connectors and may require developer mode.

</details>

<details>
<summary><b>Cursor</b></summary>

<br>

In `~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project ([clients/cursor.json](clients/cursor.json)):

```json
{
  "mcpServers": {
    "spclips": {
      "url": "https://spclips.com/api/mcp"
    }
  }
}
```

</details>

<details>
<summary><b>VS Code</b></summary>

<br>

In `.vscode/mcp.json` ([clients/vscode.json](clients/vscode.json)), or run **MCP: Add Server**, choose HTTP and paste the URL:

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

</details>

<details>
<summary><b>Any client that only runs local servers</b></summary>

<br>

Bridge the remote server with [mcp-remote](https://www.npmjs.com/package/mcp-remote) ([clients/mcp-remote.json](clients/mcp-remote.json)):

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

</details>

Setting it up for someone else with an agent? Point it at [llms-install.md](llms-install.md).

## From a clip link to a post

<p align="center">
  <img src="assets/edit-steps.webp" width="880" alt="The same Kai Cenat clip at five stages: the 16:9 source, the 9:16 frame with the cam on top, word-by-word captions, a hook at the top, and a follow end screen.">
</p>

Real renders from the SPclips studio, one clip at each step. Ask for any of it in a sentence:

- "Find the 5 best moments of this Twitch VOD and tell me which ones aren't clipped yet."
- "Turn these 3 clips into 9:16 and give me the MP4s."
- "Open with a white flash, add a hook at the top and cut the silences."
- "Make a cover for this clip titled *Clutch of the year*."
- "Write a TikTok caption with hashtags for this clip."
- "What are my streamers' most-viewed clips this week?"

Twenty more in [examples/prompts.md](examples/prompts.md).

**You stay in control.** Anything that publishes, cancels or deletes comes back as a preview first and only runs after you agree. The connector never spends money and never touches your plan or payment details.

## Tools

42 tools in five groups. *Read-only* tools only look things up; *preview first* tools show what they will do and wait for your go-ahead.

<details>
<summary><b>Find the moments</b> &nbsp;5 tools, all read-only</summary>

<br>

| Tool | What it does |
|---|---|
| `resolve_clip` | Public details of a Twitch or Kick clip from its link |
| `get_vod` | Public details of a Twitch VOD |
| `find_moments` | Best moments of a Twitch VOD, ranked from chat activity and reactions |
| `get_chat_excerpt` | Chat messages of a VOD around a given time |
| `check_clip_brief` | Check a planned clip against a campaign's rules: length, hashtags, credits |

</details>

<details>
<summary><b>Make the clips</b> &nbsp;10 tools</summary>

<br>

| Tool | What it does | |
|---|---|---|
| `process_clips` | Process 1 to 10 clips on SPclips servers: cam detection, 9:16 crop, check, render | |
| `get_clip_results` | Progress and result of processed clips | read-only |
| `get_clip_download` | Download link of the final 9:16 MP4 and its cover | read-only |
| `prepare_clips` | Prepare 1 to 10 projects ready to open in the SPclips studio | |
| `get_clip_edit` | The current edit of a clip, in full | read-only |
| `edit_clip` | Edit in plain language: flash, hook, captions, cuts, zooms, text, sound effects, color | |
| `create_cover` | A cover (thumbnail) in the SPclips studio style | |
| `get_studio_link` | A link that opens the clip in the SPclips studio | read-only |
| `list_projects` | Your saved studio projects | read-only |
| `delete_project` | Delete a studio project | preview first |

</details>

<details>
<summary><b>Write and publish</b> &nbsp;10 tools</summary>

<br>

| Tool | What it does | |
|---|---|---|
| `write_caption` | Posting caption with hashtags for TikTok, Reels or Shorts | read-only |
| `write_hook` | The short hook line shown at the top of the video | read-only |
| `schedule_post` | Schedule a processed clip on TikTok, Instagram Reels or YouTube Shorts (Ultra plan, in testing) | preview first |
| `reschedule_post` | Move a scheduled post | preview first |
| `cancel_scheduled_post` | Cancel a scheduled post | preview first |
| `list_scheduled_posts` | Your scheduled posts | read-only |
| `list_journal_posts` | Your publishing log: platform, streamer, title, date, views | read-only |
| `add_journal_post` | Log a post | |
| `update_journal_views` | Update the views of a logged post | |
| `delete_journal_post` | Remove a post from the log | preview first |

</details>

<details>
<summary><b>Account and streamers</b> &nbsp;8 tools</summary>

<br>

| Tool | What it does | |
|---|---|---|
| `get_account_status` | Your plan and export limits, on any account | read-only |
| `list_connected_accounts` | Linked Twitch, Kick, TikTok, Instagram and YouTube accounts | read-only |
| `list_my_clips` | Clips of your linked Twitch or Kick channel | read-only |
| `search_channels` | Find Twitch or Kick channels by name | read-only |
| `get_streamer_clips` | Most-viewed clips of streamers over a day, week, month or all time | read-only |
| `list_followed_streamers` | Streamers you follow for "clips taking off" alerts | read-only |
| `follow_streamer` | Add a Twitch or Kick streamer to your feed | |
| `unfollow_streamer` | Remove a streamer from your feed or alerts | preview first |

</details>

<details>
<summary><b>Teams</b> &nbsp;9 tools</summary>

<br>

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

</details>

## Good to know

- **Daily limit.** 50 clips per account per day are processed on SPclips servers through the connector.
- **Twitch chat.** `find_moments` and `get_chat_excerpt` need the VOD to still exist and not be subscriber-only. Kick has no public VOD chat, so they work on Twitch only.
- **Revoking access.** Connected apps can be removed at any time in your SPclips account, under Connected apps.
- **Privacy.** [spclips.com/legal](https://spclips.com/legal)
- **Help.** contact@spclips.com, or [open an issue](https://github.com/AlexisAMZ/spclips-mcp/issues) for a problem with the connector.

## En français

SPclips transforme tes clips Twitch et Kick en vidéos 9:16 pour TikTok, YouTube Shorts et Instagram Reels, depuis ton assistant IA. Ajoute `https://spclips.com/api/mcp` comme connecteur personnalisé, connecte-toi, puis demande en langage courant. Le connecteur demande la formule SPclips Pro ; l'inscription est gratuite. Toute la doc : [spclips.com/fr/connecteurs](https://spclips.com/fr/connecteurs?utm_source=github&utm_medium=readme&utm_campaign=spclips-mcp).

## License

The docs, client configs and examples in this repository are under the [MIT License](LICENSE). The images in `assets/` show stream footage and are not covered by it, and neither is the SPclips service or its code.
