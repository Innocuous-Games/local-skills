---
name: youtrack
description: Project management through mcp-gateway; load mcp-gateway-base before calling tools
category: integration
mcp_server: youtrack
tools:
  - create_issue
  - create_draft_issue
  - update_issue
  - update_draft_issue
  - publish_draft_issue
  - get_issue
  - get_issue_fields_schema
  - search_issues
  - link_issues
  - manage_issue_tags
  - find_tags
  - get_issue_comments
  - get_issue_work_items
  - update_work_item
  - log_work
  - create_article
  - update_article
  - get_article
  - search_articles
  - find_projects
  - get_project
  - get_current_user
  - find_user
  - find_user_groups
  - get_user_group_members
  - add_attachment
tags:
  - youtrack
  - project-management
  - issue-tracking
---

# YouTrack MCP Server Skill

## Overview
The YouTrack MCP server provides full access to project management capabilities including issue tracking, knowledge base articles, time tracking, and user management. This skill guides agents on how to effectively use YouTrack's tools for project management.

## Required Baseline and First Call

**Before calling tools, load `mcp-gateway-base` with the `skill` tool if it is not already loaded.** That skill is the source of truth for gateway discovery, execution, and error handling. Loading this skill alone does not automatically load the baseline or configure an MCP server.

In OpenCode, run discovery and invocation **inside the outer `execute` tool**, not as direct tool calls or shell commands. YouTrack tools configured through the gateway need no `mcp-add` or `code-mode-run`.

First send this JavaScript to `execute`:

```javascript
return search({ namespace: "mcp-gateway", query: "search_issues" });
```

Inspect the returned path and signature, then send this read-only example to `execute` if they match:

```javascript
return await tools["mcp-gateway"].search_issues({
  query: "zz-skill-invocation-smoke-test-no-match",
  limit: 1
});
```

Replace the query with the user's search terms for real work. An empty page is a successful call, not an execution failure. The tool descriptions below are reference summaries; live signatures take precedence.

## Available Tools

### Issue Management

#### `create_issue()`
Creates an issue in the specified project.
- **Parameters**:
  - `project`: Project key (required)
  - `summary`: Issue summary/title (required)
  - `description`: Issue description (optional)
  - `customFields`: Object with field names and values (may be required by project)
  - `parentIssue`: ID of parent issue (for hierarchical issues)
  - `permittedGroups`, `permittedUsers`: Visibility restrictions
- **Returns**: `createdIssue.id` and `createdIssue.url`
- **Quirks**:
  - Projects may require specific `customFields` at creation
  - Required fields and permitted values are in the **issue fields schema**
  - Visibility can be restricted to specified users/groups
  - Pass returned `createdIssue.id` directly as `target` to `add_attachment`

#### `create_draft_issue()`
Creates an issue draft visible only to the current user.
- **Parameters**: `project`, `summary` (required); use `update_draft_issue` to set the description afterward
- **Returns**: Draft ID and URL
- **Quirk**: Drafts are **only visible to current user**; can be updated and published later
- **Workflow**: Drafts may initialize description from issue template via project workflows

#### `update_issue()`
Partially updates a reported issue (NOT drafts).
- **Parameters**:
  - `issueId`: Issue to update
  - `summary`: Update title
  - `description`: Update description
  - `customFields`: Key-value JSON object (State, Type, Priority, etc.)
  - `vote: true/false`: Vote on behalf of current user
  - `subscription: true/false`: Add/remove the authenticated account as a watcher (star/unstar the issue). Watching can send email notifications for issue updates. **Never add the account as a watcher unless the user explicitly requests it.** Omit `subscription` from unrelated updates.
- **Quirks**:
  - **Cannot update issue visibility**
  - Available fields and values from **issue fields schema**
  - `vote` and `subscription` affect user actions, not issue data
  - Returns issue ID and summary of applied changes

