# oroForge MCP server

[![mcptry](https://mcptry.com/badge/com.oroforge/oroforge)](https://mcptry.com/servers/com.oroforge/oroforge)

Connect the AI agent you already use to [oroForge](https://www.oroforge.com/features/mcp-server), PLM for hardware teams. Agents can read and edit your BOMs, parts and projects, check part stock and pricing, and open engineering change orders. Every change is in the audit log, and only a person can approve a change order.

This is a hosted, remote MCP server. There is nothing to install or run. Claude connects in a couple of clicks, and any agent that supports remote MCP servers can connect the same way.

| | |
|---|---|
| Server URL | `https://app.oroforge.com/mcp` |
| Transport | Streamable HTTP |
| MCP version | 2026-07-28 |
| Auth | OAuth sign-in with your oroForge account; clients register with a Client ID Metadata Document (Dynamic Client Registration isn't supported) |
| Registry name | `com.oroforge/oroforge` ([MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.oroforge/oroforge)) |
| Requires | oroForge Team plan, including the Team trial |
| Product page | [oroforge.com/features/mcp-server](https://www.oroforge.com/features/mcp-server) |
| Full docs | [oroforge.com/docs/agents](https://www.oroforge.com/docs/agents) |

## How connecting works

1. Add the oroForge MCP server URL to your agent.
2. Your agent opens an oroForge sign-in page. Sign in with your oroForge account.
3. oroForge shows which agent is asking, by its verified web domain, and asks what it may do:
   - **Read only:** look things up, change nothing.
   - **Read & write:** also create and edit, within your role's permissions.
4. Select **Continue**. You return to your agent, and the oroForge tools are ready.

Try asking: *"What projects do I have in oroForge?"*

### Claude (web, Desktop, mobile)

Settings → Connectors, then find **oroForge** in the directory, or choose **Add custom connector** and enter `https://app.oroforge.com/mcp`. Select **Connect** and sign in.

### Claude Code

```bash
claude mcp add --transport http oroforge https://app.oroforge.com/mcp
```

Then run `/mcp`, choose **oroforge** and sign in.

### Other agents

Any agent or AI app that lets you add a remote MCP server can connect. Look for a setting named something like **Connectors**, **Integrations** or **MCP servers**, add the server URL and follow the sign-in steps above. The agent needs to support the current MCP version and OAuth with Client ID Metadata Documents.

oroForge identifies an agent by the web domain that hosts its client metadata, never by the name it gives itself. That domain is what you see when you connect and in your audit log. If your agent can't connect, email us and tell us which agent you're using.

## What an agent can do

**Read**
- Projects, BOMs (including sub-assemblies), parts and custom part designs
- Change orders and their changes
- History: who changed what and when
- The text of attached files, such as datasheets and drawings
- Manufacturing readiness of a BOM: missing part numbers, costs or files

**Create and edit** (Read & write only)
- Parts, BOMs and line items
- Custom parts and sub-assemblies
- Projects
- File attachments on parts and designs

**Change orders**
- Open, update, submit and cancel engineering change orders (ECOs).
- An agent never approves a change order or requests changes on one. Only a person can.

**Sourcing**
- Distributor stock and pricing for your parts, where your organization has sourcing turned on.

## What an agent can't do

- Approve change orders or request changes on them.
- Change organization settings, billing, users or roles.
- Do anything your own account can't. A Viewer's agent is always read-only, and an agent never sees projects you can't.

Owners control agent access for the whole organization under **Organization Settings → AI Agent Access** (Read & write, Read only or Off), and can see and disconnect every connected agent.

## Example prompts

- "Import this BOM into a new project called Motor Controller Rev B."
- "Which parts in the Duo BOM have no manufacturer part number?"
- "Check stock and price for every part in this BOM and list anything under 1,000 in stock."
- "Open a change order to replace the 10k resistors in the main board with 1% parts, then submit it to Sam for review."

## Support

Email contact@oroforge.com. [Privacy policy](https://www.oroforge.com/privacy).
