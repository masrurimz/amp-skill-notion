---
name: notion
description: Access Notion workspaces to search, read, and update pages and databases. Uses OAuth for authentication.
license: MIT
---

# Notion Skill

Access Notion workspaces through the official Notion MCP server.

## Overview

This skill enables interaction with Notion workspaces via the Model Context Protocol. Authentication is handled automatically through OAuth when you first use the skill.

## Capabilities

### search

Search across all pages and databases in connected workspaces.

```
Search for pages containing "project roadmap"
```

### get_page

Retrieve the full content of a Notion page, including blocks and properties.

```
Get the content of page with ID abc123
```

### update_page

Modify page properties or append content to existing pages.

```
Add a new paragraph to my notes page
```

### create_page

Create new pages in a workspace or as children of existing pages.

```
Create a new page titled "Meeting Notes - Jan 7" in my Notes database
```

### query_database

Query Notion databases with filters and sorts.

```
Query my Tasks database for items where Status equals "Done"
```

## MCP Configuration

This skill bundles the following MCP server configuration:

```json
{
  "notion": {
    "url": "https://mcp.notion.com/mcp"
  }
}
```

The server uses Notion's official MCP endpoint with OAuth authentication.

## Usage Examples

### Searching Content

```
Find all pages mentioning "quarterly review" in my workspace
```

### Working with Databases

```
List items from my Reading List database sorted by date added
```

### Creating Content

```
Create a new page in my Projects database with title "New Feature" and status "Planning"
```

### Updating Pages

```
Append today's meeting notes to my "Daily Log" page
```

## Prerequisites

1. **Amp Agent**: This skill requires Amp to be installed and configured
2. **Notion Account**: You need a Notion account with workspaces you want to access
3. **OAuth Authorization**: On first use, authorize Amp to access your Notion workspaces

## First-Time Setup

1. Load the skill in your Amp session
2. Attempt any Notion operation (e.g., "Search my Notion workspace")
3. Amp opens your browser for OAuth authorization
4. Grant access to the desired workspaces
5. Return to Amp - you're now connected

Tokens are stored securely and refresh automatically. See [docs/OAUTH.md](docs/OAUTH.md) for details.