#### `update_draft_issue()`
Partially updates an issue draft owned by current user.
- **Parameters**: `draftId`, `summary`, `description`, `customFields`
- **Quirks**:
  - **Does NOT publish the draft**
  - **Does NOT update reported issues**
  - Draft descriptions may contain project template; preserve required structure
  - Omitted fields remain unchanged
  - Returns draft ID and custom field change summary

#### `publish_draft_issue()`
Publishes a draft as a regular issue.
- **Parameters**: `draftId`
- **Quirks**:
  - Draft **must belong to current user**
  - Preserves saved content, custom fields, attachments, links, visibility
  - Project workflows and required fields are **checked during publication**
  - Returns `createdIssue.id` and `createdIssue.url`
  - Removes draft from user's drafts after publication

#### `get_issue()`
Returns issue or draft with full details.
- **Parameters**: `issueId`, `recentCommentsCount`, `recentCommitsCount`
- **Returns**: Summary, description, URL, project, reporter, links, attachments, tags, votes, recent comments, VCS commits, custom fields
- **Quirk**: For drafts, description includes issue template applied by project workflows

#### `get_issue_fields_schema()`
Returns draft-07 JSON schema for custom fields in a project.
- **Parameters**: `projectKey`
- **Returns**: Schema with properties, unconditional required fields, conditional requirements (allOf/if/then)
- **Usage**: Use exact field names from properties; defines issue creation requirements and update dependencies

#### `search_issues()`
Searches for issues using YouTrack's query language.
- **Parameters**: `query` (YouTrack query language), `customFieldsToReturn`, `limit`, `offset`
- **Quirk**: Uses **YouTrack query language**, which supports free text as well as attribute filters
- **Example**: `"project: PROJ Type: Bug State: Open"` (use actual project fields and values)
- **Hierarchy**: Use `"subtask of: PROJ-123"` to find children of an epic or other parent; inspect issue links rather than guessing relationship names
- **Pagination**: Respect the discovered limit (currently at most 20); use `offset` and the returned pagination information for additional pages

#### `link_issues()`
Links two issues with a specified link type.
- **Parameters**: `issueToLinkId`, `linkType`, `targetIssueId`
- **Examples**:
  - `"targetIssueId": "TS-1", "linkType": "subtask of", "issueToLinkId": "TS-2"`
  - `"targetIssueId": "TS-4", "linkType": "duplicates", "issueToLinkId": "TS-3"`
  - `"targetIssueId": "TS-1", "linkType": "blocked by", "issueToLinkId": "TS-2"`
- **Returns**: Updated link counts for all target issue link types
- **Quirk**: Link type must match **exactly** (case-sensitive, includes spaces)

#### `manage_issue_tags()`
Adds or removes a tag from an issue.
- **Parameters**: `issueId`, `operation: "add" | "remove"`, `tag` (ID or exact name)
- **Quirk**: Inaccessible or unknown tags produce errors with **similar-name suggestions**
- **Returns**: Issue ID and updated tags

#### `find_tags()`
Finds existing tags visible to current user.
- **Parameters**: `issueId`, `nameContains`, `limit`, `offset`
- **Quirk**: Examines at most **1000 visible name matches**; short/empty page doesn't mean no further matches
- **Use**: Supply `issueId` to return only tags current user can apply to that issue

#### `get_issue_comments()`
Returns issue comments with pagination.
- **Parameters**: `issueId`, `limit`, `offset`
- **Returns**: Comments with authors, text, timestamps, attachments

#### `get_issue_work_items()`
Returns issue's work items (spent time) from Time Tracking.
- **Parameters**: `issueId`, `limit`, `offset`
- **Returns**: Work items with IDs, authors, descriptions, dates, durations, types, attributes
- **Quirk**: Returns entries in **collection order**; if multiple entries match description, **must ask user which to update**
- **Usage**: Use returned `workItem.id` with `update_work_item`

### Article/Knowledge Base

#### `create_article()`
Creates an article in a project (knowledge base).
- **Parameters**:
  - `project`: Project key
  - `summary`: Article title
  - `content`: Article content (markdown)
  - `parentArticle`: ID for sub-article
  - `permittedGroups`, `permittedUsers`: Visibility restrictions
