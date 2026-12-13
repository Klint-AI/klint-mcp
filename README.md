<a name="readme-top"></a>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/hero-mobile-dark.png">
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/hero-mobile.png">
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/hero-dark.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/hero.png" alt="Klint: social context and intelligence for AI agents" width="100%">
    </picture>
    </a>
</p>

<h3 align="center">Give your agent eyes on social data:<br>what's trending, who's driving it, and why it's landing.</h3>

<p align="center">
  <a href="https://tryklint.ai/docs/agent-setup/claude?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-claude-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-claude.png" alt="Add to Claude" height="40"></picture></a>
  <a href="https://tryklint.ai/docs/agent-setup/chatgpt?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-chatgpt-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-chatgpt.png" alt="Add to ChatGPT" height="40"></picture></a>
  <a href="https://cursor.com/install-mcp?name=klint&config=eyJ1cmwiOiJodHRwczovL21jcC50cnlrbGludC5haS9tY3AifQ%3D%3D"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-cursor-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-cursor.png" alt="Install in Cursor" height="40"></picture></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=klint&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.tryklint.ai%2Fmcp%22%7D"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-vscode-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-vscode.png" alt="Install in VS Code" height="40"></picture></a>
</p>

<p align="center">
  <sub>Hosted at <code>https://mcp.tryklint.ai/mcp</code> &nbsp;·&nbsp; Sign in with OAuth, no API key &nbsp;·&nbsp; 3,000 free credits, no card</sub>
</p>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://tryklint.ai/docs?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://tryklint.ai/docs/agent-setup?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><b>Agent setup</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md"><b>Tools</b></a> &nbsp;·&nbsp;
  <a href="https://tryklint.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><b>Pricing</b></a>
</p>

<br>

**Klint is the social context and intelligence platform for AI agents.** Your agent asks in plain words. Klint searches, watches and reads posts on TikTok, Instagram, YouTube, X, Reddit and LinkedIn, plus the Meta and TikTok ad libraries, and answers with the posts and accounts behind every claim.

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

**Claude and ChatGPT apps**

