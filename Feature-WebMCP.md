# Feature: WebMCP

**WebMCP** is the core browsing technology that powers the Agentic Web Learning Tool. It transforms a static webpage into a programmable interface for AI agents.

## How It Works

WebMCP operates by injecting a **Polyfill** (`webmcp-polyfill.js`) into every page you visit. This polyfill, powered by the `@mcp-b/webmcp-polyfill` package, acts as a translation layer between the agent and the browser DOM.

### Architecture

The communication flows through three isolated contexts:

1.  **Side Panel** (Extension World) — The MCP Client where the agent lives.
2.  **Content Script** (Isolated World) — The MCP Bridge that proxies messages between the extension and the page.
3.  **Page Context** (Main World) — Where the polyfill and tool registration scripts run, with direct DOM access.

The bridge uses `TabClientTransport` and `TabServerTransport` to establish communication across these worlds.

### Element Discovery and Tool Registration

1.  **Element Discovery**: The polyfill scans the DOM for interactive elements:
    *   Links (`<a>`)
    *   Buttons (`<button>`, `input[type="submit"]`)
    *   Form Fields (`input`, `textarea`, `select`)
2.  **Tool Registration**: For every interactive element, WebMCP generates a unique "Tool" definition.
    *   *Example*: A search button might become a tool named `click_search_btn_45` with a description "Click the Search button".
3.  **Action Execution**: When the agent calls one of these tools, WebMCP executes the corresponding JavaScript event (click, focus, input) on the page.

## Built-in Tools

### WebMCP Page Tools

WebMCP ships with two built-in page tools that are always registered:

*   **`change_bg_color`**: Changes the background color of the current page.
*   **`get_page_title`**: Retrieves the title of the current page.

These serve as simple examples and are useful for testing that the WebMCP pipeline is functioning correctly.

### Chrome API Tools

In addition to WebMCP page tools, the extension provides **Chrome API tools** powered by `@mcp-b/extension-tools`. These tools give the agent access to Chrome browser APIs:

| Tool | Description |
|------|-------------|
| **DOM Extraction** | Extracts a high-level structural overview of the current page — useful as a first step for the agent to understand page layout. |
| **History** | Performs operations on the Chrome History API (search, delete, etc.). |
| **Scripting** | Executes JavaScript in specific tabs via `chrome.scripting` API. Supports `executeScript` and `executeUserScript`. |
| **Storage** | Performs operations on the Chrome Storage API. |
| **Tab Groups** | Manages tab groups using the Chrome TabGroups API. |
| **Tabs** | Tab operations: get, create, close, and update tabs. |
| **Windows** | Manages browser windows. |

Chrome API tools can be individually enabled or disabled from the **WebMCP Tools** tab in the Options page under the Chrome API Built-in Tools section.

<!-- Screenshot: 2026-04-07-05-34-options-webmcp-tools.png -->
<img src="images/2026-04-07-05-34-options-webmcp-tools.png" alt="WebMCP Tools tab" width="1280" />

## Experimental WebMCP Tools

WebMCP supports **experimental tools** registered via `navigator.modelContextTesting`. These tools enable advanced scenarios:

*   **Form Target Execution**: Tools can be associated with HTML forms via a `toolname` attribute. When a form has a `target` pointing to an iframe, the tool execution triggers a form submission and waits for the iframe to reload before retrieving results.
*   **Cross-Document Results**: After an iframe loads, the tool retrieves results from the target document using `navigator.modelContextTesting.getCrossDocumentScriptToolResult()`.

This enables tools that interact with content across document boundaries — for example, submitting a form that loads results in an embedded frame.

## The WebMCP Tab (Options)

In the **Options Page**, the **WebMCP Tools** tab allows you to manage the tools available to your agent.

*   **Manage Tools**: Enable or disable specific categories of WebMCP tools.
*   **Custom Scripts**: Create and manage custom "User Tools" (JavaScript snippets) that the agent can execute on specific pages.

## Usage in Chat

You generally don't need to configure WebMCP; it runs automatically.

*   **Extraction**: "Read the content of the main article." (WebMCP finds the article container and extracts text).
*   **Navigation**: "Go to the pricing page." (WebMCP finds the 'Pricing' link and clicks it).
*   **Forms**: "Search for 'AI agents'." (WebMCP finds the search input, types the query, and submits).

## Limitations

*   **Dynamic Content**: Highly dynamic single-page applications (SPAs) that render content *after* the initial load might require the agent to wait or refresh its context.
*   **Shadow DOM**: Deeply nested Shadow DOM elements can sometimes be harder for the polyfill to penetrate, though support is actively improving.
*   **`navigator.modelContext` Availability**: The polyfill retries registration at 500ms intervals if `navigator.modelContext` is not yet available on the page.
