# Feature: MCP Inspector & DevTools

The Agentic Web Learning Tool includes **MCP Inspector** and a dedicated **Chrome DevTools Panel** to help you debug interactions between the extension (Client), your MCP Servers, and WebMCP tools.

## MCP Inspector (Options Page)

The **MCP Inspector** provides a detailed view of a specific MCP Server connection, allowing you to test resources, prompts, and tools in isolation.

### Accessing the Inspector

1. Open the Extension Options (Right-click icon -> Options).
2. Navigate to the **MCP Servers** tab.
3. Click the **Inspect** button on any connected server card.

![MCP Inspector](images/mcp-inspector.png)

### Features

* **Resources**: Inspect available resources and templates, and manage subscriptions.
* **Prompts**: List and execute server-provided prompts with custom arguments.
* **Tools**: Explore registered tools and execute them with JSON input validation.
* **Sampling**: Review and approve "Human-in-the-loop" sampling requests.
* **Elicitations**: Handle elicitation requests from the server.
* **Roots**: Configure and manage file system roots exposed to the server.
* **Auth**: Debug and test authentication flows (e.g., OAuth).
* **Metadata**: View and update client session metadata.
* **Ping**: Send manual ping requests to verify server connectivity.
* **History & Notifications**: A persistent, resizable pane showing the full JSON-RPC message log and server notifications.

---

## Chrome DevTools Panel (WebMCP Inspector)

The extension also adds a dedicated panel to Chrome's Developer Tools. This panel is essential for debugging **WebMCP** interactions on the current page, as well as monitoring all tool executions in real-time.

### Accessing the Panel

1. Open Chrome Developer Tools on any webpage (F12 or Right-click -> Inspect).
2. In the top tab bar of the DevTools pane (where Elements, Console, Network live), click on **Agentic Web Learning Tool** (you may need to click `>>` if it's hidden).

### Features

#### 1. Tools Tab

![DevTools Tools Panel](images/devtools-panel-tools.png)

Lists all tools currently available to the agent on the active page. This includes:

* **WebMCP Tools**: Generated from interactive elements on the page (e.g., buttons, links, inputs).
* **MCP Server Tools**: Tools provided by connected external servers.

**Capabilities:**

* **Filter & Search**: Quickly find tools by name or category.
* **View Details**: Click on a tool row to see its full schema (description, input arguments).
* **Manual Execution**: Click the **Run** (Play icon) button to manually execute a tool and see its output immediately. This is crucial for testing if a WebMCP selector is working correctly.

#### 2. Inspector Tab (Event Logs)

![DevTools Inspector Panel](images/devtools-panel-inspector.png)

A real-time log of all events and tool executions.

* **Event Stream**: Shows a chronological list of actions taken by the agent or manual triggers.
* **Status Monitoring**: Easily spot failed tool calls or errors.
* **Payload Inspection**: Click on any log entry to view the full request and response payloads.
