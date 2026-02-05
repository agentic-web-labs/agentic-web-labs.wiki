# Configuration

To use the Agentic Web Learning Tool effectively, you need to configure your Language Model (LLM) providers and other extension settings.

## Accessing Settings

1.  Right-click the extension icon in the Chrome toolbar.
2.  Select **Options**.
3.  The Options page features a sidebar with the following sections:
    *   **Models**: Configure LLM providers.
    *   **MCP**:
        *   **MCP Servers**: Manage connections to MCP servers.
        *   **WebMCP Tools**: Manage and configure tool permissions.
        *   **MCP Inspector**: Debug MCP interactions.
    *   **Built-in AI**:
        *   **API Status**: Check the status of Chrome's built-in AI APIs.
        *   **API Playgrounds**: Experiment with built-in APIs.
        *   **Workflow Composer**: Create and manage agent workflows.
    *   **Prompt Commands**: Manage system prompts and commands.
    *   **Settings** (Footer): General preferences like Theme and Data Management.

## Model Providers

The extension relies on external LLMs to power the chat and agent capabilities. You must configure at least one provider.

### Supported Providers
*   **Browser AI**: Uses Chrome's built-in Prompt API (no API key required).
*   **Anthropic**: Requires an API Key.
*   **OpenAI**: Requires an API Key.
*   **Gemini**: Requires an API Key.

### Setting up a Provider
1.  In the Options page, click on the **Models** tab in the sidebar.
2.  Select your desired provider from the dropdown.
3.  Enter your **API Key** (stored locally in your browser).
4.  Select the specific **Model** (e.g., `gpt-4o`, `claude-3-5-sonnet`).
5.  Click **Save**.

*Note: Your API keys are stored in Chrome's local storage and are never sent to our servers.*

## Prompt Commands

You can configure custom "System Prompts" or "Commands" to guide the agent's behavior.

*   **System Prompt**: Defines the persona and core rules for the agent (e.g., "You are a helpful coding assistant").
*   **Custom Commands**: You can save frequently used prompts as quick commands.

## WebMCP Tools

Access tool configurations under **MCP > WebMCP Tools**.

*   **Tool Permissions**: Enable or disable specific tools (e.g., filesystem access, network requests).

## General Settings

Access these settings by clicking **Settings** at the bottom of the sidebar.

*   **Theme**: Toggle between Light, Dark, or System mode.
*   **System**: Configure logging levels (e.g., Silent, Info, Debug).
*   **Data Management**: Export configuration or reset extension data.
