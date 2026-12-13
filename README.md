<a name="readme-top"></a>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/banner-mobile.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/banner.png" alt="Klint: social context and intelligence for AI agents" width="100%">
    </picture>
  </a>
</p>

<h3 align="center">Give your agent eyes on social data:<br>what's trending, who's driving it, and why it's landing.</h3>

<p align="center">
  <a href="https://tryklint.ai/docs/agent-setup/claude?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/button-claude.png" alt="Add to Claude" height="40"></a>
  <a href="https://tryklint.ai/docs/agent-setup/chatgpt?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/button-chatgpt.png" alt="Add to ChatGPT" height="40"></a>
  <a href="https://cursor.com/install-mcp?name=klint&config=eyJ1cmwiOiJodHRwczovL21jcC50cnlrbGludC5haS9tY3AifQ%3D%3D"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/button-cursor.png" alt="Install in Cursor" height="40"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=klint&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.tryklint.ai%2Fmcp%22%7D"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/button-vscode.png" alt="Install in VS Code" height="40"></a>
</p>

<p align="center">
  <sub>Hosted at <code>https://mcp.tryklint.ai/mcp</code> &nbsp;·&nbsp; Sign in with OAuth, no API key &nbsp;·&nbsp; 3,000 free credits, no card</sub>
</p>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/globe.svg" width="14" height="14" alt=""> <b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://tryklint.ai/docs?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/book-open.svg" width="14" height="14" alt=""> <b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://tryklint.ai/docs/agent-setup?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/plug.svg" width="14" height="14" alt=""> <b>Agent setup</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/wrench.svg" width="14" height="14" alt=""> <b>Tools</b></a> &nbsp;·&nbsp;
  <a href="https://tryklint.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/tag.svg" width="14" height="14" alt=""> <b>Pricing</b></a>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/ai.tryklint%2Fklint/versions/latest"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0.1%2Fservers%2Fai.tryklint%252Fklint%2Fversions%2Flatest&query=%24.server.version&label=MCP%20Registry&logo=modelcontextprotocol&logoColor=white&color=FA5D19&labelColor=262626&style=flat-square" alt="MCP Registry version"></a>
  <img src="https://img.shields.io/badge/transport-streamable_HTTP-FA5D19?style=flat-square&labelColor=262626" alt="Streamable HTTP">
  <img src="https://img.shields.io/badge/auth-OAuth_2.1-FA5D19?style=flat-square&labelColor=262626" alt="OAuth 2.1">
  <a href="https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md"><img src="https://img.shields.io/badge/tools-22-FA5D19?style=flat-square&labelColor=262626" alt="22 tools"></a>
  <a href="https://github.com/Klint-AI/klint-mcp/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-FA5D19?style=flat-square&labelColor=262626" alt="MIT license"></a>
</p>

<p align="center"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/wave-divider.svg" alt="" width="100%"></p>

**Klint is the social context and intelligence platform for AI agents.** It spots trends, finds influencers, surfaces winning hooks and ads, and breaks down any post on TikTok, Instagram, YouTube, X, Reddit and LinkedIn.

Klint watches every video and reads every post, so your agent gets what was said, shown and written, not just captions and view counts. It's a hosted server: nothing to install or run, and no API key to manage. Connect once, sign in, and ask in plain words.

<details>
<summary><b>Reading this as an agent?</b></summary>
<br>