- **Returns**: Article ID and URL

#### `update_article()`
Updates an article's summary, content, or parent.
- **Parameters**: `articleId`, `summary`, `content`, `append: true/false`, `parentArticleId`
- **Quirk**: `append: true` preserves existing content; otherwise **replaces all content**
- **Returns**: Article ID and URL

#### `get_article()`
Returns detailed article information.
- **Parameters**: `articleId`, `linesOffset`, `linesCount`
- **Returns**: Summary, content, sub-articles, tags, visibility settings
- **Quirk**: Supports **line-by-line scrolling** for long articles

#### `search_articles()`
Searches knowledge base articles using YouTrack query language.
- **Parameters**: `query` (YouTrack query language), `limit`, `offset`

### Project Management

#### `find_projects()`
Finds projects by name or key (case-insensitive substring).
- **Parameters**: `query`, `limit`, `offset`
- **Returns**: Project keys and names, paginated

#### `get_project()`
Returns project details, team info, and time-tracking settings.
- **Parameters**: `projectKey`
- **Returns**: Team information, available work item types, time-tracking settings
- **Quirk**: Includes work item types and attribute values in time-tracking settings

#### `get_current_user()`
Returns details about authenticated user.
- **Returns**: Login, email, full name, time zone

### User & Group Management

#### `find_user()`
Finds a user by exact login or email.
- **Parameters**: `loginOrEmail` (use `"me"` for current user)
- **Returns**: Login, full name, email, local time zone

#### `find_user_groups()`
Finds user groups or project teams by name substring.
- **Parameters**: `nameContains`, `limit`, `offset`
- **Returns**: User groups and project teams, paginated

#### `get_user_group_members()`
Lists users in a group or project team.
- **Parameters**: `group`, `limit`, `offset`
- **Returns**: Paginated list of member users

### Attachments

#### `add_attachment()`
Attaches a file to an issue, issue comment, article, or article comment.
- **Parameters**:
  - `filename`: File name with extension
  - `target`: Target ID (issue, comment, etc.)
  - `content`: Base64 content (for files up to ~30KB)
  - `mimeType`: Optional MIME type
- **Quirks**:
  - For files >30KB, **omit content** to get upload URL
  - Upload URLs **expire after 10 minutes or server restart**
  - Use `uploadUrl` with HTTP PUT for large files
  - Use `[label](file.name)` in Markdown to reference file
  - Use `![alt](file.name){width=400px}` for images (width: 100px to 800px)
  - Server enforces attachment size limits

### Time Tracking

#### `log_work()`
Creates a new work item (spent time) on an issue.
- **Parameters**:
  - `issueId`: Required
  - `durationMinutes`: Required (integer)
  - `date`: Optional
  - `description`: Optional
  - `workType`: Optional (from project settings)
  - `workItemAttributes`: Optional (from project settings)
- **Quirks**:
  - **Every call creates a SEPARATE work item**
  - Duration adds to issue's total spent time
  - **Do not guess workItem.id** for updates - ask user if ambiguous
  - Available work types and attributes from project time-tracking settings

#### `update_work_item()`
Updates an existing work item by ID.
- **Parameters**: `issueId`, `workItemId`, `durationMinutes`, `date`, `description`, `workType`, `workItemAttributes`
- **Quirks**:
  - **Never creates an entry** (use `log_work` for that)
  - Only supplied fields change; omitted fields stay unchanged
  - Changing duration **replaces** that entry's minutes
  - Changes total spent time by the difference

### Search & Discovery

#### `get_saved_issue_searches()`
Returns saved searches marked as favorites.
- **Parameters**: `limit`, `offset`
- **Returns**: Search queries that can be used in issue searches
- **Quirk**: Output search queries can be used directly in `search_issues()`

## Common Patterns

