---
name: mcp-gateway-base
description: Required baseline for YouTrack and Outline gateway tool discovery, execution, and error handling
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
This skill is the shared baseline for integrations accessed through `mcp-gateway`, including YouTrack and Outline. Integration skills describe domain workflows; this skill describes how to discover and execute tools. Follow the current harness instructions and live tool signatures if they differ from examples here.

## Required Execution Workflow

In OpenCode's default Code Mode, **both `search(...)` and `tools["mcp-gateway"]` calls run inside the outer `execute` tool**. They are not standalone tools to call directly, shell commands, or JavaScript to run locally.

1. Load the relevant integration skill and this baseline if not already loaded.
2. Send JavaScript to `execute` that searches for the specific tool:

   ```javascript
   return search({ namespace: "mcp-gateway", query: "list_documents" });
   ```

3. Inspect the returned `path`, `signature`, and description. Search results can include related tools; select the intended one. Narrow the query or use the returned pagination information if necessary. Do not guess paths, parameters, limits, or response shapes.
4. In another `execute` call, invoke the exact discovered path. For example, after discovering this signature:

   ```javascript
   return await tools["mcp-gateway"].list_documents({
     query: "zz-skill-invocation-smoke-test-no-match",
     limit: 1
   });
   ```

YouTrack and Outline tools in this setup are exposed under `tools["mcp-gateway"]`, **not** `tools["youtrack"]` or `tools["outline"]`. Rediscover a tool when its signature is unknown or a call reveals a mismatch; do not repeatedly search for a path that has already been confirmed.

### No Setup Call for Configured Tools

Loading a skill adds instructions; it does not register or connect MCP servers. If the needed tools are already discoverable through the gateway, call them without `mcp-add`, `opencode mcp add`, a conversation handle, or `code-mode-run`.

- Gateway `mcp-add` is for adding a server to a gateway conversation, not unlocking configured tools. Only consider it when a task explicitly requires a new server, and discover its actual signature first.
- The OpenCode CLI command `opencode mcp add` configures an MCP server in OpenCode. It is a separate setup operation, not a prerequisite for every tool call.
- If tools are missing, report what discovery returned. Do not add servers, guess URLs, or change configuration to compensate without authorization.

## Multiple Calls and the Two Code Modes

The outer OpenCode `execute` tool and the gateway's optional `code-mode-run` tool are different runtimes.

- Ordinary calls to discovered gateway tools can run directly inside `execute`; there is no need to nest them in `code-mode-run`.
- Run independent calls in parallel (for example, with `Promise.allSettled`); await dependent calls in order.
- Every outer `execute` call starts fresh: return results and explicitly pass needed IDs into later calls. Await all work whose completion matters.
- For gateway-side multi-step work or filtering large results, consider `code-mode-run` after discovering its signature. Use its returned function declarations for the inner script; do not assume that the outer `tools` object or `search` exists inside it.

To discover inner functions, call `code-mode-run` with known server names and **omit `script`**, rather than passing an empty script. For example, after discovering `code-mode-run` and confirming the server name is `youtrack`, send this to outer `execute`:

```javascript
return await tools["mcp-gateway"]["code-mode-run"]({
  servers: ["youtrack"],
  tools: ["search_issues"]
});
```

Then use the returned declarations and schemas to build a script in a subsequent call. Do not guess server names. If a gateway call returns a `conversation` handle, pass it to later gateway calls that need the same state; never invent one.

## Error Handling and Reporting

- **Unknown identifier or tool path:** Check that the call is inside outer `execute`, then compare it with the live catalog. Correct a confirmed path/runtime mistake; do not alternate between guessed namespaces or execution layers.
- **Invalid arguments:** Inspect the discovered signature and validation error, correct the arguments, and retry only when it is clear the operation did not run.
- **Domain errors:** Follow the integration skill's specific recovery steps (for example, fetch the issue fields schema). Do not treat every input mistake as a server configuration failure.
- **Missing tool, authentication, permission, or network failure:** Stop the affected operation and report the tool, relevant sanitized error, and blocker. Do not bypass access controls or speculate that configuration is at fault.
- **Timeout or uncertain write outcome:** Read back the affected object where possible before considering another write. Do not blindly repeat creates, comments, attachments, publications, or time entries.

Never retry an unchanged failing call in a loop. If catalog-backed correction does not resolve the issue, report what was attempted and the remaining blocker without exposing credentials.
