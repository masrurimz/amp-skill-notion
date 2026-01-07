# Notion Amp Skill

An Amp skill that wraps the official Notion MCP server for lazy-loading integration with Notion workspaces.

## Overview

This skill provides access to Notion's API through the Model Context Protocol (MCP), enabling agents to search, read, and update Notion pages and databases.

### Key Features

- **OAuth Authentication**: Amp handles OAuth automatically via `https://mcp.notion.com/mcp`
- **Lazy Loading**: The MCP server is only loaded when the skill is invoked, reducing startup overhead
- **Full Notion Access**: Search pages, read content, create and update pages, query databases

## Installation

Symlink this skill to your Amp agents skills directory:

```bash
ln -s /path/to/amp-skill-notion ~/.config/agents/skills/notion
```

## Usage

Once installed, the skill is available to Amp agents. Load it when you need to interact with Notion:

```
Use the notion skill to search my workspace for meeting notes
```

### Example Operations

**Search pages:**
```
Search for pages containing "Q4 Planning"
```

**Read a page:**
```
Get the content of my "Weekly Tasks" page
```

**Update a page:**
```
Add a new section to my project documentation page
```

**Query a database:**
```
List all tasks from my Tasks database where status is "In Progress"
```

## OAuth Flow

On first use, Amp will open your browser to authenticate with Notion. Grant access to the workspaces you want the agent to access. Tokens are stored securely and refresh automatically.

See [docs/OAUTH.md](docs/OAUTH.md) for details.

## Documentation

- [SKILL.md](SKILL.md) - Skill definition and capabilities
- [docs/OAUTH.md](docs/OAUTH.md) - OAuth authentication details
- [docs/API.md](docs/API.md) - Notion API quick reference

## License

MIT
