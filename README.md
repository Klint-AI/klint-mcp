<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <img src="assets/banner.png" alt="Klint: the social context and intelligence platform for AI agents" width="100%">
  </a>
</p>

<h3 align="center">Give your agent eyes on social data.</h3>

<p align="center">
  What's trending, who's driving it, and why it's landing,<br>
  across TikTok, Instagram, YouTube, X, Reddit and LinkedIn.
</p>

<p align="center">
  <a href="https://cursor.com/install-mcp?name=klint&config=eyJ1cmwiOiJodHRwczovL21jcC50cnlrbGludC5haS9tY3AifQ%3D%3D"><img src="https://custom-icon-badges.demolab.com/badge/Install_in_Cursor-000000?style=for-the-badge&logo=cursor-ai-white" alt="Install in Cursor"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=klint&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.tryklint.ai%2Fmcp%22%7D"><img src="https://custom-icon-badges.demolab.com/badge/Install_in_VS_Code-007ACC?style=for-the-badge&logo=vsc&logoColor=white" alt="Install in VS Code"></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=klint&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.tryklint.ai%2Fmcp%22%7D&quality=insiders"><img src="https://custom-icon-badges.demolab.com/badge/Install_in_VS_Code_Insiders-24bfa5?style=for-the-badge&logo=vsc&logoColor=white" alt="Install in VS Code Insiders"></a>
</p>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><b>Website</b></a> ·
  <a href="https://tryklint.ai/docs/agent-setup?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><b>Setup guides</b></a> ·
  <a href="docs/tools.md"><b>Tools</b></a> ·
  <a href="https://tryklint.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><b>Pricing</b></a> ·
  <a href="https://x.com/klint_ai"><b>X</b></a> ·
  <a href="https://www.linkedin.com/company/klint-ai/"><b>LinkedIn</b></a>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/ai.tryklint%2Fklint/versions/latest"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0.1%2Fservers%2Fai.tryklint%252Fklint%2Fversions%2Flatest&query=%24.server.version&label=MCP%20Registry&logo=modelcontextprotocol&logoColor=white&color=FA5D19&style=flat-square" alt="MCP Registry version"></a>
  <img src="https://img.shields.io/badge/transport-streamable_HTTP-262626?style=flat-square" alt="Streamable HTTP">
  <img src="https://img.shields.io/badge/auth-OAuth_2.1-262626?style=flat-square" alt="OAuth 2.1">
  <a href="https://tryklint.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://img.shields.io/badge/free-3%2C000_credits-FA5D19?style=flat-square" alt="Free: 3,000 credits"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-262626?style=flat-square" alt="MIT license"></a>
</p>

---

**Klint is the social context and intelligence platform for AI agents.** It spots trends, finds influencers, surfaces winning hooks and ads, and breaks down any post on TikTok, Instagram, YouTube, X, Reddit and LinkedIn.

Klint watches every video and reads every post, so your agent gets what was said, shown and written, not just captions and view counts. Connect once, sign in, and ask in plain words.

```text
https://mcp.tryklint.ai/mcp
```

Klint is a hosted server: there's nothing to install or run, and no API key to manage. This repository holds its documentation, registry metadata and issue tracker.

## Quickstart

**Claude Code**

```bash
claude mcp add --transport http klint https://mcp.tryklint.ai/mcp
```

Then run `/mcp`, pick **klint** and choose **Authenticate**.

**Codex**

```bash
codex mcp add klint --url https://mcp.tryklint.ai/mcp
```

**Claude and ChatGPT**

