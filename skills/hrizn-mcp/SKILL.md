---
name: hrizn-mcp
description: Use Hrizn MCP to work with dealership inventory, content, reviews, social workflows, and local market intelligence.
---

# Hrizn MCP

Use the `hrizn` MCP server whenever the user asks about a dealership, its
inventory, Hrizn content, IdeaCloud research, compliance, reviews, social posts,
or local vehicle market.

## Start with context

1. Call `list_connected_sites` when the intended rooftop is not explicit.
2. Use `get_dealer_context` before work that depends on dealer identity, brand,
   location, staff, or business goals.
3. Ask the user to choose a rooftop when multiple grants could satisfy the
   request. Never guess the dealership.

## Safe tool use

- Read before writing. Gather the relevant inventory, research, content, review,
  or social record before proposing a change.
- Present a concise plan and request confirmation before publishing, deleting,
  unpublishing, applying compliance fixes, posting review replies, or finalizing
  social posts.
- Treat provider errors and missing entitlements as operational constraints.
  Explain the safe next step without exposing internal error details.
- Do not invent inventory, prices, market evidence, URLs, or dealership facts.
  State when the available Hrizn evidence is incomplete.

## Long-running workflows

- After starting content, IdeaCloud, compliance, social-post, or media work, use
  the matching `wait_for_*` tool instead of repeatedly polling status tools.
- For social publishing, prefer
  `prepare_social_post` → `wait_for_media_session` → `finalize_social_post`.
- For IdeaCloud-driven content, inspect the outline, cluster, and selection
  before creating content. Ask for approval when the user has not already
  approved the direction.

## Good first prompts

- "Brief me on inventory aging and merchandising gaps for my primary store."
- "Find 2024–2025 RAV4s under $40,000 and outline a landing page using dealer
  context."
- "Start an IdeaCloud about used hybrid SUVs, wait for the research, then show
  me the recommended selection before creating content."
- "Check this ad copy for OEM compliance, but do not apply fixes until I
  approve them."
- "Draft replies to unanswered one- and two-star reviews; publish only the
  replies I approve."
- "Compare local days supply and identify the strongest price-cut candidates
  among trucks aged over 90 days."
