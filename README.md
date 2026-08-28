# Hrizn for Antigravity

![Google Antigravity](assets/antigravity.svg)

Connect **Antigravity CLI**, **Antigravity 2.0**, or **Antigravity IDE** to your
Hrizn dealership data. After a one-time sign-in, you can ask about live
inventory, published content, IdeaCloud research, OEM ad compliance, reviews,
social posts, and local market pricing.

**MCP URL:** `https://mcp.app.hrizn.io/mcp`

You do not need an API key. Hrizn uses OAuth. Native Antigravity prefers a
Client ID Metadata Document (CIMD); Dynamic Client Registration (DCR) remains
available if the client registers locally.

---

## 1. Save a dealership grant first

Do this once in Hrizn. Skipping it is the most common “no tools” failure.

1. Sign in at [app.hrizn.io](https://app.hrizn.io).
2. Open **MCP** in the left navigation.
3. Select at least one dealership and **Save**.

Granted rooftops need **Teams or higher with API Access**. Hrizn Market Maker
and Social Hub publishing need **Unlimited** on that grant.

Full product guide: [Hrizn MCP](https://api-docs.hrizn.io/guides/hrizn-mcp).

---

## 2. Install Antigravity CLI

Install or upgrade Google's native Antigravity CLI on macOS or Linux:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Open a new terminal and verify the `agy` command is available:

```bash
agy --version
```

If `agy` is not found, add its default install directory to your shell:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Official setup guide: [Install Antigravity CLI](https://antigravity.google/docs/cli/install/).

## 3. Install the Hrizn plugin

Install directly from the public Git repository:

```bash
agy plugin install https://github.com/Horizn-Cloud/hrizn-antigravity-plugin.git
agy plugin list
```

You should see the `hrizn` plugin with its MCP server and `hrizn-mcp` skill.

To install from a local clone instead:

```bash
git clone https://github.com/Horizn-Cloud/hrizn-antigravity-plugin.git
agy plugin install ./hrizn-antigravity-plugin
```

Antigravity stages the plugin in its global plugin directory. Use the CLI to
manage it:

```bash
agy plugin disable hrizn
agy plugin enable hrizn
agy plugin uninstall hrizn
```

Official plugin guide: [Plugins & skills](https://antigravity.google/docs/cli/plugins/).

## 4. Sign in with Hrizn OAuth

Launch Antigravity:

```bash
agy
```

1. Enter `/mcp` to confirm that the `hrizn` server is loaded.
2. Open Agent Settings with `Cmd+,` on macOS or `Ctrl+,` on Windows/Linux.
3. Open **Customizations**, find `hrizn`, and click **Authenticate**.
4. Complete Hrizn sign-in in your browser.
5. Copy the authorization code back into Antigravity if requested.

Tokens stay on your machine and refresh automatically.

For Antigravity 2.0 or IDE, open **Settings → Customizations**, find `hrizn`
under Installed MCP Servers, and click **Authenticate**.

Hrizn's plugin declares only the remote `serverUrl`; no client ID, secret, API
key, or token is bundled in this repository. Antigravity discovers Hrizn's OAuth
metadata on the MCP host. CIMD is preferred; DCR still works if the client
registers a local public client.

---

## 5. Try it

- “Which rooftops am I connected to? Brief me on lot aging for the primary store.”
- “Find 2024–2025 RAV4s under $40,000 and outline a landing page from dealer context.”
- “Check this ad copy for OEM compliance. Don’t apply fixes until I confirm.”
- “Draft replies to unanswered one- and two-star reviews and publish only what I approve.”
- “Compare local days supply and flag price-cut candidates for 90-day trucks.”

Writes (publish, delete, review replies, social posts) ask for confirmation
first. That is expected.

---

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `agy: command not found` | Open a new terminal or add `$HOME/.local/bin` to `PATH`. |
| Plugin install fails | Use the full Git URL: `agy plugin install https://github.com/Horizn-Cloud/hrizn-antigravity-plugin.git`. |
| Plugin is installed but Hrizn is disconnected | Launch `agy`, enter `/mcp` to inspect the server, then open Settings → Customizations and authenticate `hrizn`. |
| `mcp_grant_required` or no tools | Save a dealership on **MCP** in Hrizn, then authenticate again. |
| OAuth page, then still no tools | Confirm the grant is saved for the **same** Hrizn user you signed in as. |
| Antigravity has no Authenticate action | Reload the server from `/mcp`; if needed, reinstall the plugin and confirm `mcp_config.json` contains the Hrizn `serverUrl`. |
| Market or social writes denied | Those need **Unlimited** on the granted rooftop. Reads still work on Teams+ with API Access. |
| A write asks for approval | Approve only after you review the proposed change. |

Need a human? [hrizn.io/support](https://hrizn.io/support)

---

## License

[MIT](LICENSE)
