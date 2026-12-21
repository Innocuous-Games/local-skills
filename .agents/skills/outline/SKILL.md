---
title: Outline MCP Server
description: Documentation for the Outline MCP server (documentation management)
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
The Outline MCP server provides read-only access to user-written documentation and write access to an agentic collection. This skill guides agents on how to effectively use Outline's tools for document management.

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
  - `collectionId`: Required for context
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

### Reading a Document
```javascript
// Find document
const docs = await tools["outline"].list_documents({ query: "my topic" });

// Get full document
const doc = await tools["outline"].fetch({ id: "doc-123", resource: "document" });

// Get comments
const comments = await tools["outline"].list_comments({ documentId: "doc-123" });
```

### Creating a Document from Template
```javascript
// Get templates
const templates = await tools["outline"].list_templates();

// Create from template (unchanged)
const doc = await tools["outline"].create_document({
  templateId: "template-456",
  collectionId: "personal",
  title: "New Document"
});
```

### Editing a Document Safely
```javascript
// First, check for changes others may have made
const changes = await tools["outline"].get_document_changes({
  id: "doc-123",
  from: "my_last_edit"
});

// Then edit using patch mode
await tools["outline"].update_document({
  id: "doc-123",
  collectionId: "personal",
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