- **Claude:** Customize → Connectors → **+ Add** → **Add custom connector**. Paste the server URL and sign in. [Full guide](https://tryklint.ai/docs/agent-setup/claude?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp)
- **ChatGPT:** on the web, open **Plugins** → **+** → **Add custom MCP server**. Paste the server URL, choose OAuth and sign in. [Full guide](https://tryklint.ai/docs/agent-setup/chatgpt?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp)

Then try:

```text
Ask Klint who is shaping the AI agent debate on TikTok right now.
```

The first answer can take a few minutes, because Klint reads real posts.

<details>
<summary><b>Every other client</b></summary>
<br>

| Client | Setup |
|---|---|
| Cursor | Use the button above, or add to `.cursor/mcp.json`: `{"mcpServers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}}` |
| VS Code | Use the button above, or add to `.vscode/mcp.json`: `{"servers": {"klint": {"type": "http", "url": "https://mcp.tryklint.ai/mcp"}}}` |
| GitHub Copilot CLI | `copilot mcp add --transport http klint https://mcp.tryklint.ai/mcp` |
| Gemini CLI | `gemini mcp add -t http klint https://mcp.tryklint.ai/mcp`, then `/mcp auth klint` |
| Grok Build | `grok mcp add klint https://mcp.tryklint.ai/mcp --transport http` |
| OpenCode | `opencode mcp add klint --url https://mcp.tryklint.ai/mcp` |
| Amp | `amp mcp add klint https://mcp.tryklint.ai/mcp` |
| Factory Droid | `droid mcp add klint https://mcp.tryklint.ai/mcp --type http` |
| Devin | `devin mcp add -s user klint https://mcp.tryklint.ai/mcp`, then `devin mcp login klint` |
| Cline CLI | `cline mcp add klint https://mcp.tryklint.ai/mcp --transport http` |
| Qwen Code | `qwen mcp add --transport http klint https://mcp.tryklint.ai/mcp` |
| Mistral Vibe | `vibe mcp add klint --url https://mcp.tryklint.ai/mcp` |
| OpenClaw | `openclaw mcp add klint --url https://mcp.tryklint.ai/mcp --transport streamable-http` |
| Zed | Settings → AI → MCP Servers → Add Remote Server. Writes `"context_servers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}` |
| Kiro, Junie, Warp | Add `{"mcpServers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}}` to the client's MCP config |
| Antigravity | Add `{"mcpServers": {"klint": {"serverUrl": "https://mcp.tryklint.ai/mcp"}}}` |
| Kilo Code | Add `{"mcp": {"klint": {"type": "remote", "url": "https://mcp.tryklint.ai/mcp", "enabled": true}}}` |
| Hermes | Add `klint` under `mcp_servers` with `url: "https://mcp.tryklint.ai/mcp"` and `auth: oauth`, then `hermes mcp login klint` |
| Goose, Raycast, Replit, Conductor and more | [Step-by-step guides for 35 clients](https://tryklint.ai/docs/agent-setup?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp) |
| Anything else | Any client that supports remote MCP servers over streamable HTTP with OAuth. See [any MCP client](https://tryklint.ai/docs/agent-setup/any-mcp-client?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp). |

</details>

## What Klint does

| Capability | Ask your agent |
|---|---|
| **Spot trends** | *What's taking off in skincare on TikTok this week?* |
| **Find influencers and creators** | *Find Instagram creators under 200K who've posted at least 3 AI filmmaking tutorials since April.* |
| **Analyze posts** | *Which home workout Shorts on YouTube did 2x their creator's usual views this month?* |
| **Find hooks** | *What hooks are AI tool demos using on TikTok this week that beat the creator's usual views?* |
| **Break down content** | *Break down this Reel: hook, format, CTA, transcript and on-screen text.* |
| **Track ads** | *Find the Meta ads Gymshark has run the longest, and the hooks they open with.* |

Klint covers **TikTok, Instagram, YouTube, X, Reddit and LinkedIn**, plus the **Meta and TikTok ad libraries**, web search and web pages.

## See it in action

<table>
  <tr>
    <td width="50%"><img src="assets/research-run.png" alt="Klint analyzing 857 posts and 209 creators to find home workout posts that doubled their usual views"></td>
    <td width="50%"><img src="assets/brand-deals-answer.png" alt="Klint listing 15 creators Gymshark is working with, with follower counts and discount codes"></td>
  </tr>
  <tr>
    <td><b>Which home workout posts did 2x their usual views?</b><br>857 posts and 209 creators across TikTok, Instagram and the web, in under five minutes.</td>
    <td><b>Who is Gymshark working with right now?</b><br>15 creators with paid-partnership disclosures or personal discount codes, and the campaign behind them.</td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    A["Your agent<br>Claude · ChatGPT · Cursor · Codex"] -- "MCP over HTTP<br>+ OAuth" --> K["Klint<br>mcp.tryklint.ai/mcp"]
    K --> D["Direct tools<br>answers in seconds"]
    K --> R["Research agent<br>3–10 minute runs"]
    D --> P["TikTok · Instagram · YouTube<br>X · Reddit · LinkedIn<br>Meta and TikTok ads"]
    R --> P
    classDef klint fill:#FA5D19,stroke:#FA5D19,color:#fff
    class K klint
```

Klint captures new posts in real time. It analyzes every frame, every spoken word and every word on screen, pulls out each hook, proof and offer, and indexes every post and account so your agent can use them.

Your agent gets two ways in:

- **Direct tools** for fast, structured lookups: a known post, profile, transcript or comment thread, or a targeted search on one platform.
- **The research agent** for open-ended questions. Klint plans the searches, vets many accounts, watches videos for visual hooks and synthesizes across platforms. Every answer links the posts and accounts behind it.

## Tools

22 tools. Full parameters for each are in the **[tools reference](docs/tools.md)**.

<details>
<summary><b>Posts, videos and accounts</b>: 5 tools</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_get_post`](docs/tools.md#klint_get_post) | Read one post from any supported platform, with text, author and metrics |
| [`klint_get_transcript`](docs/tools.md#klint_get_transcript) | Transcript or subtitles of a TikTok, YouTube, Instagram, X or LinkedIn video |
| [`klint_get_comments`](docs/tools.md#klint_get_comments) | Public comments on a Reddit, X, Instagram or LinkedIn post |
| [`klint_get_account`](docs/tools.md#klint_get_account) | One profile on TikTok, Instagram, YouTube, X or LinkedIn |
| [`klint_list_account_posts`](docs/tools.md#klint_list_account_posts) | Recent posts from one account |

</details>

<details>
<summary><b>Search</b>: 10 tools</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_search_tiktok_posts`](docs/tools.md#klint_search_tiktok_posts) | TikTok posts by keyword, sorted by relevance, likes or date |
| [`klint_search_tiktok_accounts`](docs/tools.md#klint_search_tiktok_accounts) | TikTok accounts by name, with follower bounds |
| [`klint_search_instagram_accounts`](docs/tools.md#klint_search_instagram_accounts) | Instagram accounts by name or handle |
| [`klint_get_instagram_popular_reels`](docs/tools.md#klint_get_instagram_popular_reels) | Top Reels for an Instagram topic |
| [`klint_search_youtube`](docs/tools.md#klint_search_youtube) | YouTube videos or Shorts by keyword |
| [`klint_search_youtube_channels`](docs/tools.md#klint_search_youtube_channels) | YouTube channels by name, niche or description |
| [`klint_search_x_posts`](docs/tools.md#klint_search_x_posts) | X posts with full X search operators |
| [`klint_search_x_accounts`](docs/tools.md#klint_search_x_accounts) | X accounts by name or handle |
| [`klint_search_reddit_posts`](docs/tools.md#klint_search_reddit_posts) | Reddit posts site-wide or in one community |
| [`klint_social_web_search`](docs/tools.md#klint_social_web_search) | Posts, profiles and creator context across the social web, including LinkedIn |

</details>

<details>
<summary><b>Reddit communities</b>: 2 tools</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_get_community`](docs/tools.md#klint_get_community) | A subreddit's size, activity and rules |
| [`klint_list_reddit_community_posts`](docs/tools.md#klint_list_reddit_community_posts) | Hot, new, rising or top posts in a subreddit |

</details>

<details>
<summary><b>Research agent</b>: 4 tools</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_start_agent`](docs/tools.md#klint_start_agent) | Start a research run on an open-ended question |
| [`klint_get_agent_status`](docs/tools.md#klint_get_agent_status) | Check whether the run is done |
| [`klint_get_agent_reply`](docs/tools.md#klint_get_agent_reply) | Read the answer, with links and stats for everything cited |
| [`klint_message_agent`](docs/tools.md#klint_message_agent) | Ask a follow-up that builds on what Klint already found |

</details>

<details>
<summary><b>Feedback</b>: 1 tool</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_send_feedback`](docs/tools.md#klint_send_feedback) | Tell the Klint team about a gap or a tool that misbehaved |

</details>

## More prompts to try

```text
Use Klint to find which posts about AI video editors took off on X this week, and why.
```

```text
Find influencers promoting @higgsfield.ai on Instagram, TikTok, YouTube and X, 10K–500K followers.
```

```text
Do @barbellsunday's sponsored posts beat their usual views?
```

```text
What are people on r/SaaS saying about AI SDRs this month?
```

More on the [use cases page](https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp).

## Sign-in and data

> [!NOTE]
> Klint only reads public social data. Its tools can't post, message, follow or change anything on a social platform.

- **OAuth 2.1 with PKCE.** Your client opens a Klint sign-in page the first time. Clients register automatically through Dynamic Client Registration or a Client ID Metadata Document.
- **Annotated tools.** Every data tool is marked `readOnlyHint: true`. Nothing is marked destructive. The research agent tools write only to your own Klint account.
- **Privacy.** See the [privacy policy](https://tryklint.ai/legal/privacy) and [terms](https://tryklint.ai/legal/terms). To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Pricing

Start free with **3,000 credits, no card needed**. Paid plans start at $39 a month. See [pricing](https://tryklint.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp).

## Support

- **Bugs and feature requests:** [open an issue](https://github.com/Klint-AI/klint-mcp/issues/new/choose).
- **Account, billing and everything else:** hello@tryklint.ai.
- **Updates:** the [changelog](https://tryklint.ai/docs/changelog?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp) and [@klint_ai](https://x.com/klint_ai) on X.

## License

The documentation and metadata in this repository are [MIT licensed](LICENSE). The Klint service is covered by its [terms](https://tryklint.ai/legal/terms).

<br>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/klint-logo-white.svg">
      <img src="assets/klint-logo.svg" alt="Klint" width="96">
    </picture>
  </a>
  <br>
  <sub>Built in Austin, Texas.</sub>
</p>
