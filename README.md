# Fixture MCP server

Fixture is an agentic GTM suite and AI-native CRM for founder-led startups and early GTM teams. Its remote MCP server lets your AI assistant find new customers, read each customer's full history from email, meetings, and Slack, and update Accounts, Contacts, Deals, Leads, and Tasks in Fixture. It works with Claude, ChatGPT, Codex, Cursor, VS Code, and any other Streamable HTTP MCP client.

Fixture hosts the server, so there is nothing to install or run. Add the endpoint below to your client, sign in to Fixture in your browser, and approve the access your client gets.

| | |
| --- | --- |
| Endpoint | `https://api.fixture.app/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.0 in the browser, with automatic client registration |
| Registry name | `ai.fixture/crm` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.fixture/crm) |
| Setup guide | [www.fixture.ai/docs/guides/agents/fixture-mcp](https://www.fixture.ai/docs/guides/agents/fixture-mcp) |

This repository holds the server's documentation and client configuration files. The server itself runs at Fixture.

## What the server does

Fixture builds Accounts, Contacts, Deals, and Tasks from your email, calendar, meeting notes, Slack, Stripe, and PostHog. The MCP server gives your AI assistant the same records, so it can answer questions about a customer and make the CRM updates you ask for.

With the server connected, your assistant can:

- Find new customers: query companies and business contacts by industry, headcount, job title, and seniority, then save the ones you pick as Leads.
- Read a customer's full history: records, Activity timelines, Notes, and Meeting content, including transcripts, within the permissions you grant.
- Search Accounts, Contacts, Deals, and Leads with one fuzzy query.
- Create and update Accounts, Contacts, Deals, and Leads, add Notes, move Deals between Stages, and convert a Lead into an Account and Contact, optionally with a Deal.
- Read Pipelines with Deal counts and values, and list your overdue and upcoming Tasks.

## Tools

Every tool name starts with `fixture_`. Your client discovers the tools when it connects. The list it sees depends on your Fixture role, the permissions you approve, and the features your Organization has turned on, so it can include more tools than the ones below.

| Tool | What it does | Changes data |
| --- | --- | --- |
| `fixture_search` | Searches Accounts, Contacts, Deals, and Leads with one query | No |
| `fixture_read_accounts` | Lists, searches, or reads Accounts, including Account memory evidence | No |
| `fixture_read_contacts` | Lists, searches, or reads Contacts | No |
| `fixture_read_deals` | Lists, searches, or reads Deals | No |
| `fixture_read_leads` | Lists, searches, or reads Leads | No |
| `fixture_read_tasks` | Lists or reads Tasks, summarizes overdue and upcoming Tasks, and lists Task Statuses | No |
| `fixture_read_meetings` | Lists, searches, or reads Meetings, and lists upcoming Meetings | No |
| `fixture_read_pipelines` | Lists Pipelines and returns a Deal snapshot with Stage totals | No |
| `fixture_read_artifacts` | Lists, searches, or reads Artifacts | No |
| `fixture_read_lead_lists` | Lists Lead Lists or reads the Leads in one | No |
| `fixture_read_customer_agents` | Lists or reads Customer Agents, when available | No |
| `fixture_describe_crm_schema` | Describes record types and custom field definitions | No |
| `fixture_query_companies` | Finds companies by industry, headcount, domain, and other fields | No |
| `fixture_query_people` | Finds business contacts by job title, seniority, company, and other fields | No |
| `fixture_manage_accounts` | Creates or updates Accounts | Yes |
| `fixture_manage_contacts` | Creates or updates Contacts | Yes |
| `fixture_manage_deals` | Creates or updates Deals and replaces a Deal's Contacts | Yes |
| `fixture_manage_leads` | Creates, updates, or converts Leads | Yes |
| `fixture_manage_notes` | Adds or edits your Notes on a record | Yes |
| `fixture_manage_tasks` | Creates, assigns, completes, reopens, or reschedules Tasks | Yes |
| `fixture_manage_pipelines` | Creates or updates Pipelines | Yes |
| `fixture_manage_pipeline_stages` | Creates, updates, or reorders Stages in a Pipeline | Yes |
| `fixture_manage_lead_lists` | Creates, renames, archives, or restores Lead Lists and changes their Leads | Yes |
| `fixture_manage_custom_fields` | Creates, updates, archives, or restores custom field definitions (Owners only) | Yes |
| `fixture_delete_record` | Permanently deletes one record | Yes, permanently |

`fixture_query_companies` and `fixture_query_people` need the `research:read` permission, and Organization usage limits apply. The [setup guide](https://www.fixture.ai/docs/guides/agents/fixture-mcp) documents each tool's arguments.

## Connect your client

You need a Fixture account. To get access, visit [www.fixture.ai](https://www.fixture.ai). In Fixture, **Settings → MCP → Set up manually** shows instructions for each client.

### Claude Code

```sh
claude mcp add --transport http fixture-crm https://api.fixture.app/api/mcp
```

### Codex

```sh
codex mcp add fixture-crm --url https://api.fixture.app/api/mcp
```

### Claude and Claude Desktop

1. Open **Customize → Connectors**, or **Organization settings → Connectors** to add it for a Team or Enterprise Organization.
2. Click **Add**, then **Add custom connector**.
3. Paste `https://api.fixture.app/api/mcp`, name it **Fixture**, and click **Continue**.
4. Choose **OAuth**. If Claude asks how to identify itself, choose **Automatic registration (DCR)**.
5. In a conversation, open **+ → Connectors** and turn on **Fixture**.

