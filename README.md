# 🎫 Jira MCP Server

A **Model Context Protocol (MCP)** server that lets AI assistants pull and update Jira tasks through a standardised tool interface.

## 🛠️ Available Tools (15)

| Tool | Description |
|------|-------------|
| `jira_get_issue` | Fetch a single issue by key (e.g. PROJ-123) |
| `jira_search_issues` | Search issues with JQL queries |
| `jira_create_issue` | Create a new issue (Task, Bug, Story, etc.) |
| `jira_update_issue` | Update summary, description, priority, labels, assignee |
| `jira_delete_issue` | Delete an issue |
| `jira_get_transitions` | List available workflow transitions |
| `jira_transition_issue` | Change issue status (move through workflow) |
| `jira_add_comment` | Add a comment to an issue |
| `jira_get_comments` | Fetch all comments on an issue |
| `jira_assign_issue` | Assign or unassign an issue |
| `jira_list_projects` | List all visible projects |
| `jira_get_boards` | List agile boards |
| `jira_get_sprints` | List sprints for a board |
| `jira_get_sprint_issues` | List issues in a sprint |
| `jira_whoami` | Verify connection & show authenticated user |

## 🚀 Quick Start

### 1. Install dependencies

```bash
cd mcp-jira-server
pip install -r requirements.txt
```

### 2. Configure Jira credentials

```bash
# Copy the example and fill in your values
copy .env.example .env
```

Edit `.env`:

```env
JIRA_URL=https://your-domain.atlassian.net
JIRA_EMAIL=your-email@example.com
JIRA_API_TOKEN=your-api-token-here
```

**To generate an API token** (Jira Cloud):
1. Go to https://id.atlassian.com/manage-profile/security/api-tokens
2. Click **Create API token**
3. Copy the token into `.env`

**For Jira Server / Data Center**: use your username and a Personal Access Token (PAT).

### 3. Test the server

```bash
python server.py
```

### 4. Add to your MCP client config

#### For Claude Desktop / Gemini Code Assist / VS Code

Add this to your MCP settings JSON:

```json
{
  "mcpServers": {
    "jira": {
      "command": "python",
      "args": ["D:\\Pyhton Project\\V Env\\Ambuj\\mcp-jira-server\\server.py"],
      "env": {
        "JIRA_URL": "https://your-domain.atlassian.net",
        "JIRA_EMAIL": "your-email@example.com",
        "JIRA_API_TOKEN": "your-api-token"
      }
    }
  }
}
```

> **Tip**: You can also set the env vars in the `.env` file instead of the config JSON.

## 📂 Project Structure

```
mcp-jira-server/
├── server.py          # MCP server — tool definitions & entry point
├── jira_client.py     # Async Jira REST API client (httpx)
├── requirements.txt   # Python dependencies
├── .env.example       # Example environment config
└── README.md          # This file
```

## 🔍 Example JQL Queries

Use these with the `jira_search_issues` tool:

```
# All open bugs in a project
project = MYPROJ AND issuetype = Bug AND status != Done

# My current tasks
assignee = currentUser() AND status != Done ORDER BY priority DESC

# Sprint work
sprint in openSprints() AND project = MYPROJ

# Recently updated
updated >= -7d ORDER BY updated DESC

# High priority unassigned
priority in (High, Highest) AND assignee is EMPTY

# Specific label
labels = backend AND status = "In Progress"
```

## ⚙️ Transport Options

```bash
# Default: stdio (for local MCP clients)
python server.py

# SSE (for remote / web-based clients)
python server.py --transport sse
```
