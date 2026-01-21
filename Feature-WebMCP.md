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