On Team plans, an Owner or Primary Owner adds the connector first, then each member connects with their own Fixture sign-in.

### ChatGPT

Full read and write support needs a ChatGPT Business or Enterprise/Edu workspace.

1. Open [Plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
2. Name it **Fixture** and paste `https://api.fixture.app/api/mcp` under **Connection**.
3. Choose **OAuth** and leave the client credentials empty.
4. Review the warning, then select **Create as a plugin** and install it.
5. In a new chat, type **@** and select **Fixture**.

### Cursor

Add Fixture to `~/.cursor/mcp.json` or your project's `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "fixture": {
      "url": "https://api.fixture.app/api/mcp"
    }
  }
}
```

### VS Code

Add Fixture to `.vscode/mcp.json` in your workspace, or run **MCP: Add Server** and choose **HTTP**:

```json
{
  "servers": {
    "fixture": {
      "type": "http",
      "url": "https://api.fixture.app/api/mcp"
    }
  }
}
```

### Other MCP clients

Add Fixture as a remote Streamable HTTP server with the URL `https://api.fixture.app/api/mcp`. Many clients read this format, which is also in [`.mcp.json`](.mcp.json):

```json
{
  "mcpServers": {
    "fixture": {
      "type": "http",
      "url": "https://api.fixture.app/api/mcp"
    }
  }
}
```

## Authentication and permissions

The first time your client connects, Fixture opens its sign-in page in your browser. You choose an Organization and review the permissions the client asks for, then return to your client. No API key or environment variable is needed.

| Permission | What it allows |
| --- | --- |
| `crm:read` | Read Accounts, Contacts, Deals, Leads, Pipelines, and Activity |
| `crm:write` | Create, update, or delete CRM records and Notes |
| `research:read` | Query company and business contact data |
| `tasks:read` | Read Tasks and Task Statuses |
| `tasks:write` | Create, update, complete, or delete Tasks |
| `users:read` | Read the user directory for assignment and mentions |

Your Fixture role still applies. Approving a permission never gives the client more access than your role has in that Organization.

To disconnect a client, open **Settings → MCP → Connected clients** in Fixture and click **Disconnect**, then remove Fixture from the client. To change Organizations or permissions, disconnect and connect again.

If your client can't use OAuth, an Organization Owner can create a dedicated API key with permissions set to **All** in **Settings → API Keys** and send it as `Authorization: Bearer YOUR_API_KEY` from the client's secure credential field. The key grants full access, so revoke it when you no longer need it, and never paste it into a chat or a URL.

## Example prompts

Once Fixture is connected, try:

- "Find B2B startups similar to our best customers and save the top matches as Leads."
- "Find VP Sales contacts at Series A fintech companies in New York."
- "Prep me for my 2pm call with Acme."
- "Summarize everything we've discussed with Acme and what's still open."
- "How does my sales pipeline look this week?"
- "Which Deals haven't moved in 14 days?"
- "What are my overdue follow-ups on open Deals?"
- "Here are my notes from the Acme call. Log them in Fixture and add follow-up Tasks for next week."
- "Move the Acme Deal to Proposal and record what we agreed."

## What the tools can change

The manage tools create and update records in the Organization you chose at sign-in, and `fixture_delete_record` deletes a record permanently. Review every write and delete in your client before you approve it. The tools don't send email or messages, and company and people queries don't save results as records unless you ask.

## Data and privacy

Fixture sends data to your client only when the client calls a tool, and only from the Organization and permissions you approved. See Fixture's [Privacy Policy](https://www.fixture.ai/privacy) and [Terms of Service](https://www.fixture.ai/terms).

## Support

If the connection fails, disconnect the client in **Settings → MCP → Connected clients**, remove Fixture from your client, and connect again. If the problem continues, email [support@fixture.app](mailto:support@fixture.app) with the client name and the error message. Don't include access tokens or API keys.

## More from Fixture

- [Fixture MCP setup guide](https://www.fixture.ai/docs/guides/agents/fixture-mcp)
- [Fixture CLI](https://www.fixture.ai/docs/guides/agents/fixture-cli)
- [Fixture API reference](https://www.fixture.ai/docs/api-reference/overview)
- [Fixture plugin for Claude](https://github.com/fixture-inc/claude-plugin)

## License

The documentation and configuration files in this repository are available under the [MIT License](LICENSE).
