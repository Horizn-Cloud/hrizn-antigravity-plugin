# Hrizn MCP

You are connected to Hrizn's dealership MCP server. Use it for live inventory,
dealer context, published content, IdeaCloud research, OEM ad compliance,
reviews, social workflows, and local market intelligence.

## Before tools will work

The user must:

1. Sign in at https://app.hrizn.io
2. Open **MCP** in the left navigation
3. Select at least one dealership and save the grant

If a tool returns `mcp_grant_required`, send them back to that page. Do not
invent inventory, prices, or dealer facts.

## How to start

1. Call `list_connected_sites` when the rooftop is not explicit.
2. Call `get_dealer_context` before work that depends on brand, location, or
   dealer DNA.
3. Ask which rooftop to use when more than one grant could apply.

## Safety

- Read before writing.
- Confirm with the user before publishing, deleting, unpublishing, applying
  compliance fixes, posting review replies, or finalizing social posts.
- Prefer `wait_for_*` tools instead of tight poll loops.
- For social posts: `prepare_social_post` → `wait_for_media_session` →
  `finalize_social_post`.

Granted rooftops need Teams or higher with API Access. Market Maker and Social
Hub publishing require Unlimited on the grant.