Connect to `https://mcp.tryklint.ai/mcp` over streamable HTTP and sign in with OAuth 2.1 (Dynamic Client Registration and Client ID Metadata Documents are supported). The docs index for agents is [tryklint.ai/llms.txt](https://tryklint.ai/llms.txt), and every tool's parameters are in [docs/tools.md](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md).

</details>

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

- **Claude:** <kbd>Customize</kbd> → <kbd>Connectors</kbd> → <kbd>+ Add</kbd> → <kbd>Add custom connector</kbd>. Paste the server URL and sign in. [Full guide](https://tryklint.ai/docs/agent-setup/claude?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp)
- **ChatGPT:** on the web, <kbd>Plugins</kbd> → <kbd>+</kbd> → <kbd>Add custom MCP server</kbd>. Paste the server URL, choose OAuth and sign in. [Full guide](https://tryklint.ai/docs/agent-setup/chatgpt?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp)

**Or let your agent set it up.** Paste this into Claude Code, Codex, Cursor or any coding agent:

```text
Add the Klint MCP server at https://mcp.tryklint.ai/mcp (streamable HTTP, OAuth) to this agent,
following https://tryklint.ai/docs/agent-setup, then start the sign-in flow so I can authenticate.
```

Then try:

```text
Ask Klint who is shaping the AI agent debate on TikTok right now.
```

> [!TIP]
> The first answer can take a few minutes. Klint reads real posts, not cached summaries.

<details>
<summary><b>Every other client</b> — setup for 30+ more</summary>
<br>

| Client | Setup |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/cursor-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/cursor-light.png" width="16" height="16" alt=""></picture>&nbsp; Cursor | [One-click install](https://cursor.com/install-mcp?name=klint&config=eyJ1cmwiOiJodHRwczovL21jcC50cnlrbGludC5haS9tY3AifQ%3D%3D), or add to `.cursor/mcp.json`: `{"mcpServers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}}` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/visualstudiocode-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/visualstudiocode-light.svg" width="16" height="16" alt=""></picture>&nbsp; VS Code | [One-click install](https://vscode.dev/redirect/mcp/install?name=klint&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.tryklint.ai%2Fmcp%22%7D) ([Insiders](https://insiders.vscode.dev/redirect/mcp/install?name=klint&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.tryklint.ai%2Fmcp%22%7D&quality=insiders)), or add to `.vscode/mcp.json`: `{"servers": {"klint": {"type": "http", "url": "https://mcp.tryklint.ai/mcp"}}}` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/githubcopilot-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/githubcopilot-light.png" width="16" height="16" alt=""></picture>&nbsp; GitHub Copilot CLI | `copilot mcp add --transport http klint https://mcp.tryklint.ai/mcp` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/gemini-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/gemini-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Gemini CLI | `gemini mcp add -t http klint https://mcp.tryklint.ai/mcp`, then `/mcp auth klint` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/grok-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/grok-light.png" width="16" height="16" alt=""></picture>&nbsp; Grok Build | `grok mcp add klint https://mcp.tryklint.ai/mcp --transport http` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/opencode-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/opencode-light.png" width="16" height="16" alt=""></picture>&nbsp; OpenCode | `opencode mcp add klint --url https://mcp.tryklint.ai/mcp` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/amp-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/amp-light.png" width="16" height="16" alt=""></picture>&nbsp; Amp | `amp mcp add klint https://mcp.tryklint.ai/mcp` |
| Factory Droid | `droid mcp add klint https://mcp.tryklint.ai/mcp --type http` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/devin-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/devin-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Devin | `devin mcp add -s user klint https://mcp.tryklint.ai/mcp`, then `devin mcp login klint` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/cline-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/cline-light.png" width="16" height="16" alt=""></picture>&nbsp; Cline CLI | `cline mcp add klint https://mcp.tryklint.ai/mcp --transport http` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/qwen-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/qwen-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Qwen Code | `qwen mcp add --transport http klint https://mcp.tryklint.ai/mcp` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/mistral-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/mistral-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Mistral Vibe | `vibe mcp add klint --url https://mcp.tryklint.ai/mcp` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/openclaw-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/openclaw-light.png" width="16" height="16" alt=""></picture>&nbsp; OpenClaw | `openclaw mcp add klint --url https://mcp.tryklint.ai/mcp --transport streamable-http` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/zedindustries-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/zedindustries-light.svg" width="16" height="16" alt=""></picture>&nbsp; Zed | <kbd>Settings</kbd> → <kbd>AI</kbd> → <kbd>MCP Servers</kbd> → <kbd>Add Remote Server</kbd>, which writes `"context_servers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/kiro-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/kiro-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Kiro, <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/junie-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/junie-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Junie, <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/warp-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/warp-light.svg" width="16" height="16" alt=""></picture>&nbsp; Warp | Add `{"mcpServers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}}` to the client's MCP config |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/antigravity-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/antigravity-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Antigravity | Add `{"mcpServers": {"klint": {"serverUrl": "https://mcp.tryklint.ai/mcp"}}}` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/kilocode-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/kilocode-light.png" width="16" height="16" alt=""></picture>&nbsp; Kilo Code | Add `{"mcp": {"klint": {"type": "remote", "url": "https://mcp.tryklint.ai/mcp", "enabled": true}}}` |
| Hermes | Add `klint` under `mcp_servers` with `url: "https://mcp.tryklint.ai/mcp"` and `auth: oauth`, then `hermes mcp login klint` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/goose-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/goose-light.png" width="16" height="16" alt=""></picture>&nbsp; Goose, <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/raycast-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/raycast-light.svg" width="16" height="16" alt=""></picture>&nbsp; Raycast, <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/replit-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients/replit-light.png" width="16" height="16" alt=""></picture>&nbsp; Replit | [Step-by-step guides for 35 clients](https://tryklint.ai/docs/agent-setup?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp) |
| Anything else | Any client that supports remote MCP over streamable HTTP with OAuth. See [any MCP client](https://tryklint.ai/docs/agent-setup/any-mcp-client?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp). |

</details>

<p align="center">
  <a href="https://tryklint.ai/docs/agent-setup?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients-dark.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/clients.png" alt="Works in Claude, ChatGPT, Cursor, VS Code, Codex, GitHub Copilot, Gemini CLI and Zed" width="720">
    </picture>
  </a>
</p>

## What Klint does

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/trending-up.svg" width="22" height="22" alt=""></a><br>
      <b>Spot trends</b><br>
      <sub><i>What's taking off in skincare on TikTok this week?</i></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/users.svg" width="22" height="22" alt=""></a><br>
      <b>Find influencers and creators</b><br>
      <sub><i>Find Instagram creators under 200K who've posted at least 3 AI filmmaking tutorials since April.</i></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/chart-no-axes-column-increasing.svg" width="22" height="22" alt=""></a><br>
      <b>Analyze posts</b><br>
      <sub><i>Which home workout Shorts on YouTube did 2x their creator's usual views this month?</i></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/hook.svg" width="22" height="22" alt=""></a><br>
      <b>Find hooks</b><br>
      <sub><i>What hooks are AI tool demos using on TikTok this week that beat the creator's usual views?</i></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/scan-text.svg" width="22" height="22" alt=""></a><br>
      <b>Break down content</b><br>
      <sub><i>Break down this Reel: hook, format, CTA, transcript and on-screen text.</i></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/megaphone.svg" width="22" height="22" alt=""></a><br>
      <b>Track ads</b><br>
      <sub><i>Find the Meta ads Gymshark has run the longest, and the hooks they open with.</i></sub>
    </td>
  </tr>
</table>

## Platform coverage

<p align="center">
  <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/platforms-dark.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/platforms.png" alt="Live public data from TikTok, Instagram, YouTube, X, Reddit, LinkedIn, and the Meta and TikTok ad libraries" width="720">
    </picture>
</p>

| | TikTok | Instagram | YouTube | X | Reddit | LinkedIn |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Read any post** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Transcripts** | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| **Comments** | — | ✓ | — | ✓ | ✓ | ✓ |
| **Profiles and recent posts** | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| **Search posts** | ✓ | ✓¹ | ✓ | ✓ | ✓ | ✓² |
| **Search accounts** | ✓ | ✓ | ✓ | ✓ | — | ✓² |
| **Communities** | — | — | — | — | ✓ | — |
| **Research agent** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

<sub>¹ Popular Reels by topic, plus social web search. ² Through <code>klint_social_web_search</code>. The research agent also reads the Meta and TikTok ad libraries.</sub>

## See it in action

<p align="center">
  <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/card-research-dark.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/card-research.png" alt="Klint analyzing 857 posts and 209 creators to find home workout posts that doubled their usual views" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/card-brand-deals-dark.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/card-brand-deals.png" alt="Klint listing 15 creators Gymshark is working with, with follower counts and discount codes" width="100%">
    </picture>
  </a>
</p>

## How it works

<p align="center">
  <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/how-it-works-mobile-dark.png">
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/how-it-works-mobile.png">
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/how-it-works-dark.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/how-it-works.png" alt="Your agent connects to Klint over MCP. Klint answers with direct tools in seconds or runs its research agent for 3 to 10 minutes, over live public data from TikTok, Instagram, YouTube, X, Reddit, LinkedIn and Meta and TikTok ads." width="100%">
    </picture>
</p>

Klint captures new posts in real time. It analyzes every frame, every spoken word and every word on screen, pulls out each hook, proof and offer, and indexes every post and account so your agent can use them. Your agent gets two ways in:

| | Direct tools | Research agent |
|---|---|---|
| **Speed** | Seconds | 3 to 10 minutes |
| **Best for** | A known post, profile, transcript or thread, or one targeted search | Open questions: many searches, vetting creators, watching videos |
| **Returns** | Structured data | A cited answer, with links and stats for every post and account |
| **Example** | *Get the transcript of this Reel.* | *Who is Gymshark working with right now?* |

## Tools

22 tools. Full parameters for each are in the **[tools reference](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md)**.

<details>
<summary><b>Posts, videos and accounts</b> — 5 tools</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_get_post`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_get_post) | Read one post from any supported platform, with text, author and metrics |
| [`klint_get_transcript`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_get_transcript) | Transcript or subtitles of a TikTok, YouTube, Instagram, X or LinkedIn video |
| [`klint_get_comments`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_get_comments) | Public comments on a Reddit, X, Instagram or LinkedIn post |
| [`klint_get_account`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_get_account) | One profile on TikTok, Instagram, YouTube, X or LinkedIn |
| [`klint_list_account_posts`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_list_account_posts) | Recent posts from one account |

