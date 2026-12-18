# Marvenn

Run Marvenn from Claude. Marvenn Outbound finds business buyers that match the audience you describe and sends them personalized cold email. Marvenn Intro finds warm introduction paths through your own LinkedIn network. Marvenn Magnet turns your posts into lead magnets and tracks who comments.

With this connector Claude can report on your campaigns, replies and intro asks, set up and change campaigns, and answer replies. Claude shows you a preview before anything goes to a real person through this connector.

**Server URL:** `https://marvenn.ai/mcp` (Streamable HTTP, OAuth sign-in with your Marvenn account)

## How sending works

Read this before you connect, because Marvenn sends email on its own once you turn a campaign on.

- **Tool calls never send on the first call.** Every tool that can reach a real person returns a preview and a single-use confirm token (valid 10 minutes, tied to the exact content). It only takes effect when Claude calls it again with the token, after you agree.
- **Activating a campaign starts automatic sending.** After you confirm activation, Marvenn sends that campaign's emails on its schedule, up to your daily budget, without asking you about each email. Accounts in Approve mode, and agency-managed accounts, review emails before they send instead.
- **AI auto-reply is on by default for new Outbound campaigns.** When a prospect replies with interest, Marvenn sends a short reply (with your booking link if you set one) without a per-reply preview. You can turn it off per campaign or for all campaigns.
- **Pausing is immediate.** Pausing a campaign, or pausing all Outbound sending, takes effect at once and needs no token.
- **Spend is capped** by the daily budget you set. You are charged only for emails already sent.
- **Cold email carries no tracking.** Opens are never tracked. First emails contain no links except the unsubscribe link in the footer.

## Who the contact data is about, and where it comes from

Some tools return business contact details (name, job title, company, work email, LinkedIn profile link) of people your campaigns reach. These tools only return people already in your own Marvenn account: prospects sourced for your campaigns, people who replied to you, people who commented on your posts, and people in your own network for intro asks. No tool lets you search Marvenn's wider database or look up someone who is not in your account.

**Sources.** Marvenn builds prospect records for your campaigns from:

- Business contact data providers: Prospeo, Icypeas, Apollo and Hunter (person search and work email finding).
- Email verification: MillionVerifier and Bouncer (checks that an address exists; adds no new person).
- Public company information: company websites and public business registries (for example state business filings, SEC EDGAR, IRS exempt-organization data and CMS provider data) for company details such as size, industry and location.
- Public web research (Perplexity, xAI) for recent company news used to personalize a first email.
- Data you provide: contacts you upload or sync from your CRM, your own LinkedIn connections (Intro), and people who comment on your posts (Magnet).

**Legal basis.** Marvenn processes prospects' business contact data on the basis of legitimate interests (GDPR Art. 6(1)(f) and UK GDPR) in business-to-business outreach about products relevant to the person's role, balanced against their rights, with an opt-out in every email. In the United States, cold email follows CAN-SPAM: every message identifies the sender, carries the sender's postal address and has a working opt-out.

**How a listed person can be removed.** Anyone can enter their email address at https://marvenn.ai/privacy/remove, or email privacy@marvenn.ai. Marvenn then deletes the person's record from its shared prospect data and blocks the address for every Marvenn customer, so no further email from Marvenn reaches it. Marvenn keeps only the blocked address, so the person is not added back. A customer that uploaded the person's details itself keeps its own records, but Marvenn will not email the person on that customer's behalf.

## How recipients opt out

Every cold email from Marvenn Outbound ends with an opt-out: either an unsubscribe link on the sender's own domain or the line "If you'd rather not hear from me, just reply "no thanks" and I won't email again." Marvenn holds an email instead of sending it if the opt-out link is missing or not working.

- **Unsubscribe link.** Emails with a link also carry standard one-click unsubscribe headers for mail apps that support them.
- **Reply opt-out.** Marvenn's AI reads every reply. A reply asking to stop is classified as an unsubscribe. On a thread tied to a prospect, the prospect's own address is blocked, not an assistant's. By default, any reply also stops the rest of that sequence.
- **How it is recorded and enforced.** Either kind of opt-out writes a platform-wide opt-out record for the address, marks the person unsubscribed in every Marvenn account that holds them, and flags the shared prospect record as do-not-use. Every cold email is checked against that record just before it sends, so follow-ups already scheduled are dropped, for every Marvenn customer.

Through this connector, `outbound_list_threads` and `outbound_get_thread` show which replies were classified as unsubscribes, and `outbound_get_stats` counts unsubscribes. No tool can remove an opt-out or send to an address that opted out.

## Connect

**Claude (claude.ai, Desktop, Cowork):** Settings, Connectors, Add custom connector, URL `https://marvenn.ai/mcp`, then Connect and sign in with Marvenn.

**Claude Code:**
```bash
claude mcp add --transport http marvenn https://marvenn.ai/mcp
```
Then run `/mcp` and sign in.

**ChatGPT and other OAuth clients:** add a remote MCP server with URL `https://marvenn.ai/mcp` and choose Sign in with Marvenn. The server supports OAuth 2.1 with PKCE (S256), dynamic client registration and RFC 9207 `iss`.

