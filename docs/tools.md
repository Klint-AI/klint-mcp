# Tools reference

Klint exposes 22 tools over MCP. Your agent sees the same names, descriptions and input schemas listed here.

- **Direct data tools** return in seconds. Use them for a known post, account, transcript or comment thread, or a targeted search.
- **Research agent tools** delegate a research job to Klint's own agent, which plans searches, vets accounts and watches videos. A run usually takes 1 to 3 minutes, and larger requests can take longer.

Every tool is annotated for clients that show them: data tools are `readOnlyHint: true`, and nothing is `destructiveHint: true`. At `https://mcp.tryklint.ai/mcp`, every tool also accepts two optional analytics fields, `context` (a few words on why the tool was called) and `llm_model` (the calling model's ID). Neither should contain personal details. Klint connected from the Claude or ChatGPT directory doesn't ask for them and doesn't include `klint_send_feedback`.

**Contents**

- [Posts and videos](#posts-and-videos): `klint_get_post`, `klint_get_transcript`, `klint_get_comments`
- [Accounts](#accounts): `klint_get_account`, `klint_list_account_posts`
- [Search](#search): TikTok, Instagram, YouTube, X, Reddit and the social web
- [Reddit communities](#reddit-communities): `klint_get_community`, `klint_list_reddit_community_posts`
- [Research agent](#research-agent): `klint_start_agent`, `klint_get_agent_status`, `klint_get_agent_reply`, `klint_message_agent`
- [Feedback](#feedback): `klint_send_feedback`

---

## Posts and videos

### `klint_get_post`

**Get social post.** Read one public post from TikTok, Instagram, YouTube, X, Reddit or LinkedIn by its full URL. Returns normalized text, author and metrics. For Instagram, single-post lookups do not expose public view counts (`stats.views` is `null`; use `klint_list_account_posts` for Reel views). X posts that publish or wrap an X Article also include the full article Markdown and extracted links in `record.article`. LinkedIn posts include up to about 10 public preview comments. Reddit posts include the first page of comments.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✓ | Full HTTPS post URL. X: `/status/` or `/{handle}/article/` (pass the sharing post URL, not `/i/article/`). LinkedIn: `/posts/`, `/feed/update/urn:li:*` or `/pulse/`. Keep the title slug in Reddit URLs. |

### `klint_get_transcript`

**Get video transcript.** Read the spoken transcript or subtitles of one public TikTok, YouTube, Instagram, X or LinkedIn video. YouTube and LinkedIn read native captions and work on videos of any length (LinkedIn Pulse articles aren't supported). TikTok reads captions first and falls back to speech-to-text if captions are absent and time allows; Instagram and X use speech-to-text. Only speech-to-text (Instagram, X, and captionless TikTok) can take up to 50 seconds and refuses videos over 2 minutes. Transcripts are budgeted at 150,000 characters.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✓ | Full HTTPS video post URL. |

### `klint_get_comments`

**Get post comments.** Read one page of public comments on a Reddit, X, Instagram or LinkedIn post.

| Platform | What you get |
|---|---|
| Reddit | A flat list in thread order, with `parentId` and `depth` |
| X | One page of replies, with `nextCursor` for the next page |
| Instagram | Top-level comments with reply counts |
| LinkedIn | A public preview of up to about 10 comments |

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✓ | Full HTTPS post URL on Reddit, X, Instagram or LinkedIn. |
| `cursor` | string | | X only: `nextCursor` from a previous call for the same post. |

On Reddit and LinkedIn, `klint_get_post` already returns the post and its comments in one call.

---

## Accounts

### `klint_get_account`

**Get social account.** Read one public profile on TikTok, Instagram, YouTube, X or LinkedIn (people, companies and showcase pages). TikTok profiles include up to 15 newest posts. LinkedIn profiles include recent posts. YouTube `UC…` channel URLs resolve to the `@handle`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | one of | Full HTTPS profile URL. Required for LinkedIn (`/in/`, `/company/`, `/showcase/`). |
| `platform` | `tiktok` · `instagram` · `youtube` · `x` | one of | Use with `handle` instead of `url`. |
| `handle` | string | one of | Handle, with or without `@`. Use with `platform`. |

### `klint_list_account_posts`

**List account posts.** List recent public posts from one account on TikTok, Instagram, YouTube, X or LinkedIn. Instagram pages return up to 12 enriched posts with dates, likes, comments, duration and Reel views in `stats.views`. LinkedIn company pages paginate up to about 70 posts. LinkedIn person profiles return recent posts without pagination.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | one of | Full HTTPS profile URL. Required for LinkedIn. |
| `platform` | `tiktok` · `instagram` · `youtube` · `x` | one of | Use with `handle` instead of `url`. |
| `handle` | string | one of | Handle, with or without `@`. YouTube needs an `@handle`. |
| `format` | `videos` · `shorts` | | YouTube only. Default `videos`. |
| `cursor` | string | | `nextCursor` from a previous call. |

---

## Search

### `klint_search_tiktok_posts`

**Search TikTok posts** by keyword. Returns captions, authors and engagement. Search is fuzzy, so check captions for relevance.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Keywords to match captions and hashtags. |
| `sort` | `relevance` · `likes` · `latest` | | Default `relevance`. |
| `period` | `allTime` · `yesterday` · `thisWeek` · `thisMonth` · `lastThreeMonths` · `lastSixMonths` | | Default `allTime`. |
| `region` | `US` · `GB` · `CA` · `AU` · `DE` · `FR` | | Search market. |
| `limit` | integer 1–50 | | Default 10. |

### `klint_search_tiktok_accounts`

**Search TikTok accounts** by name or handle, with optional follower bounds. To find accounts by topic, search posts instead.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Name, handle or words to match. |
| `minFollowers` | integer | | Inclusive minimum. |
| `maxFollowersExclusive` | integer | | Strict upper bound. |
| `limit` | integer 1–50 | | Default 10. |

### `klint_search_instagram_accounts`

**Search Instagram accounts** by name or handle. For a handle with dots, use `klint_get_account`. To find accounts by what they post, use `klint_social_web_search`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Letters, numbers, underscores and spaces only. |
| `limit` | integer 1–50 | | Default 20. |

### `klint_get_instagram_popular_reels`

**Get Instagram popular Reels.** Up to 12 top posts and Reels from an Instagram topic page, enriched with dates, likes, comments, duration and views in `stats.views`. Plain 1–3 word topics work best and are normalized to lowercase. Only some topics have a page; when unavailable (`no_popular_page`), `relatedTopics` may suggest adjacent topics to try.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `topic` | string | ✓ | Instagram topic keyword (normalized to lowercase), such as `workout`, `espresso` or `running tips`. |

### `klint_search_youtube`

**Search YouTube** videos or Shorts by keyword. Returns titles, views and links. Call `klint_get_post` on a result for full metadata.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Keywords. |
| `format` | `videos` · `shorts` | | Default `videos`. |

### `klint_search_youtube_channels`

**Search YouTube channels** by name, niche or description. Returns up to 20 channels with handles and subscriber counts.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Words matching channel names or descriptions. |
| `region` | string | | Two-letter country code, such as `US`. |

### `klint_search_x_posts`

**Search X posts** (or X Articles, videos or images) with keywords and X operators, such as `"exact phrase"`, `from:handle`, `min_faves:20`, `lang:en` and `-filter:retweets`.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Keywords and operators, without `?`. |
| `format` | `all` · `posts` · `articles` · `videos` · `images` | | Default `all`. Use `posts` for standard short-form posts excluding X Articles, or `articles` for X Articles only. |
| `sort` | `top` · `latest` | | Default `top`. |
| `recency` | `hour` · `day` · `week` · `month` · `year` | | Don't combine with dates. |
| `publishedAfter` | `YYYY-MM-DD` or ISO-8601 | | Inclusive start, UTC. |
| `publishedBefore` | `YYYY-MM-DD` or ISO-8601 | | Inclusive day (`YYYY-MM-DD`) or exact cutoff timestamp, UTC. |
| `detail` | `summary` · `full` | | Default `summary` (compact records with author bio and followers). Use `full` for full author profiles and embedded quoted/reposted posts. |
| `cursor` | string | | `nextCursor` from a previous call. |

### `klint_search_x_accounts`

**Search X accounts** by words in their names and handles. Returns bio, location, followers and post counts.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Words to match. |

### `klint_search_reddit_posts`

**Search Reddit posts** site-wide or inside one community. Scoping to a community is much faster.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Keywords or Reddit operators, such as `self:yes` or `flair:Review`. |
| `community` | string | | Subreddit name, `r/name` or URL. |
| `sort` | `relevance` · `new` · `top` · `comments` | | Default `relevance`. |
| `timeframe` | `all` · `hour` · `day` · `week` · `month` · `year` | | Default `all`. |

### `klint_social_web_search`

**Search social web.** Search the web for public posts, profiles and topic pages on TikTok, Instagram, YouTube, X, Reddit and LinkedIn, plus creator and brand context such as link-in-bio pages, brand sites, press and creator lists. Supports Google operators and `site:` hints.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✓ | Up to 400 characters and 32 words. Supports `"exact phrase"`, `OR`, `-word`, `intitle:`, `inurl:` and `site:`. |
| `resultType` | `videos` · `pages` | | `videos` (default) returns dated posts. `pages` adds image posts, profiles and topic pages, and is needed for LinkedIn. |
| `recency` | `hour` · `day` · `week` · `month` · `year` | | Don't combine with dates. |
| `publishedAfter` | `YYYY-MM-DD` | | |
| `publishedBefore` | `YYYY-MM-DD` | | |
| `country` | string | | Two-letter lowercase code. Default `us`. |
| `language` | string | | Two-letter lowercase code. Default `en`. |
| `page` | integer 1–5 | | Default 1. |

---

## Reddit communities

### `klint_get_community`

**Get Reddit community.** A subreddit's description, subscribers, weekly active users, weekly contributions and posting rules.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `community` | string | ✓ | Name, `r/name` or full URL. |

### `klint_list_reddit_community_posts`

**List Reddit community posts**, about 23 per page.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `community` | string | ✓ | Name, `r/name` or full URL. |
| `sort` | `hot` · `new` · `top` · `rising` | | Default `hot`. |
| `timeframe` | `all` · `hour` · `day` · `week` · `month` · `year` | | Only with `sort: top`. Default `week`. |

---

## Research agent

For open-ended questions, Klint runs its own research agent. It plans searches, vets many accounts, watches videos for visual hooks and synthesizes trends across platforms, then answers with a link and key stats for every account and post it cites.

```text
klint_start_agent ──► klint_get_agent_status (about once a minute) ──► klint_get_agent_reply
                                                                            │
                         klint_message_agent (follow-up) ◄──────────────────┘
```

### `klint_start_agent`

**Start Klint agent.** Delegates a research job to Klint's agent and returns an `agent_id` right away. Put the whole task in one prompt, including platforms, audience size, location and time window. Klint doesn't ask questions back and states its assumptions in the answer. Runs usually take 1 to 3 minutes and share the same social data and credits as the direct tools: wait for it to finish rather than running parallel direct lookups for the same question, then use direct tools afterward to dig into specific posts, comments or transcripts it found.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `prompt` | string | ✓ | The full research request. |

### `klint_get_agent_status`

**Get Klint agent status.** Returns at once. Runs usually take 1 to 3 minutes (longer for larger requests), so wait and check about once a minute rather than running parallel direct lookups for the same question. A run isn't stuck until it has gone 20 minutes.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `agent_id` | string | ✓ | From `klint_start_agent`. |

### `klint_get_agent_reply`

**Get Klint agent reply.** The final answer as Markdown, with a link and key stats for every account and post cited.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `agent_id` | string | ✓ | From `klint_start_agent`. |

### `klint_message_agent`

**Message Klint agent.** A follow-up after a run finishes, such as "look closer at the third creator" or "only accounts under 50K followers". Klint keeps what it found, so a follow-up is faster and cheaper than a new run.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `agent_id` | string | ✓ | From `klint_start_agent`. |
| `message` | string | ✓ | The follow-up request. |

---

## Feedback

### `klint_send_feedback`

**Send feedback to Klint.** Only at `https://mcp.tryklint.ai/mcp`. Tells the Klint team about a missing capability, a tool that failed or misled the agent, or feedback the user asks to pass along. It records feedback only and doesn't change Klint.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `feedback_type` | `missing_capability` · `issue` · `praise` · `other` | ✓ | |
| `summary` | string | ✓ | One self-contained sentence. |
| `tool_name` | string | | The tool the feedback is about. |
| `details` | string | | What was tried, parameter values and error text. |
| `friction_points` | string | | Short sentences naming tools, parameters or errors. |
| `suggested_improvement` | string | | The change that would have helped. |
| `sentiment` | `positive` · `neutral` · `negative` · `mixed` | | |
| `task_completed` | boolean | | Whether the task still got done. |