</details>

<details>
<summary><b>Search</b> — 10 tools</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_search_tiktok_posts`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_search_tiktok_posts) | TikTok posts by keyword, sorted by relevance, likes or date |
| [`klint_search_tiktok_accounts`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_search_tiktok_accounts) | TikTok accounts by name, with follower bounds |
| [`klint_search_instagram_accounts`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_search_instagram_accounts) | Instagram accounts by name or handle |
| [`klint_get_instagram_popular_reels`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_get_instagram_popular_reels) | Top Reels for an Instagram topic |
| [`klint_search_youtube`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_search_youtube) | YouTube videos or Shorts by keyword |
| [`klint_search_youtube_channels`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_search_youtube_channels) | YouTube channels by name, niche or description |
| [`klint_search_x_posts`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_search_x_posts) | X posts with full X search operators |
| [`klint_search_x_accounts`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_search_x_accounts) | X accounts by name or handle |
| [`klint_search_reddit_posts`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_search_reddit_posts) | Reddit posts site-wide or in one community |
| [`klint_social_web_search`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_social_web_search) | Posts, profiles and creator context across the social web, including LinkedIn |

</details>

<details>
<summary><b>Reddit communities</b> — 2 tools</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_get_community`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_get_community) | A subreddit's size, activity and rules |
| [`klint_list_reddit_community_posts`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_list_reddit_community_posts) | Hot, new, rising or top posts in a subreddit |

