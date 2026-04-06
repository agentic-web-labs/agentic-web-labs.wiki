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
    *   **Host**: The application where the AI lives (in this case, the **Chrome Extension**).
    *   **Server**: The provider of tools or resources (e.g., a local file system server, a database server).
    *   **Client**: The connector that speaks the protocol.

In this extension, the **Side Panel** acts as the MCP Client, allowing the LLM to call tools provided by any connected MCP Server.

## WebMCP

**WebMCP** is this project's specific implementation of the MCP philosophy, but applied directly to the **Browser DOM**.

While standard MCP connects to *external* systems, WebMCP connects the agent to the *current webpage*.

### How it works:
1.  **Polyfill**: The extension injects a lightweight script (`webmcp-polyfill.js`) into the webpage.
2.  **Tool Exposure**: This script identifies interactive elements (buttons, forms) and exposes them as "Tools" to the agent.
3.  **Bridge**: When the agent decides to "click a button", the instruction is sent from the Side Panel (Extension World) to the Content Script (Isolated World) and finally to the Page (Main World) to execute the event.

This allows the agent to "see" the page as a collection of executable functions (e.g., `click_login_button()`, `extract_article_text()`).

Beyond DOM tools, the extension also provides **Chrome API tools** (via `@mcp-b/extension-tools`) that give the agent access to browser-level capabilities such as tab management, history, scripting, storage, and DOM extraction. See [WebMCP](Feature-WebMCP) for the full list.

## Chrome Built-in AI

Chrome ships with **on-device AI capabilities** powered by the **Gemini Nano** model. These APIs run entirely in the browser, requiring no external API keys or network requests.

The extension integrates with the following Chrome Built-in AI APIs:

*   **Prompt API**: General-purpose language model interaction, supporting multimodal inputs and configurable expected input/output languages.
*   **Writer API**: Content generation with tone, length, format, and output language options.
*   **Rewriter API**: Text refinement and rephrasing with similar configuration to the Writer API.
*   **Summarizer API**: Summarization with strategies like key-points, TL;DR, teaser, and headline. Supports output language and expected input language constraints.
*   **Proofreader API**: Spelling and grammar checking with input language constraints.
*   **Translator API**: On-device translation between language pairs.
*   **Language Detector API**: Automatic language identification with confidence scores.

Each API supports an `availability()` check that returns whether the model is `"readily"` available, needs download (`"after-download"`), or is unavailable (`"no"`).

See [Built-in AI](Feature-Built-in-AI) for full details on API playgrounds and language configuration.

## Workflow Engine

The **Workflow Engine** is the orchestration layer. While an LLM can decide what to do next, the Workflow Engine allows you to:
*   **Chain Actions**: Define a rigid or semi-rigid sequence of steps using a visual node-based editor.
*   **Automate**: Run these sequences without constant human prompting.
*   **Hybrid Execution**: Mix deterministic code steps (JavaScript) with Built-in AI API calls (summarization, translation, rewriting, and more).
*   **DOM Manipulation**: Read from and write to the current webpage using DOM Input and DOM Replacement nodes.
