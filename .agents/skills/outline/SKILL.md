---
name: outline
description: Documentation management through mcp-gateway; load mcp-gateway-base before calling tools
category: integration
mcp_server: outline
tools:
  - list_collections
  - list_documents
  - list_collection_documents
  - list_templates
  - list_comments
  - create_document
  - update_document
  - get_document_changes
  - delete_document
  - restore_document
  - delete_collection
  - move_document
  - create_collection
  - update_collection
  - create_comment
  - update_comment
  - delete_comment
  - fetch
  - list_users
tags:
  - outline
  - documentation
  - read-only
---

# Outline MCP Server Skill

## Overview
The Outline MCP server provides documentation discovery, reading, and editing tools. This skill guides agents on how to use them. Technical access is not authorization: only work in document trees the user has explicitly authorized, and only make requested changes.

## Required Baseline and First Call

**Before calling tools, load `mcp-gateway-base` with the `skill` tool if it is not already loaded.** That skill is the source of truth for gateway discovery, execution, and error handling. Loading this skill alone does not automatically load the baseline or configure an MCP server.

In OpenCode, run discovery and invocation **inside the outer `execute` tool**, not as direct tool calls or shell commands. Outline tools configured through the gateway need no `mcp-add` or `code-mode-run`.

First send this JavaScript to `execute`:

```javascript
return search({ namespace: "mcp-gateway", query: "list_documents" });
```

Inspect the returned path and signature, then send this read-only example to `execute` if they match:

```javascript
return await tools["mcp-gateway"].list_documents({
  query: "zz-skill-invocation-smoke-test-no-match",
  limit: 1
});
```

Replace the query with the user's search terms for real work, adding `collectionId` when the task is scoped to a collection. An empty page is a successful call, not an execution failure. The tool descriptions below are reference summaries; live signatures take precedence.

## Available Tools

### Reading & Discovery

#### `list_collections()`
Lists all collections the authenticated user has access to.
- **Parameters**: `limit`, `offset`, `query` (optional filter)
- **Returns**: Summary of each collection
- **Quirk**: Only returns collections the user has explicit access to

#### `list_documents()`
Searches documents the user has access to.
- **Parameters**: `collectionId`, `includeArchived`, `limit`, `offset`, `query`
- **Behavior**: Performs full-text search when `query` is provided; lists recent documents when no query
- **Quirk**: Archived documents excluded unless `includeArchived: true`

#### `list_collection_documents(collectionId)`
Returns the complete hierarchical tree of published documents in a collection.
- **Quirk**: Only includes **published** documents; drafts and archived documents are NOT included
- **Use**: Best for understanding parent/child relationships in a collection

#### `list_templates()`
Lists document templates the user has access to.
- **Parameters**: `collectionId`, `limit`, `offset`
- **Returns**: Each template includes its body as markdown
- **Tip**: Pass `templateId` directly to `create_document` to use a template unchanged

#### `list_comments()`
Lists comments the user has access to.
- **Parameters**: `collectionId`, `documentId`, `limit`, `offset`, `parentCommentId`, `statusFilter`
- **Filter Options**: `statusFilter: ["resolved"]` or `["unresolved"]`

### Document Creation & Writing

