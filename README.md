# Hrizn for Google Antigravity

![Google Antigravity](assets/antigravity.svg)

Connect Google Antigravity to Hrizn's hosted Model Context Protocol server for
live dealership inventory, dealer context, content, IdeaCloud research,
compliance, reviews, social workflows, and local market intelligence.

## Before installation

1. Sign in at [app.hrizn.io](https://app.hrizn.io).
2. Open **MCP** in the left navigation.
3. Select at least one dealership and save the grant.

Granted dealerships need Teams or higher with API Access. Market Maker tools
and Social Hub write tools can require additional entitlements.

## Install with Antigravity CLI

Clone the plugin, then install its root folder:

```bash
git clone https://github.com/Horizn-Cloud/hrizn-antigravity-plugin.git
agy plugin install ./hrizn-antigravity-plugin
agy plugin list
```

## Install manually

For Antigravity IDE or Antigravity 2.0, copy the entire cloned folder to one of
these locations:

- Global: `~/.gemini/config/plugins/hrizn/`
- Workspace: `.agents/plugins/hrizn/` or `_agents/plugins/hrizn/`

For Antigravity CLI's global staged plugins, use
`~/.gemini/antigravity-cli/plugins/hrizn/`. Prefer `agy plugin install` so the
CLI performs the staging.

Keep `plugin.json`, `mcp_config.json`, and `skills/` together in the destination
folder.

## Authenticate

The plugin configures Hrizn as a remote Streamable HTTP MCP server:

```text
https://mcp.app.hrizn.io/mcp
```

No API key or OAuth client credentials belong in the plugin. Hrizn supports
Dynamic Client Registration, so Antigravity starts OAuth automatically.

In Antigravity:

1. Open **Settings**.
2. Choose **Customizations**.
3. Find Hrizn under **Installed MCP Servers** and click **Authenticate**.
4. Complete Hrizn sign-in in the browser, copy the authorization code when
   prompted, and submit it in Antigravity.

Antigravity stores and refreshes the resulting tokens locally.

## Permissions

Antigravity defaults unconfigured MCP tools to **Ask**. Keep approval enabled
for write and delete tools. If desired, allow individual read tools or use
`mcp(hrizn/*)` only after reviewing the tools available to your Hrizn account.

## Example requests

- "Which rooftops am I connected to? Brief me on lot aging for the primary
  store."
- "Find 2024–2025 RAV4s under $40,000 and outline a landing page from dealer
  context."
- "Check this ad copy for OEM compliance; don't apply fixes until I confirm."
- "Draft replies to unanswered one- and two-star reviews and publish only what
  I approve."
- "Compare local days supply and flag price-cut candidates for 90-day trucks."

## Troubleshooting

- **Grant required:** Save at least one dealership on the Hrizn MCP page, then
  authenticate again.
- **Authenticate is missing:** Confirm `mcp_config.json` uses `serverUrl`, not
  `url` or `httpUrl`, and does not include placeholder OAuth credentials.
- **Tools are missing:** Refresh the installed MCP server after changing a grant
  or entitlement.
- **A write requires approval:** This is expected. Approve the action only after
  reviewing the proposed change.

## License

[MIT](LICENSE)