Run every block below inside outer `execute`, only after discovering each tool it calls with `search({ namespace: "mcp-gateway", query: "<tool name>" })`. Example IDs and field values are placeholders: use actual IDs and values returned by the tools. Read and inspect results between stages; do not run writes merely to test connectivity.

### Creating a Regular Issue

First retrieve and inspect the project's schema:

```javascript
return await tools["mcp-gateway"].get_issue_fields_schema({ projectKey: "PROJ" });
```

After choosing valid field values, create the user-requested issue:

```javascript
return await tools["mcp-gateway"].create_issue({
  project: "PROJ",
  summary: "Bug: Login fails",
  description: "Description here",
  customFields: {
    Type: "Bug",
    Priority: "High"
  }
});
```

`create_issue` creates a regular issue; **do not call `publish_draft_issue` on it**. If attaching a user-provided file, pass the returned `createdIssue.id` as `target` to `add_attachment`. For large files, omit `content` to request an upload URL.

### Creating and Publishing a Draft

Use `create_draft_issue({ project: "PROJ", summary: "Bug: Login fails" })` through the discovered gateway path inside `execute`. Inspect the result for the actual draft ID; do not assume it has the same response shape as `create_issue`.

Then, in separate `execute` calls as needed:

1. Read the draft with `get_issue` to preserve any project template.
2. Retrieve the issue fields schema and update the draft with `update_draft_issue`, using the returned draft ID and validated fields.
3. Only when the user requests publication, call the discovered tool:

```javascript
return await tools["mcp-gateway"].publish_draft_issue({ draftId: "3-22" });
```

Publication returns `createdIssue.id` for the resulting regular issue.

### Time Tracking Workflow

Read existing entries first:

```javascript
return await tools["mcp-gateway"].get_issue_work_items({ issueId: "PROJ-123" });
```

If multiple entries match, ask the user which one to update. Use the selected returned ID, not a guessed value:

```javascript
return await tools["mcp-gateway"].update_work_item({
  issueId: "PROJ-123",
  workItemId: "work-456",
  durationMinutes: 60,
  description: "Updated description"
});
```

**Alternatively**, if the user requested a new entry rather than an update:

```javascript
return await tools["mcp-gateway"].log_work({
  issueId: "PROJ-123",
  durationMinutes: 30,
  description: "New work entry"
});
```

### Updating Issue Fields

First retrieve and inspect the schema with `get_issue_fields_schema`, and read the issue if its existing values affect update requirements. Then, using validated values:

```javascript
return await tools["mcp-gateway"].update_issue({
  issueId: "PROJ-123",
  customFields: {
    State: "Done",
    Priority: "Medium"
  }
});
```

## Important Warnings

1. **Drafts are private** - only visible to current user until published
2. **Always check issue fields schema** before creating/updating issues with custom fields
3. **Work items are separate** - each `log_work` call creates a new entry
4. **Attachment URLs expire in 10 minutes** - upload large files immediately
5. **Link types are exact** - must match YouTrack's exact strings including spaces
6. **Tags may suggest alternatives** - when tag not found, use suggested similar names
7. **Cannot update visibility** with `update_issue` - use `create_issue` with visibility restrictions
8. **Multiple work items** - if `get_issue_work_items` returns ambiguous results, ask user which to update
9. **Append vs replace** - for articles, `append: true` preserves content; otherwise full replace
10. **Search uses YouTrack query language** - use supported free text and `Field: Value` filters, not SQL-style `field=value`

## Error Handling

Follow `mcp-gateway-base` for execution failures and uncertain write outcomes. The domain-specific recoveries below do not justify blindly repeating a write.

### Common Errors

- **"Inaccessible tag"** → Use `find_tags()` with `issueId` to get applicable tags
- **"Unknown custom field"** → Use `get_issue_fields_schema()` to get valid field names
- **"Draft not owned by user"** → Can only publish drafts created by current user
- **"Attachment URL expired"** → Request new upload URL and use immediately
- **"Ambiguous work item"** → `get_issue_work_items` may return multiple matches; ask user to specify
