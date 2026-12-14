# oroForge MCP server

Connect Claude and other AI agents to [oroForge](https://www.oroforge.com), PLM for hardware teams. Agents can read and edit your BOMs, parts and projects, check part stock and pricing, and open engineering change orders. Every change is in the audit log, and only a person can approve a change order.

This is a hosted, remote MCP server. There is nothing to install or run.

| | |
|---|---|
| Endpoint | `https://app.oroforge.com/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth sign-in with your oroForge account |
| Registry name | `com.oroforge/oroforge` ([MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.oroforge/oroforge)) |
| Requires | oroForge Team plan, including the Team trial |
| Full docs | [oroforge.com/docs/agents](https://www.oroforge.com/docs/agents) |

## Connect

**Claude (web, Desktop, mobile):** Settings → Connectors → Add custom connector, then enter `https://app.oroforge.com/mcp`. Select **Connect** and sign in.

**Claude Code:**

```bash
claude mcp add --transport http oroforge https://app.oroforge.com/mcp
```

Then run `/mcp`, choose **oroforge** and sign in.

When you sign in you choose what the agent may do:

- **Read only:** look things up, change nothing.
- **Read & write:** also create and edit, within your role's permissions.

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
- Live stock and pricing for your parts from electronics distributors, where your organization has sourcing turned on.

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
