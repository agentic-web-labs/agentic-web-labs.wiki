# Feature: WebMCP

**WebMCP** is the core browsing technology that powers the Agentic Web Learning Tool. It transforms a static webpage into a programmable interface for AI agents.

## How It Works

WebMCP operates by injecting a **Polyfill** into every page you visit. This polyfill acts as a translation layer.

1.  **Element Discovery**: It scans the DOM (Document Object Model) for interactive elements:
    *   Links (`<a>`)
    *   Buttons (`<button>`, `input[type="submit"]`)
    *   Form Fields (`input`, `textarea`, `select`)
2.  **Tool Registration**: For every interactive element, WebMCP generates a unique "Tool" definition.
    *   *Example*: A search button might become a tool named `click_search_btn_45` with a description "Click the Search button".
3.  **Action Execution**: When the agent calls one of these tools, WebMCP executes the corresponding JavaScript event (click, focus, input) on the page.

Additionally, WebMCP bridges **Browser APIs** to the agent, allowing it to interact with the browser itself (Tabs, History, Storage) rather than just the page content.

## The WebMCP Tab (Options)

In the **Options Page**, the **WebMCP Tools** tab allows you to manage the tools available to your agent.

*   **Manage Tools**: Enable or disable specific categories of built-in tools, including **DOM Extraction** and **Browser Tools** (History, Tabs, Scripting, etc.).
*   **Workflows**: Enable automation workflows created in the **Workflow Composer** to be used as tools on webpages.
*   **Custom Scripts**: Create and manage custom "User Tools" (JavaScript snippets) that the agent can execute on specific pages.

## Limitations

*   **Dynamic Content**: Highly dynamic single-page applications (SPAs) that render content *after* the initial load might require the agent to wait or refresh its context.
*   **Shadow DOM**: Deeply nested Shadow DOM elements can sometimes be harder for the polyfill to penetrate, though support is actively improving.
