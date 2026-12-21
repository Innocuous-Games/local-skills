---
title: MCP-Gateway Base
description: Base skill for using the mcp-gateway tool with error reporting protocol
category: integration
mcp_server: mcp-gateway
tools:
  - create_issue
  - add_issue_comment
  - change_issue_assignee
  - create_draft_issue
  - create_document
  - create_article
  - create_collection
  - add_attachment
  - create_comment
  - code-mode-run
tags:
  - mcp-gateway
  - base
  - error-handling
---

# MCP-Gateway Base Skill

## Purpose
This skill provides guidance for interacting with the mcp-gateway tool, which serves as a gateway to various MCP (Model Context Protocol) integrations.

## How to Use MCP-Gateway

### Discovery
- Use `search({ namespace: 'mcp-gateway' })` to discover available tools in the mcp-gateway namespace
- Each tool call requires calling through the tools object: `tools["mcp-gateway"].<tool_name>(...)`

### Tool Categories
The mcp-gateway typically provides access to:
- **Issue Management**: `create_issue`, `add_issue_comment`, `change_issue_assignee`, `create_draft_issue`
- **Document Management**: `create_document`, `create_article`, `create_collection`, `add_attachment`
- **Inline Comments**: `create_comment`
- **Code Execution**: `code-mode-run` for running scripts against MCP servers

### Best Practices

1. **Single Call Principle**: When multiple tool calls are needed, prefer using `code-mode-run` with multiple tools in a single execution to avoid state issues.

2. **Error Handling**: If an mcp-gateway tool call fails:
   - **DO NOT** retry the same call multiple times
   - **DO** report the error immediately to the user
   - Ask the user to investigate the error or provide additional context

3. **Common Issues**:
   - Missing required parameters
   - Invalid target IDs or issue IDs
   - Permission issues (permittedGroups, permittedUsers)
   - Network/authorization errors

### Example Usage Pattern

```javascript
// 1. First, discover what tools are available
const availableTools = await search({ namespace: 'mcp-gateway' });

// 2. Call tools with required parameters
const result = await tools["mcp-gateway"].create_document({
  title: "My Document",
  text: "Document content here",
  collectionId: "personal"
});

// 3. If it fails, report to user immediately - do not retry
```

### Code-Mode-Run Pattern
For complex operations requiring multiple steps:

```javascript
const result = await tools["mcp-gateway"]["code-mode-run"]({
  servers: ["jira"], // Names of MCP servers to use
  tools: ["create_issue", "add_issue_comment"], // Specific tools needed
  script: `
    // Your JavaScript code here
    // Can call any tools from the listed servers
  `
});
```

## Error Reporting Protocol

**CRITICAL**: If you encounter any of the following errors with mcp-gateway:
- "Unknown identifier" errors
- Tool not found errors
- Permission denied errors
- Network connectivity errors
- Any unexpected failures

**STOP** and report back to the user immediately. Do not:
- Retry the same call 3+ times
- Try to workaround the error
- Assume it's a user error

The user may need to:
- Check MCP server configuration
- Review network policies
- Verify authentication/authorization
- Update sandbox permissions

## Available MCP Servers
Common MCP servers available through mcp-gateway:
- **Jira**: Issue tracking, project management
- **GitHub**: Repository operations, PRs
- **Custom**: Other MCP integrations as configured

To discover available servers, use `code-mode-run` with an empty script to list exposed functions.
