# Security

Klint is a hosted MCP server at `https://mcp.tryklint.ai/mcp`. This repository holds its documentation and registry metadata, not its source code.

## Reporting a vulnerability

Email **hello@tryklint.ai** with the subject line `Security`. Please don't open a public issue.

Include what you found, how to reproduce it, and the impact you expect. We'll confirm we received it within two business days and keep you updated until it's fixed.

## How Klint handles access

- **Sign-in:** OAuth 2.1 with PKCE (S256) through `auth.tryklint.ai`. Clients register with Dynamic Client Registration or a Client ID Metadata Document. Klint never asks for a password or API key inside your agent.
- **Scope:** Klint reads public social media data. Its tools can't post, message, follow or change anything on a social platform.
- **Writes:** the only tools that write are `klint_start_agent` and `klint_message_agent`, which create research runs in your own Klint account, and `klint_send_feedback`, which records feedback. Nothing is deleted.
- **Privacy:** see the [privacy policy](https://tryklint.ai/legal/privacy). Privacy questions go to privacy@tryklint.ai.
