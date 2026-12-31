# contentgrove

Cursor plugin that connects agents to [contentgrove](https://contentgrove.io) through contentgrove's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server.

See which YouTube videos drive sales for your business. Compare them by clicks, booked calls, leads, and revenue. Set up the tracking in chat: add the tracking code to your website, create tracking links, events, and funnels, and find links in your video descriptions that aren't tracked yet.

## Install

1. Open **Cursor Settings -> Plugins**.
2. Search for **contentgrove**.
3. Click **Install**, then complete the contentgrove sign-in prompt.

Or run `/add-plugin contentgrove` in chat.

## Try asking

- Help me set up contentgrove
- Which videos brought the most revenue last month?
- Which videos get lots of views but hardly any booked calls?

## MCP

```json
{
  "mcpServers": {
    "contentgrove": {
      "type": "http",
      "url": "https://app.contentgrove.io/api/mcp",
      "placement": "server"
    }
  }
}
```

contentgrove supports OAuth with dynamic client registration, so there is no client ID or API key to configure. Each person signs in with their own contentgrove account.

## What agents can do

| Category | Tools |
| --- | --- |
| Setup and tracking code | `get_setup_status`, `get_tracking_install_instructions`, `check_tracking_install`, `get_tracking_health` |
| Reports | `get_analytics_overview`, `get_video_performance`, `get_link_performance`, `get_funnel_stage_counts`, `get_geo_device_breakdown` |
| Videos and activity | `get_video`, `check_video_links`, `list_activity`, `get_contact_journey` |
| Tracking links | `list_tracking_links`, `create_tracking_link`, `update_tracking_link`, `update_tracking_link_tags`, `delete_tracking_link` |
| Tags | `list_tags`, `create_tag`, `update_tag`, `delete_tag` |
| Events | `list_event_definitions`, `create_event_definition`, `update_event_definition`, `archive_event_definition` |
| Funnels | `list_funnels`, `create_funnel`, `update_funnel`, `delete_funnel` |
| Workspaces and help | `list_workspaces`, `get_workspace`, `get_playbook`, `search_docs`, `get_docs_page` |

## Skills

| Skill | What it does |
| --- | --- |
| `contentgrove-setup` | Guides a person from an empty workspace to a confirmed test event |
| `contentgrove-install` | Puts the tracking code on a website and checks that it works |
| `contentgrove-links` | Finds links that aren't tracked yet and creates tracking links for videos |
| `contentgrove-reports` | Reports on videos, links, leads, and revenue |

The skills are plain instructions, without scripts.

## Notes

- Each person chooses during sign-in which workspaces the connection covers and whether it may make changes.
- The skills ask before they change something the person didn't spell out, and before they delete a link that is still in use.

## Docs

- Website: https://contentgrove.io
- Help center: https://help.contentgrove.io
- Support: support@contentgrove.io
- Privacy: https://contentgrove.io/privacy
- Terms: https://contentgrove.io/terms
- Server URL: https://app.contentgrove.io/api/mcp

Logo is the contentgrove logo from the vendor's plugin submission.

## License

MIT