#### `create_document()`
Creates a new document from markdown or HTML content.
- **Required**: Either `collectionId` OR `parentDocumentId` (NOT both)
- **Parameters**:
  - `collectionId`: Place in collection (use `"personal"` for user's private collection)
  - `parentDocumentId`: Nest under existing document
  - `title`: Document title
  - `text`: Content (markdown or HTML if `format: "html"`)
  - `templateId`: Pre-fill from template (template's content used unless `text` also provided)
  - `publish`: Set to `false` for draft
  - `format`: `"markdown"` or `"html"` (default: markdown)
- **Quirks**:
  - Must provide collection context (collection OR parent)
  - Personal collection (`"personal"`) is created automatically if it doesn't exist
  - HTML format preserves rich formatting better than markdown

#### `update_document()`
Updates an existing document by its ID.
- **Critical Quirk**: When editing content, ALWAYS use `editMode: "patch"` with `findText` and `text`
  - This surgically replaces only the matched section
  - Preserves rich formatting (highlights, comments, table widths, etc.)
  - Using `"replace"` overwrites the entire document and loses all formatting
- **Parameters**:
  - `id`: Document ID to update
  - `collectionId`: Optional; required when publishing a draft that has no collection
  - `editMode`: `"replace"`, `"append"`, `"prepend"`, or `"patch"` (prefer `"patch"`)
  - `findText`: Text to find when using `"patch"` mode
  - `text`: New content section
  - `title`, `color`, `icon`: Metadata fields

#### `get_document_changes()`
Shows what changed in a document between two history points.
- **Parameters**: `id`, `from` (e.g., `"my_last_edit"`), `to` (optional)
- **Returns**: Revisions with authors + unified diff
- **Diff Format**: Lines starting with `-` removed, `+` added
- **Tip**: Use this BEFORE editing a document others may have changed to review/merge their changes
- **Usage**: Added/unchanged lines can be used directly with `update_document` in `"patch"` mode

### Document Deletion & Archiving

#### `delete_document()`
Moves document to trash and can be restored later.
- **Parameters**: `id`, `collectionId`, `archive: true/false` (default: delete)
- **Quirk**: `archive: true` archives instead of permanent deletion

#### `restore_document()`
Restores an archived or trashed document to active state.
- **Parameters**: `id`, `collectionId` (optional: restore to different collection)
- **Quirk**: Without `collectionId`, document returns to original collection

#### `delete_collection()`
Deletes a collection by its ID.
- **Critical**: Non-archived documents within the collection will ALSO be deleted
- **Parameters**: `id`, `archive: true/false`, `reason` (optional)
- **Tip**: Use `archive: true` to preserve documents within the collection

### Document Movement

#### `move_document()`
Moves a document to a different location or reorders it.
- **Parameters**: `id`, `collectionId` (move to root), `parentDocumentId` (nest under), `index` (position among siblings)
- **Quirk**: Can move to root of collection, nest under document, or reorder siblings

### Collections

#### `create_collection()`
Creates a new collection.
- **Parameters**: `name`, `description`, `icon`, `color` (optional)

#### `update_collection()`
Updates collection metadata only.
- **Parameters**: `id`, `name`, `description`, `icon`, `color`
- **Quirk**: Only fields provided will be updated; others remain unchanged

### Comments

#### `create_comment()`
Creates a new comment on a document.
- **Parameters**: `documentId`, `text` (markdown), `anchorText` (optional), `anchorPrefix`, `anchorSuffix`
- **Tip**: Use `anchorText` to target specific occurrences in documents with repeated text

#### `update_comment()`
Updates an existing comment.
- **Parameters**: `id`, `text` (optional), `status: "resolved" | "unresolved"`
- **Quirk**: Only **top-level comments** can be resolved/unresolved; replies cannot

#### `delete_comment()`
Deletes a comment by ID.
- **Permission**: User must be comment author or team admin

### Attachments & Users

#### `fetch()`
Fetches documents, collections, users, attachments, or templates.
- **Parameters**: `id`, `resource: "document" | "collection" | "user" | "attachment" | "template"`
- **Quirks**:
  - For collections: Returns full hierarchical document tree
  - For users: Use `"current_user"` as ID for authenticated user
  - For attachments: Returns signed URL for downloading file contents
  - For templates: Returns template body as markdown

#### `list_users()`
Lists users in the workspace.
- **Parameters**: `filter: "active" | "suspended" | "invited" | "all"`, `role`, `limit`, `offset`, `query`

## Common Patterns

Run every block below inside outer `execute`, only after discovering each tool it calls with `search({ namespace: "mcp-gateway", query: "<tool name>" })`. Example IDs and text are placeholders: use actual returned IDs and current document content. Read and inspect results between stages; do not run writes merely to test connectivity.

### Reading a Document

Search first, scoped to the authorized collection when applicable:

```javascript
return await tools["mcp-gateway"].list_documents({ query: "my topic" });
```

Select a document from the returned results, then fetch its full content:

```javascript
return await tools["mcp-gateway"].fetch({ id: "doc-123", resource: "document" });
```

If comments are needed:

```javascript
return await tools["mcp-gateway"].list_comments({ documentId: "doc-123" });
```

### Creating a Document from Template

Discover templates and inspect their returned bodies:

```javascript
return await tools["mcp-gateway"].list_templates({});
```

Then create the requested document using the selected template ID and authorized destination:

```javascript
return await tools["mcp-gateway"].create_document({
  templateId: "template-456",
  collectionId: "personal",
  title: "New Document"
});
```

To adapt a template, edit the body returned by `list_templates` and pass it as `text`; no separate template fetch is needed. Document markdown must not begin with an H1: set the title via `title` and start content with body text or a lower-level heading. For HTML with images or videos, pass the original markup using `format: "html"` so media can be imported; do not convert it to markdown or upload the HTML file as an attachment.

### Editing a Document Safely

Fetch the current document and review changes before preparing the edit:

```javascript
return await tools["mcp-gateway"].get_document_changes({
  id: "doc-123",
  from: "my_last_edit"
});
```

Inspect the changes, then copy `findText` verbatim from the current markdown. Use enough context to identify the intended occurrence; patch mode replaces the first match. Only then apply the requested edit:

```javascript
return await tools["mcp-gateway"].update_document({
  id: "doc-123",
  editMode: "patch",
  findText: "old text",
  text: "new text",
  title: "Updated Title"
});
```

## Important Warnings

1. **Never use "replace" mode** for content edits - it destroys rich formatting
2. **Always provide collection context** when creating documents
3. **Check for changes** before editing shared documents
4. **Archived documents** are excluded from `list_documents` by default
5. **Personal collection** (`"personal"`) is private and auto-created
6. **Attachment URLs expire** - download immediately if needed
7. **Authorization is scoped** - do not read or change unrelated document trees just because tools expose them
8. **Personal collections** cannot be shared as a collection, renamed, or archived

## Error Handling

Follow `mcp-gateway-base` for catalog/runtime mistakes, access failures, and uncertain write outcomes. If a patch fails to match, fetch the current document and compare its exact markdown before proposing a corrected edit; do not fall back to replacing the whole document. If a write times out, verify the document state before retrying.
