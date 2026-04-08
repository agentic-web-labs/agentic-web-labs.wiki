# Feature: MCP Inspector

The Agentic Web Learning Tool provides two complementary inspection tools: an **MCP Inspector** in the Options page for debugging individual MCP server connections, and a **Chrome DevTools panel** for inspecting all tools (MCP and WebMCP) and their execution across the current page.

## MCP Inspector (Options Page)

The MCP Inspector lets you inspect a **specific MCP server** connection in detail. It is located in the **Options Page** under the **MCP** section.

### How to Access

The MCP Inspector tab is **hidden by default** — it activates when you click the **Inspect** button on a connected server card in the [MCP Servers](Feature-MCP-Servers) tab.

1.  Open the Extension Options (Right-click icon -> Options).
2.  Navigate to the **MCP Servers** tab.
3.  Ensure the server you want to inspect is **connected** (enabled and running).
4.  Click the **Inspect** button on the server card.
5.  The sidebar automatically navigates to the **MCP Inspector** tab, now showing the selected server.

> **Note**: The Inspect button is disabled if the server is disconnected or reconnecting. Only one server can be inspected at a time — clicking Inspect on a different server switches the inspector to that server.

### Features

*   **Request/Response Log**: View the exact JSON-RPC messages exchanged between the Client and the inspected Server.
*   **Tool List**: Verify which tools the inspected server provides.
*   **Prompt Testing**: Manually trigger prompts or tools on the inspected server to verify their behavior.
*   **Model Provider Configuration**: Configure API keys for sampling requests (supports Anthropic, Google, and OpenAI models).

<!-- Screenshot: 2026-04-07-05-34-options-mcp-inspector.png -->
<img src="images/2026-04-07-05-34-options-mcp-inspector.png" alt="MCP Inspector — Options Page" width="1280" />

## Chrome DevTools Panel

The extension registers a dedicated **DevTools panel** (accessible via F12) that provides broader inspection across **all tools on the current page** — both MCP server tools and WebMCP tools.

### Tool Inspection

*   **Tool Table**: View all available tools (MCP server tools, Chrome API tools, and WebMCP tools) with their name, description, type, and category.
*   **Tool Detail View**: Inspect full tool metadata including `inputSchema` definitions.
*   **Built-in Tool Definitions**: View the source code of built-in tools (`change_bg_color`, `get_page_title`) in a read-only code editor.
*   **Tool Execution**: Run individual tools directly from the DevTools panel using the **Run Tool** panel, with parameter input and real-time success/error feedback.

### Code Editor with Breakpoints

The DevTools panel includes a code editor with debugging support:

*   **Breakpoint Insertion**: Click the gutter next to a line number to insert a `debugger;` statement. The editor uses Babel-powered AST analysis to validate that the breakpoint position is syntactically valid.
*   **Visual Indicators**: Active breakpoints are highlighted with colored arrows in the gutter.
*   **Code Validation**: Real-time syntax validation with toast feedback when code changes are invalid.
*   **Breakpoint Management**: Breakpoints are disabled for built-in (read-only) tools.

### Event Logging

*   **Event Log**: Track all MCP interactions, tool calls, and WebMCP events in real time. Each entry shows the tool name, timestamp, type (MCP or WebMCP), status (success, error, pending), and duration.
*   **Filters**: Filter events by type (MCP/WebMCP) and status (success/error/pending).
*   **Log Detail View**: Click any event to view its full details.
*   **Responsive Layout**: The DevTools panel includes a collapsible sidebar for navigation on smaller viewports.

<!-- Screenshot: 2026-04-07-05-35-devtools-panel.png -->
<img src="images/2026-04-07-05-35-devtools-panel.png" alt="DevTools panel" width="1280" />
