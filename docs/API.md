# Notion API Quick Reference

A quick reference for Notion concepts and common operations.

## Core Concepts

### Pages

Pages are the primary content containers in Notion. A page can contain:

- **Properties**: Metadata fields (title, dates, tags, etc.)
- **Blocks**: Content elements (paragraphs, headings, lists, etc.)
- **Child Pages**: Nested pages within the parent

### Databases

Databases are collections of pages with a shared schema. Each database has:

- **Properties Schema**: Defines the structure (columns) of all items
- **Views**: Different ways to visualize the data (table, board, calendar)
- **Items**: Individual pages that conform to the schema

### Blocks

Blocks are the building units of page content:

| Block Type | Description |
|------------|-------------|
| `paragraph` | Standard text |
| `heading_1/2/3` | Headings |
| `bulleted_list_item` | Bullet point |
| `numbered_list_item` | Numbered item |
| `to_do` | Checkbox item |
| `toggle` | Collapsible content |
| `code` | Code block |
| `quote` | Blockquote |
| `callout` | Callout box |
| `divider` | Horizontal line |

## Common Operations

### Search

Search across all accessible pages and databases:

```
Find pages containing "project roadmap"
```

Returns matching pages with titles, snippets, and IDs.

### Get Page

Retrieve a page's properties and content:

```
Get page abc123-def456
```

Returns:
- Page properties (title, dates, relations, etc.)
- Block content (paragraphs, lists, etc.)
- Metadata (created/updated times, author)

### Update Page

Modify page properties:

```
Update page abc123 to set Status = "Complete"
```

Append content:

```
Add a paragraph "Meeting rescheduled to Friday" to page abc123
```

### Create Page

Create a page in a database:

```
Create page in database xyz789 with Title = "New Task"
```

Create a child page:

```
Create child page under abc123 titled "Subtopic"
```

### Query Database

Retrieve items with filters and sorts:

```
Query database xyz789 where Status = "In Progress" sorted by Due Date
```

Filter operators:
- `equals`, `does_not_equal`
- `contains`, `does_not_contain`
- `starts_with`, `ends_with`
- `is_empty`, `is_not_empty`
- `before`, `after`, `on_or_before`, `on_or_after` (dates)

## Property Types

Common database property types:

| Type | Description | Example |
|------|-------------|---------|
| `title` | Page title | "Project Roadmap" |
| `rich_text` | Text content | "Description here" |
| `number` | Numeric value | 42 |
| `select` | Single option | "High Priority" |
| `multi_select` | Multiple options | ["Tag1", "Tag2"] |
| `date` | Date or range | "2024-01-15" |
| `checkbox` | Boolean | true/false |
| `url` | Link | "https://..." |
| `email` | Email address | "user@example.com" |
| `relation` | Link to another database | Page reference |
| `status` | Workflow status | "In Progress" |

## Rate Limits

Notion API has rate limits:

- **3 requests per second** for most endpoints
- Bulk operations may have lower limits

The MCP server handles retries and backoff automatically.

## Official Documentation

For complete API details:

- [Notion API Documentation](https://developers.notion.com/)
- [API Reference](https://developers.notion.com/reference)
- [Working with Databases](https://developers.notion.com/docs/working-with-databases)
- [Working with Page Content](https://developers.notion.com/docs/working-with-page-content)