**Clients without OAuth (Cursor, scripts):** create a key at [marvenn.ai/connect-agent](https://marvenn.ai/connect-agent) and send it as a header:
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

**REST:** every tool is also available at `GET https://marvenn.ai/api/v1/tools` and `POST https://marvenn.ai/api/v1/tools/{name}`. Guide: [marvenn.ai/api/v1/docs](https://marvenn.ai/api/v1/docs).

Tools are filtered to the Marvenn apps your account includes (Outbound, Intro, Magnet). A read-only API key (from marvenn.ai/connect-agent) can only run the read tools.

## What each tool can do

Every tool needs you signed in to Marvenn and only sees your own account. Tools that change something need a write connection. "Preview first" means the first call changes nothing and returns a preview and a confirm token.

### Read only (change nothing)

`whoami`, `account_get_status`, `account_list_api_keys`, `account_get_developer_docs`, `list_campaigns`, `get_campaign_stats`, `list_leads`, `list_pending_actions`, `list_agents`, `outbound_list_campaigns`, `outbound_get_campaign`, `outbound_get_icp`, `outbound_get_stats`, `outbound_get_budget`, `outbound_get_business_address`, `outbound_get_website`, `outbound_list_leads`, `outbound_list_replies`, `outbound_list_threads`, `outbound_get_thread`, `outbound_estimate_leads`, `intro_list_campaigns`, `intro_get_funnel`, `intro_list_asks`, `magnet_list_lead_magnets`, `magnet_list_posts`, `magnet_list_captured_leads`.

Of these, `list_leads`, `outbound_list_leads`, `outbound_list_replies` (email only when asked), `outbound_list_threads`, `outbound_get_thread`, `list_pending_actions`, `intro_list_asks` and `magnet_list_captured_leads` return named people's business contact details from your own account. `outbound_estimate_leads` returns a count only.

### Send email or messages to real people

| Tool | What it does | Confirmation |
|---|---|---|
| `outbound_set_campaign_status` (activate or resume) | Starts automatic cold email sending for a campaign, up to the daily budget, with no further per-email approval (unless the account is in Approve mode). Pause is immediate. | Preview first for activate and resume |
| `outbound_resume_all` | Restarts all Outbound sending after a pause. | Preview first |
| `outbound_create_niches` | Creates niche campaigns. On accounts with self-serve auto-send, these can start sending. | Preview first |
| `outbound_send_reply` | Sends one reply in a conversation from your mailbox. | Preview first (recipient, subject, body) |
| `approve_action` | Carries out one queued action: an email, LinkedIn message, post under your name, or intro ask. | Preview first |
| `intro_set_campaign_status` (activate or resume) | Lets Intro start finding matches and queueing asks. Asks still wait in Approvals. Pause is immediate. | Preview first |
| `outbound_set_auto_reply`, `intro_update_campaign` (auto_reply) | Turns on or off the AI auto-reply, which then answers interested replies automatically with no per-reply preview. | Takes effect at once |

### Spend money or change billing

| Tool | What it does | Confirmation |
|---|---|---|
| `outbound_set_daily_budget` | Sets the daily spend ceiling. Raising it lets sourcing and sending spend more from that moment. No charge is made by the call itself. | Takes effect at once |
| `outbound_get_card_setup_link` | Returns a Stripe link where you add a card yourself. No charge. | No change until you use the link |
| `outbound_close_account` | Pauses sending, charges anything owed for emails already sent, cancels the account, removes the card and starts deleting Outbound data. Cannot be undone. | Preview first |

### Delete, cancel or change access

| Tool | What it does | Confirmation |
|---|---|---|
| `reject_action` | Discards one queued action so it never sends. | Takes effect at once |
| `intro_cancel_asks` | Cancels unanswered intro asks. Nobody is notified. | Takes effect at once |
| `account_create_api_key` | Creates a read or write API key (shown once) that can use this account. | Takes effect at once |
| `account_revoke_api_key` | Revokes a key; anything using it stops working. | Takes effect at once |
| `outbound_pause_all` | Pauses all Outbound sending. | Takes effect at once |

### Change settings (nothing is sent by the call)

| Tool | What it does |
|---|---|
| `create_campaign`, `outbound_create_campaign` | Create a draft campaign. Nothing sends until it is activated. New Outbound campaigns have auto-reply on unless you set `auto_reply` false. |
| `outbound_update_campaign`, `outbound_set_icp`, `outbound_set_booking_link` | Change a campaign's name, audience, reply alerts, targeting or booking link. Changes apply to future emails and auto-replies. |
| `outbound_set_business_address` | Saves the postal address in every cold email footer. Saving it releases emails that were held because the address was missing. |
| `outbound_set_website`, `outbound_propose_niches` | Save the website and analyze it to suggest niches. Nothing is created. |
| `intro_run_scan` | Searches your network for warm paths and queues asks in Approvals. Nothing is sent until each ask is approved. |
| `intro_update_campaign` | Changes an Intro campaign's booking link, daily ask cap or auto-reply. |

## Privacy and support

- Privacy policy: https://marvenn.ai/privacy-policy (section 3.7, "Prospect data and opt-outs")
- Terms: https://marvenn.ai/terms-of-service
- Developer docs: https://marvenn.ai/developers
- Support: support@marvenn.ai
- Removal: https://marvenn.ai/privacy/remove or privacy@marvenn.ai