- **Claude:** <kbd>Customize</kbd> → <kbd>Connectors</kbd> → <kbd>+ Add</kbd> → <kbd>Add custom connector</kbd>. Paste the server URL and sign in. [Guide](https://tryklint.ai/docs/agent-setup/claude?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp)
- **ChatGPT:** on the web, <kbd>Plugins</kbd> → <kbd>+</kbd> → <kbd>Add custom MCP server</kbd>. Paste the server URL, choose OAuth and sign in. [Guide](https://tryklint.ai/docs/agent-setup/chatgpt?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp)

**Or have your agent set it up.** Paste this into Claude Code, Codex, Cursor or any coding agent:

```text
Add the Klint MCP server at https://mcp.tryklint.ai/mcp (streamable HTTP, OAuth)
to this agent, following https://tryklint.ai/docs/agent-setup,
then start the sign-in flow so I can authenticate.
```

<details>
<summary><b>Every other client</b> &nbsp;<sub>Copilot, Gemini CLI, Grok, OpenCode, Zed and 25 more</sub></summary>
<br>

| Client | Setup |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/cursor-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/cursor-light.png" width="16" height="16" alt=""></picture>&nbsp; Cursor | [One-click install](https://cursor.com/install-mcp?name=klint&config=eyJ1cmwiOiJodHRwczovL21jcC50cnlrbGludC5haS9tY3AifQ%3D%3D), or add to `.cursor/mcp.json`: `{"mcpServers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}}` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/visualstudiocode-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/visualstudiocode-light.svg" width="16" height="16" alt=""></picture>&nbsp; VS Code | [One-click install](https://vscode.dev/redirect/mcp/install?name=klint&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.tryklint.ai%2Fmcp%22%7D) ([Insiders](https://insiders.vscode.dev/redirect/mcp/install?name=klint&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.tryklint.ai%2Fmcp%22%7D&quality=insiders)), or add to `.vscode/mcp.json`: `{"servers": {"klint": {"type": "http", "url": "https://mcp.tryklint.ai/mcp"}}}` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/githubcopilot-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/githubcopilot-light.png" width="16" height="16" alt=""></picture>&nbsp; GitHub Copilot CLI | `copilot mcp add --transport http klint https://mcp.tryklint.ai/mcp` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/gemini-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/gemini-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Gemini CLI | `gemini mcp add -t http klint https://mcp.tryklint.ai/mcp`, then `/mcp auth klint` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/grok-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/grok-light.png" width="16" height="16" alt=""></picture>&nbsp; Grok Build | `grok mcp add klint https://mcp.tryklint.ai/mcp --transport http` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/opencode-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/opencode-light.png" width="16" height="16" alt=""></picture>&nbsp; OpenCode | `opencode mcp add klint --url https://mcp.tryklint.ai/mcp` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/amp-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/amp-light.png" width="16" height="16" alt=""></picture>&nbsp; Amp | `amp mcp add klint https://mcp.tryklint.ai/mcp` |
| Factory Droid | `droid mcp add klint https://mcp.tryklint.ai/mcp --type http` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/devin-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/devin-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Devin | `devin mcp add -s user klint https://mcp.tryklint.ai/mcp`, then `devin mcp login klint` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/cline-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/cline-light.png" width="16" height="16" alt=""></picture>&nbsp; Cline CLI | `cline mcp add klint https://mcp.tryklint.ai/mcp --transport http` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/qwen-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/qwen-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Qwen Code | `qwen mcp add --transport http klint https://mcp.tryklint.ai/mcp` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/mistral-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/mistral-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Mistral Vibe | `vibe mcp add klint --url https://mcp.tryklint.ai/mcp` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/openclaw-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/openclaw-light.png" width="16" height="16" alt=""></picture>&nbsp; OpenClaw | `openclaw mcp add klint --url https://mcp.tryklint.ai/mcp --transport streamable-http` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/zedindustries-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/zedindustries-light.svg" width="16" height="16" alt=""></picture>&nbsp; Zed | <kbd>Settings</kbd> → <kbd>AI</kbd> → <kbd>MCP Servers</kbd> → <kbd>Add Remote Server</kbd>, which writes `"context_servers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/kiro-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/kiro-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Kiro, <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/junie-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/junie-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Junie, <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/warp-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/warp-light.svg" width="16" height="16" alt=""></picture>&nbsp; Warp | Add `{"mcpServers": {"klint": {"url": "https://mcp.tryklint.ai/mcp"}}}` to the client's MCP config |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/antigravity-color-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/antigravity-color-light.png" width="16" height="16" alt=""></picture>&nbsp; Antigravity | Add `{"mcpServers": {"klint": {"serverUrl": "https://mcp.tryklint.ai/mcp"}}}` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/kilocode-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/kilocode-light.png" width="16" height="16" alt=""></picture>&nbsp; Kilo Code | Add `{"mcp": {"klint": {"type": "remote", "url": "https://mcp.tryklint.ai/mcp", "enabled": true}}}` |
| Hermes | Add `klint` under `mcp_servers` with `url: "https://mcp.tryklint.ai/mcp"` and `auth: oauth`, then `hermes mcp login klint` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/goose-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/goose-light.png" width="16" height="16" alt=""></picture>&nbsp; Goose, <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/raycast-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/raycast-light.svg" width="16" height="16" alt=""></picture>&nbsp; Raycast, <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/replit-dark.png"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/main/assets/clients/replit-light.png" width="16" height="16" alt=""></picture>&nbsp; Replit | [Step-by-step guides for 35 clients](https://tryklint.ai/docs/agent-setup?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp) |
| Anything else | Any client that supports remote MCP over streamable HTTP with OAuth. See [any MCP client](https://tryklint.ai/docs/agent-setup/any-mcp-client?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp). |

</details>

> [!TIP]
> Research questions take 3 to 10 minutes. Klint reads and watches the real posts instead of summarizing cached captions.

## What you can ask

Prompts that work as written. Swap in your own niche, brand or handle.

### Find creators

**Find influencers**

```text
We're launching an AI video editor. Find Instagram and TikTok creators under 200K followers
who've posted at least 3 AI filmmaking tutorials since April.
```

**See who a brand is paying**

```text
Who is Gymshark working with right now? List each creator, their followers,
and whether the post is a paid partnership or a discount code.
```

**Find lookalikes**

```text
Find 10 creators like @barbellsunday: same niche, similar audience size, posting every week.
```

<p align="center">
  <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/run-gymshark-dark.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/run-gymshark.png" alt="A real Klint run: 273 posts and 138 creators analyzed in 2 minutes 8 seconds, listing creators with paid partnerships or Gymshark discount codes" width="100%">
    </picture>
    </a>
</p>

### Spot what is working

**Catch a trend early**

```text
What's taking off in skincare on TikTok this week, and which posts started it?
```

**Find the hooks**

```text
What hooks are AI tool demos opening with on TikTok this week?
Show the five that beat their creator's usual views by the most.
```

**Find breakout posts**

```text
Which home workout posts on TikTok and Instagram did 2x their creator's usual views this month?
```

<p align="center">
  <a href="https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/run-workouts-dark.png">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/run-workouts.png" alt="A real Klint run: 857 posts and 209 creators read in 4 minutes 41 seconds to find home workout posts that doubled their usual views" width="100%">
    </picture>
    </a>
</p>

### Break down content

**Take one post apart**

```text
Break down this Reel: hook, format, CTA, transcript, on-screen text,
and what the top comments are saying. https://www.instagram.com/reel/...
```

**Study a competitor**

```text
What has @notion posted on TikTok and Instagram in the last 30 days?
Group it by format and hook, and tell me which posts did best.
```

### Read the ads

**See what a brand keeps paying for**

```text
Which Meta and TikTok ads has Oura run the longest, and what do the first three seconds say?
```

### Hear your market

**Listen to Reddit**

```text
What are people on r/SaaS saying about AI SDRs this month?
Group the complaints and quote the sharpest ones.
```

**Follow a LinkedIn debate**

```text
Find LinkedIn posts from founders about AI agents this month,
and summarize what the most-discussed ones argue.
```

More on the [use cases page](https://tryklint.ai/docs/use-cases?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp).

## Platform coverage

| | <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/tiktok-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/tiktok-light.svg" width="16" height="16" alt=""></picture><br>TikTok | <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/instagram-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/instagram-light.svg" width="16" height="16" alt=""></picture><br>Instagram | <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/youtube-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/youtube-light.svg" width="16" height="16" alt=""></picture><br>YouTube | <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/x-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/x-light.svg" width="16" height="16" alt=""></picture><br>X | <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/reddit-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/reddit-light.svg" width="16" height="16" alt=""></picture><br>Reddit | <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/linkedin-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/platforms/linkedin-light.svg" width="16" height="16" alt=""></picture><br>LinkedIn |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Read any post** | ● | ● | ● | ● | ● | ● |
| **Transcripts** | ● | ● | ● | ● | <sub>—</sub> | ● |
| **Comments** | <sub>—</sub> | ● | <sub>—</sub> | ● | ● | ● |
| **Profiles and recent posts** | ● | ● | ● | ● | <sub>—</sub> | ● |
| **Search posts** | ● | ●¹ | ● | ● | ● | ●² |
| **Search accounts** | ● | ● | ● | ● | <sub>—</sub> | ●² |
| **Communities** | <sub>—</sub> | <sub>—</sub> | <sub>—</sub> | <sub>—</sub> | ● | <sub>—</sub> |
| **Research agent** | ● | ● | ● | ● | ● | ● |

<sub>¹ Popular Reels by topic. ² Through <code>klint_social_web_search</code>. The research agent also reads the Meta and TikTok ad libraries.</sub>

## How it works

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/pipeline-mobile-dark.png">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/pipeline-mobile.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/pipeline-dark.png">
    <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/pipeline.png" alt="Klint's pipeline: capture new posts in real time, analyze every frame and spoken word, enrich each post with its hook, proof and offer, and index every post and account for your agent." width="100%">
  </picture>
</p>

Your agent reaches that index two ways:

| | Direct tools | Research agent |
|---|---|---|
| **Speed** | Seconds | 3 to 10 minutes |
| **Use it for** | A known post, profile, transcript or thread, or one targeted search | Open questions that need many searches, vetted creators and watched videos |
| **You get** | Structured data | A cited answer, with links and stats for every post and account |
| **Example** | *Get the transcript of this Reel.* | *Who is Gymshark working with right now?* |

## Tools

22 tools in five groups. Parameters for each are in the **[tools reference](https://github.com/Klint-AI/klint-mcp/blob/main/docs/tools.md)**.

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

## Server details

| | |
|---|---|
| **Endpoint** | `https://mcp.tryklint.ai/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with PKCE. Clients register through Dynamic Client Registration or a Client ID Metadata Document. |
| **Access** | Read-only. Every data tool is marked `readOnlyHint: true`, and nothing is marked destructive. Klint can't post, message, follow or change anything on a social platform. |
| **Registry** | `ai.tryklint/klint` &nbsp; <a href="https://registry.modelcontextprotocol.io/v0.1/servers/ai.tryklint%2Fklint/versions/latest"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0.1%2Fservers%2Fai.tryklint%252Fklint%2Fversions%2Flatest&query=%24.server.version&label=MCP%20Registry&color=262626&labelColor=555555&style=flat" alt="MCP Registry version"></a> |
| **Policies** | [Privacy](https://tryklint.ai/legal/privacy) · [Terms](https://tryklint.ai/legal/terms) · [Security](https://github.com/Klint-AI/klint-mcp/blob/main/SECURITY.md) |

## Pricing

Start with **3,000 free credits**, no card needed. Paid plans start at $39 a month.

<a href="https://tryklint.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/btn-start-free.png" alt="Start free" height="40"></a>

## Support

- **Bugs and feature requests:** [open an issue](https://github.com/Klint-AI/klint-mcp/issues/new/choose).
- **Account and billing:** hello@tryklint.ai.
- **Updates:** the [changelog](https://tryklint.ai/docs/changelog?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp) and [@klint_ai](https://x.com/klint_ai) on X.

## License

The documentation and metadata in this repository are [MIT licensed](https://github.com/Klint-AI/klint-mcp/blob/main/LICENSE). The Klint service is covered by its [terms](https://tryklint.ai/legal/terms).

<br>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/klint-logo-white.svg">
      <img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/klint-logo.svg" alt="Klint" width="88">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://tryklint.ai/?utm_source=github&utm_medium=readme&utm_campaign=klint-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/social/web-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/social/web-light.svg" width="36" height="36" alt="Website"></picture></a>&nbsp;
  <a href="https://x.com/klint_ai"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/social/x-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/social/x-light.svg" width="36" height="36" alt="Klint on X"></picture></a>&nbsp;
  <a href="https://www.linkedin.com/company/klint-ai/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/social/linkedin-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/social/linkedin-light.svg" width="36" height="36" alt="Klint on LinkedIn"></picture></a>&nbsp;
  <a href="mailto:hello@tryklint.ai"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/social/mail-dark.svg"><img src="https://raw.githubusercontent.com/Klint-AI/klint-mcp/readme-v3/assets/social/mail-light.svg" width="36" height="36" alt="Email Klint"></picture></a>
</p>

<p align="center">
  <sub>Built in Austin, Texas &nbsp;·&nbsp; <a href="#readme-top">Back to top</a></sub>
</p>
