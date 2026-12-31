# Botfy

Botfy connects your assistant to your Botfy workspace to inspect agents, knowledge, skills, conversations, automations, connections and usage costs, and to create or update supported workspace resources. The connector has no tools to send messages, run agent tests, directly trigger automations or delete resources. Knowledge upload can replace an existing document. Automation creation or update can enable an automation, which can then run on its configured trigger.

## Connect

In your assistant's custom connector settings, add `https://mcp.botfy.ai/mcp/app`, sign in with your Botfy account and choose your workspace during authorization. OAuth is required; the connector uses dynamic client registration, PKCE S256 and the `mcp` scope. Availability and permissions depend on your account and the client.

## Data access and disconnecting

The connector accesses the selected workspace's account context, agent configuration and knowledge, skills, conversation content and tool runs, automation definitions and runs, connection and integration information, and tagged usage costs, according to your permissions. Content you request is made available to your connected assistant. To revoke access, use the Botfy dashboard. You can also remove the connection in your assistant's settings. Contact [support](https://botfy.ai/contact) for help.

[Privacy](https://botfy.ai/privacy) · [Terms](https://botfy.ai/terms) · [Support](https://botfy.ai/contact)

## Tools

The server annotates 25 tools as read and 8 as write. The health check is annotated read-only, but may persist refreshed provider credentials; classify it as a sensitive write for Muse. See the [tool reference](docs/tools.md) for arguments and results.

| Tool | Access |
| --- | --- |
| `botfy_who_am_i` | Read |
| `botfy_list_agents` | Read |
| `botfy_get_agent` | Read |
| `botfy_create_agent` | Write |
| `botfy_update_agent` | Write |
| `botfy_list_agent_knowledge` | Read |
| `botfy_get_agent_knowledge` | Read |
| `botfy_upload_agent_knowledge` | Write |
| `botfy_list_skills` | Read |
| `botfy_get_skill` | Read |
| `botfy_create_skill` | Write |
| `botfy_update_skill` | Write |
| `botfy_list_agent_skills` | Read |
| `botfy_attach_skill_to_agent` | Write |
| `botfy_list_sessions` | Read |
| `botfy_get_session` | Read |
| `botfy_list_messages` | Read |
| `botfy_list_pending_conversations` | Read |
| `botfy_list_session_tool_runs` | Read |
| `botfy_list_automations` | Read |
| `botfy_get_automation` | Read |
| `botfy_list_automation_templates` | Read |
| `botfy_list_automation_instances` | Read |
| `botfy_get_automation_instance` | Read |
| `botfy_diff_automation_runs` | Read |
| `botfy_create_automation` | Write |
| `botfy_update_automation` | Write |
| `botfy_list_connections` | Read |
| `botfy_list_connectors` | Read |
| `botfy_list_integrations` | Read |
| `botfy_check_integration_health` | Read |
| `botfy_get_cost_by_tag` | Read |
| `botfy_list_resources_by_tag` | Read |

## Publisher

BOTFY AI LLC · [botfy.ai](https://botfy.ai)
