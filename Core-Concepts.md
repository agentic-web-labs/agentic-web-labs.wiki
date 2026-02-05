# Core Concepts

The Agentic Web Learning Tool is built upon several foundational concepts that define the modern "Agentic Web". Understanding these is crucial for maximizing the tool's potential.

## The Agentic Web

The **Agentic Web** refers to an internet ecosystem where AI agents can actively browse, interact, and perform tasks on behalf of users. Unlike traditional web scraping, agentic interactions involve:

*   **Understanding Context**: Agents read the page not just as HTML, but as semantic content.
*   **Decision Making**: Agents determine the best sequence of actions (clicks, inputs) to achieve a goal.
*   **Tool Usage**: Agents utilize specific browser capabilities or external APIs to manipulate their environment.

## MCP (Model Context Protocol)

The **Model Context Protocol (MCP)** is an open standard that enables AI models to connect to external data and tools.

*   **Standardization**: Instead of writing custom integration code for every data source (GitHub, Google Drive, PostgreSQL), MCP provides a universal language.
*   **Client-Host-Server**:
    *   **Host**: The application where the AI lives (in this case, the **Chrome Extension**'s Service Worker acts as the central Hub).
    *   **Server**: The provider of tools or resources (e.g., a local file system server, a database server).
    *   **Client**: The connector that speaks the protocol.

In this extension, the **Side Panel** interfaces as the MCP Client, allowing the LLM to call tools provided by any connected MCP Server via the central Service Worker.

## WebMCP

**WebMCP** is this project's specific implementation of the MCP philosophy, but applied directly to the **Browser DOM**.

While standard MCP connects to *external* systems, WebMCP connects the agent to the *current webpage*.

### How it works:
1.  **Polyfill**: The extension injects a lightweight script (`webmcp-polyfill.js`) into the webpage.
2.  **Tool Exposure**: The extension exposes browser capabilities (DOM extraction, script execution) and user-defined scripts/workflows as "Tools" to the agent.
3.  **Bridge**: When the agent decides to act, the instruction is sent from the Side Panel (Extension World) to the Service Worker (Host), then to the Content Script (Isolated World), and finally to the Page (Main World) to execute the event.

This allows the agent to interact with the page using structured tools (e.g., `dom_extract_structure()`, `execute_script()`).

## Workflow Engine

The **Workflow Engine** is the orchestration layer. While an LLM can decide what to do next, the Workflow Engine allows you to:
*   **Chain Actions**: Define a rigid or semi-rigid sequence of steps.
*   **Automate**: Run these sequences without constant human prompting.
*   **Hybrid Execution**: Mix deterministic code steps (JavaScript, Loops, Conditions, Data Transformers) with probabilistic AI decisions.