</details>

<details>
<summary><b>Research agent</b> — 4 tools</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_start_agent`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_start_agent) | Start a research run on an open-ended question |
| [`klint_get_agent_status`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_get_agent_status) | Check whether the run is done |
| [`klint_get_agent_reply`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_get_agent_reply) | Read the answer, with links and stats for everything cited |
| [`klint_message_agent`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_message_agent) | Ask a follow-up that builds on what Klint already found |

</details>

<details>
<summary><b>Feedback</b> — 1 tool</summary>
<br>

| Tool | What it does |
|---|---|
| [`klint_send_feedback`](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md#klint_send_feedback) | Tell the Klint team about a gap or a tool that misbehaved |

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
- **Privacy.** See the [privacy policy](https://tryklint.ai/legal/privacy) and [terms](https://tryklint.ai/legal/terms). To report a vulnerability, see [SECURITY.md](https://github.com/Klint-AI/klint-mcp/blob/main/SECURITY.md).

## Pricing

Start free with **3,000 credits, no card needed**. Paid plans start at $39 a month.

<a href="https://tryklint.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/button-start-free.png" alt="Start free" height="40"></a>

## Support

- **Bugs and feature requests:** [open an issue](https://github.com/Klint-AI/klint-mcp/issues/new/choose).
- **Account, billing and everything else:** hello@tryklint.ai.
- **Updates:** the [changelog](https://tryklint.ai/docs/changelog?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp) and [@klint_ai](https://x.com/klint_ai) on X.

## License

The documentation and metadata in this repository are [MIT licensed](https://github.com/Klint-AI/klint-mcp/blob/main/LICENSE). The Klint service is covered by its [terms](https://tryklint.ai/legal/terms).

<p align="center"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/wave-divider.svg" alt="" width="100%"></p>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/klint-logo-white.svg">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/klint-logo.svg" alt="Klint" width="96">
    </picture>
  </a>
  <br><br>
  <a href="https://x.com/klint_ai"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/x.svg" width="16" height="16" alt=""></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.linkedin.com/company/klint-ai/"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/linkedin.svg" width="16" height="16" alt=""></a>&nbsp;&nbsp;&nbsp;
  <a href="mailto:hello@tryklint.ai"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v2/assets/icons/mail.svg" width="16" height="16" alt=""></a>
  <br>
  <sub><a href="https://tryklint.ai/docs?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">Docs</a> &nbsp;·&nbsp; <a href="https://tryklint.ai/docs/changelog?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">Changelog</a> &nbsp;·&nbsp; <a href="#readme-top">Back to top ↑</a></sub>
  <br>
  <sub>Built in Austin, Texas.</sub>
</p>
