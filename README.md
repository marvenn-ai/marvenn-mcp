# Marvenn MCP Server

Run [Marvenn](https://marvenn.ai) from your AI assistant. Marvenn Outbound writes and sends personalized cold email to your ideal customers; Marvenn Intro finds warm introduction paths through your network; Marvenn Magnet turns your posts into lead magnets and tracks who comments. This hosted MCP server lets Claude, ChatGPT, Cursor and any other MCP client check results, set up campaigns, work replies and approve outreach in plain English.

**Server URL:** `https://marvenn.ai/mcp` (Streamable HTTP)

## Safe by design

- **Nothing sends on the first call.** Every tool that can email or message a real person returns a preview and a single-use confirm token (valid 10 minutes, tied to the exact content). Your assistant shows you the preview; it only goes out when you confirm.
- **Pausing is instant.** `outbound_pause_all` and pausing a campaign take effect immediately.
- **Spend is capped** by the daily budget you set. You pay only for emails already sent.
- **No tracking pixels, no links in first emails.** Opens are never tracked for cold email; links go in replies only.
- **Read-only keys** for agents that only need reports.

## Connect

### Claude (claude.ai, Desktop, Cowork)
Settings → Connectors → Add custom connector → URL `https://marvenn.ai/mcp` → Connect → **Sign in with Marvenn**.

### Claude Code
```bash
claude mcp add --transport http marvenn https://marvenn.ai/mcp
```
Then run `/mcp` and sign in.

### ChatGPT and other OAuth clients
Add a remote MCP server with URL `https://marvenn.ai/mcp` and choose Sign in with Marvenn. The server supports OAuth 2.1 with PKCE (S256), dynamic client registration and RFC 9207 `iss`.

### Clients without OAuth (Cursor, scripts)
Create a key at [marvenn.ai/connect-agent](https://marvenn.ai/connect-agent) and send it as a header:
```json
{
  "mcpServers": {
    "marvenn": {
      "url": "https://marvenn.ai/mcp",
      "headers": { "Authorization": "Bearer mvn_your_key" }
    }
  }
}
```

### REST
Every tool is also available over REST: `GET https://marvenn.ai/api/v1/tools`, `POST https://marvenn.ai/api/v1/tools/{name}`. Full guide: [marvenn.ai/api/v1/docs](https://marvenn.ai/api/v1/docs).

## Tools

Tools are filtered to what your account includes. Every tool carries a title and `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint` annotations.

| Area | Tools |
|---|---|
| Account | `whoami`, `account_get_status`, `account_get_developer_docs`, `account_list_api_keys`, `account_create_api_key`, `account_revoke_api_key` |
| Outbound setup | `outbound_set_website`, `outbound_propose_niches`, `outbound_create_niches`, `outbound_set_business_address`, `outbound_get_card_setup_link`, `outbound_set_daily_budget` |
| Outbound campaigns | `outbound_create_campaign`, `outbound_get_campaign`, `outbound_update_campaign`, `outbound_set_icp`, `outbound_estimate_leads`, `outbound_set_booking_link`, `outbound_set_auto_reply`, `outbound_set_campaign_status` |
| Outbound results | `outbound_list_campaigns`, `outbound_get_stats`, `outbound_list_leads`, `outbound_list_replies`, `outbound_list_threads`, `outbound_get_thread`, `outbound_send_reply` |
| Outbound account | `outbound_pause_all`, `outbound_resume_all`, `outbound_close_account` |
| Intro | `intro_list_campaigns`, `intro_get_funnel`, `intro_run_scan`, `intro_list_asks`, `intro_update_campaign`, `intro_set_campaign_status`, `intro_cancel_asks` |
| Magnet (read only) | `magnet_list_lead_magnets`, `magnet_list_posts`, `magnet_list_captured_leads` |
| Approvals | `list_pending_actions`, `approve_action`, `reject_action` |

## Try asking

- "How did my Marvenn campaigns do this week? Who replied?"
- "Analyze my website and propose three niches to target, then show me sample emails."
- "Show me today's warm replies and draft answers I can approve."
- "Find warm intro paths to VP Sales at Series A SaaS companies."
- "Which of my lead magnet posts brought in the most leads this month?"
- "Pause all my outbound sending."

## Support

- Docs: [marvenn.ai/developers](https://marvenn.ai/developers)
- Privacy: [marvenn.ai/privacy-policy](https://marvenn.ai/privacy-policy) · Terms: [marvenn.ai/terms-of-service](https://marvenn.ai/terms-of-service)
- Email: support@marvenn.ai
