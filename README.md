# Funnel MCP

Connect your AI agent to Funnel marketing data. Compare cross-channel performance, track pacing against budgets and targets, and analyze campaigns directly from your MCP-compatible client.

With the Funnel MCP server, you can:

- **Compare performance across channels** using consistent metrics from 600+ marketing and sales platforms.
- **Track pacing** against budgets and revenue targets.
- **Drill into campaigns, ads, creatives, and keywords** to understand performance drivers.
- **Use your Funnel semantics and business context** instead of relying only on raw platform data.

## Server URLs

| Region | URL |
|--------|-----|
| Global (default) | `https://mcp.ai.funnel.io/mcp` |
| EU data residency | `https://mcp.eu.ai.funnel.io/mcp` |

All repository and catalog manifests use the global endpoint. If your Funnel workspace requires EU data residency, use the EU URL in manual client configurations.

## Installation

### ChatGPT

Find **Funnel** in the ChatGPT app directory and connect your Funnel account. See [Connect Funnel MCP to ChatGPT](https://help.funnel.io/en/articles/16522580).

### Claude

Open **Customize → Connectors**, find **Funnel** in the Connectors Directory, and connect your account. See [Connect Funnel MCP to Claude](https://help.funnel.io/en/articles/15170890).

### Claude Code

Add Funnel as a remote HTTP server. See [Connect Funnel MCP to Claude Code](https://help.funnel.io/en/articles/16526897).

```bash
claude mcp add --transport http funnel https://mcp.ai.funnel.io/mcp
```

### Cursor

Open **Settings → MCP** and add:

```json
{
  "mcpServers": {
    "funnel": {
      "url": "https://mcp.ai.funnel.io/mcp",
      "auth": {
        "CLIENT_ID": "4HiYmsg53mSStXa3UqfStADOhZ1tF6Y0"
      }
    }
  }
}
```

### Codex

Add the Funnel marketplace:

```text
codex plugin marketplace add funnel-io/funnel-mcp
```

Then run `/plugins` in Codex and install `funnel`.

### Antigravity CLI

Install the repository as a native Antigravity plugin:

```text
agy plugin install https://github.com/funnel-io/funnel-mcp
```

Then run `/mcp` in Antigravity CLI to authenticate and inspect the Funnel server.

### Google Antigravity IDE

Open **Manage MCP Servers → View raw config** and add:

```json
{
  "mcpServers": {
    "funnel": {
      "serverUrl": "https://mcp.ai.funnel.io/mcp",
      "oauth": {
        "clientId": "4HiYmsg53mSStXa3UqfStADOhZ1tF6Y0"
      }
    }
  }
}
```

Antigravity uses `serverUrl` for remote MCP servers.

### VS Code (Copilot agent mode)

Add the server to VS Code's top-level `servers` configuration:

```json
{
  "servers": {
    "funnel": {
      "type": "http",
      "url": "https://mcp.ai.funnel.io/mcp"
    }
  }
}
```

### Zed

Add the server to Zed's `context_servers` settings:

```json
{
  "context_servers": {
    "funnel": {
      "url": "https://mcp.ai.funnel.io/mcp"
    }
  }
}
```

For any manual configuration above, replace `https://mcp.ai.funnel.io/mcp` with `https://mcp.eu.ai.funnel.io/mcp` when using Funnel's EU data-residency endpoint.

## Authentication

Funnel uses OAuth 2.0. Your MCP client sends you to Funnel to sign in on first use. You need access to a Funnel workspace.

## Available tools

| Tool | Description |
|------|-------------|
| `list_workspaces` | Lists Funnel workspaces accessible to the current user, grouped by subscription. |
| `load_workspace` | Loads a workspace's available data: ad platforms, dimensions (campaign name, country, ad group, etc.), measures (spend, clicks, impressions), and metrics (CPC, CTR, ROAS, etc.). |
| `get_workspace_context` | Retrieves workspace context — administrator-authored conventions, business rules, and domain terminology — to improve analysis accuracy and terminology alignment. |
| `get_subscription_context` | Reads the instructions of the workspace's subscription, which apply in every workspace of it. |
| `search_fields` | Finds dimensions, measures, metrics, and connected Data Sources in a workspace. |
| `get_dimension_values` | Returns actual values for a dimension field within a date range. |
| `query_data` | Queries advertising data and stores named session tables for follow-up analysis. |
| `visualize_data` | Render an interactive Funnel chart (hover tooltips, legend, axes formatted by unit) in clients that support MCP Apps. |
| `visualize_budget_pacing` | Shows one budget period's spend against its targets as an interactive view. |
| `visualize_creatives` | Shows the top ads with their creative images, ranked by a metric, as an interactive view. |
| `visualize_dashboard` | Shows a saved dashboard, or its open draft, as an interactive view drawn as the Dashboards app draws it. |
| `query_dashboard_data` | Runs the queries the dashboard view builds for its cards; used by the view, not the assistant. |
| `get_creative_images` | Returns the top ads' creative images so the assistant can look at them. |
| `prepare_data` | Loads raw, row-level data without aggregation for custom analysis and re-slicing. |
| `prepare_change` | Proposes one of Funnel's write operations without changing anything yet. |
| `execute_change` | Applies a change the user approved exactly once. |
| `list_guides` | List curated Funnel guides when guide_id is omitted. |
| `submit_feedback` | Report to the Funnel engineering team, at most once per task, when the tools, descriptions, or guides of this Funnel server materially slow or degrade your work. |
| `list_exports` | Lists the workspace's configured data exports and views. |
| `get_export` | Reads one export or view and returns its configuration and query template. |
| `list_export_runs` | Lists an export's recent runs with their status and errors. |
| `get_export_run` | Reads one export run's parts, file sizes, download links and failed steps. |
| `list_export_connections` | Lists the user's own connections that can write to an export destination. |
| `list_export_destinations` | Lists where Funnel data can be exported and how each destination is set up. |
| `prepare_create_export` | Proposes a scheduled export to Google Sheets, BigQuery, Snowflake or Cloud Storage without creating it. |
| `prepare_edit_export` | Proposes editing an existing export’s settings across destinations, with before/after approval. |
| `prepare_update_export` | Proposes replacing an existing export’s row filter, preserving its other settings without running it. |
| `prepare_create_view` | Proposes a Data Studio, Tableau or Power BI view of workspace data without creating it. |
| `prepare_set_export_enabled` | Proposes turning an export on or off without changing it. |
| `prepare_run_export` | Proposes running an export now without running it. |
| `prepare_restore_export` | Proposes restoring an export deleted in the last 30 days without restoring it. |
| `execute_export_change` | Applies an approved export proposal exactly once. |
| `list_budgets` | Lists the workspace's configured Plan budgets. |
| `list_archived_budgets` | Lists the workspace's archived Plan budgets. |
| `get_budget` | Reads one Plan budget's configuration by ID. |
| `list_conventions` | Lists the workspace's active Plan Conventions. |
| `list_archived_conventions` | Lists the workspace's archived Plan Conventions. |
| `get_convention` | Reads one active Plan Convention's patterns and output fields by ID. |
| `allocate_convention_ids` | Allocates fresh pattern and output dimension IDs without changing workspace data. |
| `prepare_create_convention` | Proposes a new Plan Convention and generated dimensions for approval. |
| `prepare_update_convention` | Proposes replacing a Plan Convention definition and its generated dimensions. |
| `prepare_archive_convention` | Proposes archiving a Plan Convention and linked records. |
| `prepare_restore_convention` | Proposes restoring an archived Plan Convention and linked records. |
| `execute_convention_change` | Applies one explicitly approved Plan Convention proposal. |
| `list_explorer_views` | Lists the workspace's saved Data Explorer views. |
| `get_explorer_view` | Reads one saved Data Explorer view's fields, date range and filters, without data. |
| `prepare_create_explorer_view` | Proposes a saved Data Explorer view with supplied fields, dates and filters for approval. |
| `prepare_update_explorer_view` | Proposes changes to a saved Data Explorer view for approval. |
| `prepare_delete_explorer_view` | Proposes soft-archiving a saved Data Explorer view for approval. |
| `execute_explorer_view_change` | Saves or soft-archives an approved Data Explorer view change once. |
| `prepare_create_budget` | Proposes creating a Plan budget without writing it. |
| `prepare_edit_budget` | Proposes changing a budget's amounts, targets or dates without writing it. |
| `prepare_update_budget` | Proposes a budget name or description change without writing it. |
| `prepare_archive_budget` | Proposes archiving one Plan budget without changing it yet. |
| `prepare_restore_budget` | Proposes restoring one archived Plan budget without changing it yet. |
| `execute_budget_change` | Applies an approved budget proposal exactly once. |
| `list_scheduled_tasks` | Lists the workspace's scheduled tasks: recurring prompts that run as their owner. |
| `get_scheduled_task_runs` | Reads one scheduled task's recent runs and a preview of each result. |
| `prepare_create_scheduled_task` | Proposes a new scheduled task for approval without creating it. |
| `prepare_update_scheduled_task` | Proposes editing, pausing or resuming a scheduled task without changing it yet. |
| `prepare_delete_scheduled_task` | Proposes deleting a scheduled task without deleting it yet. |
| `execute_scheduled_task_change` | Applies an approved scheduled task proposal exactly once. |
| `prepare_create_workspace` | Proposes a new workspace in the current subscription for approval. |
| `execute_create_workspace` | Creates one explicitly approved workspace proposal. |
| `prepare_set_workspace_users` | Proposes inviting people to a workspace or changing their roles, for approval. |
| `execute_workspace_user_change` | Makes one explicitly approved set of workspace user changes. |
| `prepare_update_workspace_settings` | Proposes changing a workspace's name or week start day for approval. |
| `execute_update_workspace_settings` | Changes a workspace's settings as one explicitly approved proposal describes. |
| `prepare_remove_workspace_users` | Proposes removing up to 25 people from a workspace for approval. |
| `execute_workspace_user_removal` | Removes the people one explicitly approved proposal lists from a workspace. |
| `prepare_remove_workspace` | Proposes removing a workspace, named for approval, without removing it. |
| `execute_remove_workspace` | Removes the workspace one explicitly approved proposal names. |
| `list_workspace_users` | Lists a workspace's members with their emails and workspace roles. |
| `prepare_save_subscription_instruction` | Proposes a new subscription instruction for approval without saving it. |
| `prepare_update_subscription_instruction` | Proposes changing one subscription instruction for approval without changing it. |
| `prepare_delete_subscription_instruction` | Proposes deleting one subscription instruction for approval without deleting it. |
| `execute_subscription_instruction_change` | Saves, updates or deletes the subscription instruction one explicitly approved proposal names. |
| `prepare_delete_field` | Proposes deleting one custom field for approval without deleting it. |
| `execute_field_change` | Deletes an approved custom field; it does not check where the field is used. |
| `copy_fields` | Copies custom fields from another workspace in the same subscription, after a dry-run check. |
| `describe_field` | Reads how fields are defined: formula or rules, dependencies and recent version history. |
| `get_flexpoint_usage` | Reads the Flexpoints the workspace's subscription has used and has left. |
| `get_flexpoint_usage_by_workspace` | Reads the subscription's Flexpoints per workspace. |
| `get_flexpoint_usage_by_connector` | Reads the subscription's Flexpoints per connector and destination type. |
| `list_portals` | Lists the workspace's client portals with their brand, dashboard count and user count. |
| `get_portal` | Reads one client portal of the workspace by ID. |
| `list_portal_dashboards` | Lists the dashboards in one client portal. |
| `get_portal_dashboard_groups` | Reads how a portal's dashboards are grouped and ordered for its viewers. |
| `list_portal_users` | Lists the users who can open one client portal. |
| `list_dashboards` | Lists the workspace's dashboards by title, with their IDs. |
| `get_dashboard` | Reads one dashboard's saved cards, filters, date range and comparison, without data. |
| `prepare_create_dashboard_share_link` | Proposes a new public share link for a dashboard for approval. |
| `prepare_invalidate_dashboard_share_link` | Proposes invalidating one of a dashboard's public share links for approval. |
| `execute_dashboard_share_link_change` | Creates or invalidates one explicitly approved dashboard share link. |
| `prepare_create_dashboard` | Proposes a new dashboard, or a copy of an existing one, without creating it yet. |
| `prepare_append_dashboard_cards` | Proposes adding cards, such as a commentary text card, to a dashboard. |
| `prepare_update_dashboard_cards` | Proposes changes to a dashboard's existing cards, such as commentary text or a chart's metrics, leaving other cards as they are. |
| `prepare_edit_dashboard_draft` | Proposes changes to a dashboard's draft for approval, leaving the live dashboard as it is. |
| `prepare_publish_dashboard_draft` | Proposes publishing a dashboard's open draft, at the revision the user looked at, for approval. |
| `execute_dashboard_change` | Makes one explicitly approved dashboard change. |
| `check_portal_dashboards` | Checks which dashboards could be added to a portal, without changing it. |
| `list_brands` | Lists the portal brands of the workspace's subscription. |
| `prepare_create_portal` | Proposes a new client portal without creating it yet. |
| `prepare_update_portal` | Proposes a client portal rename, description or brand change without writing it. |
| `prepare_delete_portal` | Proposes deleting one client portal without changing it yet. |
| `prepare_add_dashboards_to_portal` | Proposes adding dashboards to a client portal without changing it yet. |
| `prepare_remove_dashboards_from_portal` | Proposes removing dashboards from a client portal without changing it yet. |
| `prepare_set_portal_dashboard_groups` | Proposes how a portal's dashboards are grouped and ordered, without writing it. |
| `execute_portal_change` | Applies an approved client portal proposal exactly once. |
| `prepare_create_brand` | Proposes a new portal brand without creating it yet. |
| `prepare_update_brand` | Proposes a portal brand name or colour change without writing it. |
| `prepare_delete_brand` | Proposes deleting one portal brand without changing it yet. |
| `execute_brand_change` | Applies an approved portal brand proposal exactly once. |
| `prepare_invite_portal_user` | Proposes inviting a person to a client portal by email without sending it yet. |
| `execute_portal_invite` | Sends an approved portal invitation exactly once. |
| `list_connectors` | Lists connectors available for data-source setup in the workspace. |
| `list_connector_templates` | Lists curated template candidates for a connector. |
| `start_data_source_setup` | Starts guided data-source setup with the selected connector. |
| `select_data_source_connection` | Selects a connection for an in-progress data-source setup. |
| `select_data_source_remote_account` | Selects a remote account for an in-progress data-source setup. |
| `start_data_source_authentication` | Returns the browser sign-in link for a connector. |
| `request_data_source_access` | Creates a shareable link that lets the owner of a connector account sign in for the user. |
| `list_data_source_templates` | Lists curated templates for the selected remote account. |
| `select_data_source_template` | Selects a curated template for an in-progress data-source setup. |
| `prepare_create_data_source` | Prepares a data-source creation proposal for user approval. |
| `execute_create_data_source` | Creates a Data Source from an approved proposal. |
| `mutate_fields` | Prepares custom field changes for user approval without writing anything. |
| `apply_field_mutation` | Applies approved custom field changes from a prepared plan. |
| `list_data_sources` | Lists active Data Sources in the workspace by name or connector, for inspection and management. |
| `list_deleted_data_sources` | Lists soft-deleted Data Sources in the workspace for inspection and restoration. |
| `inspect_data_source` | Reads the management state of one Data Source without changing it. |
| `rename_data_source` | Renames one Data Source after explicit user approval. |
| `set_data_source_downloads_enabled` | Enables or disables future downloads for a Data Source after explicit user approval. |
| `set_data_source_use_in_funnel` | Includes or excludes a Data Source from Funnel reporting after explicit user approval. |
| `reconnect_data_source` | Reconnects a Data Source to another connection after explicit user approval. |
| `reconfigure_data_source` | Changes a Data Source's curated template after explicit user approval. |
| `delete_data_source` | Soft-deletes a Data Source after explicit user approval. |
| `restore_data_source` | Restores a soft-deleted Data Source after explicit user approval. |
| `get_file_import_source` | Reads a File Import source: how files reach it (its inbox address or webhook), its definition and its files. |
| `guess_file_import_definition` | Guesses a File Import definition and previews rows from one of a source's files, without saving. |
| `prepare_create_file_import_source` | Proposes creating a File Import source that takes uploads, email or a webhook, for approval. |
| `prepare_update_file_import_definition` | Proposes saving a File Import source's definition for approval, checked against its newest file. |
| `prepare_add_file_import_file` | Proposes adding a file at an https link to a webhook File Import source, for approval. |
| `execute_file_import_change` | Makes an approved File Import change: creates a source, saves a definition or adds a file. |

## Resources

- [Funnel documentation](https://help.funnel.io/en/)
- [Funnel MCP quick start](https://help.funnel.io/en/articles/15014203-quick-start-guide-using-funnel-mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## License

This repository is available under the [MIT License](LICENSE).

## Security

See [SECURITY.md](SECURITY.md) and [Funnel data privacy and security](https://funnel.io/funnel-data-privacy-and-security).

## Support

- **Issues**: [GitHub Issues](https://github.com/funnel-io/funnel-mcp/issues)
- **Help center**: [help.funnel.io](https://help.funnel.io/)
- **Privacy**: [Funnel data privacy and security](https://funnel.io/funnel-data-privacy-and-security)
- **Terms**: [Funnel terms and conditions](https://funnel.io/general-terms-and-conditions)
