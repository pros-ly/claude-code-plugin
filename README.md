# Pros.ly for Claude Code & Claude Connectors

Connect Claude Code, Claude Desktop, or Claude.ai to **Pros.ly** (`https://www.pros.ly/api/mcp`) to read published guides, build multi-section courses and organization communities, create and revise private Markdown drafts in Studio, upload images and videos, query Studio analytics and reader discussions, and publish reviewed revisions.

## Install in Claude Code from the Pros.ly Marketplace

Run these commands to add the Pros.ly catalog and install the plugin across projects:

```sh
claude plugin marketplace add https://www.pros.ly/account/mcp/downloads/claude-marketplace.json
claude plugin install prosly@prosly
```

Start a Claude Code session, open `/mcp`, select `plugin:prosly:prosly`, and authenticate in your browser.

## Connect Directly via CLI

You can also add the remote Streamable HTTP server directly:

```sh
claude mcp add --scope user --transport http --client-id prosly-claude-code --callback-port 48655 prosly https://www.pros.ly/api/mcp
claude mcp login prosly
```

> **Automatic OAuth Client ID Metadata Documents (CIMD):** Pros.ly natively advertises `client_id_metadata_document_supported: true` in `/.well-known/oauth-authorization-server`. Versions of Claude Code (`https://claude.ai/oauth/claude-code-client-metadata`) and Claude.ai (`https://claude.ai/oauth/mcp-oauth-client-metadata`) that present an HTTPS Client ID Metadata Document can also connect directly to `https://www.pros.ly/api/mcp` without supplying a static client ID.

## Load the Plugin for a Single Session

```sh
claude --plugin-url https://www.pros.ly/account/mcp/downloads/prosly-claude-code.zip
```

Or download the archive locally and run `claude --plugin-dir ./prosly-claude-code.zip`.

## Connect on Claude.ai / Claude Desktop

1. Open **Customize → Connectors** and add a custom connector named **Pros.ly** with URL `https://www.pros.ly/api/mcp` (or connect from the official Claude Connectors Directory).
2. Sign in directly using Claude's built-in OAuth discovery (CIMD), or choose **Use your own OAuth client** with Client ID `prosly-claude` and an empty Client Secret (callback `https://claude.ai/api/mcp/auth_callback`).
3. Select the permissions you want to grant on the Pros.ly consent page and click **Allow access**.

## Permissions & Available Tools (40 Creator Tools)

| Scope | Tools | Capabilities |
| --- | --- | --- |
| `guides:read` | `search_guides`, `read_guide`, `public_stats` | Search and read published guides (canonical Markdown + URLs) and view platform totals. |
| `drafts:read` | `list_drafts`, `read_draft` | List and read your private Studio drafts and Studio edit links. |
| `drafts:write` | `create_draft`, `update_draft` | Create and revise unpublished Markdown drafts with `expectedRevision` safety. |
| `media:upload` | `begin_media_upload`, `finish_media_upload`, `import_media_from_url`, `prepare_large_media_upload`, `finalize_large_media_upload`, `generate_ai_banner` | Upload (via `www.pros.ly`) or import PNG/JPEG/WebP covers & images (≤ 3 MiB) and MP4/WebM animations (≤ 10 MiB), stream multi-GB videos, or generate AI banners. |
| `guides:publish` | `publish_draft` | Publish an explicitly approved draft revision. |
| `revisions:read` | `list_guide_revisions`, `read_guide_revision` | Read pending private working copies of published guides. |
| `revisions:write` | `save_guide_revision` | Save edits to a published guide’s private working copy without altering the live page. |
| `revisions:read` + `guides:publish` | `publish_guide_revision` | Release an approved working-copy revision to the live guide URL. |
| `orgs:read`, `orgs:write` | `get_plan_and_pricing_status`, `list_my_organizations`, `create_organization`, `update_organization`, `assign_organization_member` | Inspect plan eligibility, create/update Organizations, and manage team members. |
| `courses:read`, `courses:write` | `list_courses`, `get_course_curriculum`, `upsert_course`, `upsert_course_section`, `delete_course_section`, `reorder_course_sections`, `attach_guide_to_section`, `remove_guide_from_section`, `create_guide_in_section` | Build and manage nested `Courses -> Sections -> Guides` curricula. |
| `communities:read`, `communities:write` | `get_community_portal`, `update_community_settings`, `create_community_post`, `create_community_event` | Manage Community Hubs, discussion spaces, posts, and live events. |
| `analytics:author` | `author_analytics`, `author_guide_metrics`, `author_activity`, `revenue_analytics` | Query Studio views, 14-day daily velocity, reading depth, reaction breakdowns, shares, per-guide leaderboards, reader discussions, and creator payouts. |

## Starter Prompts

- **Research:** *“Use Pros.ly to search for a published guide about critical thinking techniques for developers using AI and give me its canonical URL.”*
- **Drafting:** *“Create a private Pros.ly draft from these architecture notes and share its Studio review link.”*
- **Studio analytics & discussions:** *“Check my Pros.ly Studio analytics, rank my guides by interactions this week, and summarize any unanswered reader comments.”*
- **Publishing:** *“I reviewed revision `<uuid>` in Studio—publish that exact revision and return its live URL.”*

## References, Support & License

- [Developer Documentation](https://www.pros.ly/docs) · [Connect your agent](https://www.pros.ly/docs/connect) · [Tool reference](https://www.pros.ly/docs/tools) · [Manage connected clients](https://www.pros.ly/account#connections-heading)
- [Support](https://www.pros.ly/support) (`support@pros.ly`) · [Privacy Policy](https://www.pros.ly/privacy) · [Terms of Service](https://www.pros.ly/terms)
- [Claude Code MCP docs](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers) · [Claude custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Distributed under the [MIT License](LICENSE) (`Copyright (c) 2026 WellSpun LLC`). Hosted service governed by the [Pros.ly Terms](https://www.pros.ly/terms).
