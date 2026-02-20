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

### Supported Providers & Models

*   **Browser AI**: Uses Chrome's built-in Prompt API (no API key required).
*   **Anthropic**:
    *   **Models**: Claude 3.5 Sonnet/Haiku, Claude 3.7 Sonnet, Claude Opus (4/4.1/4.5).
*   **OpenAI**:
    *   **Models**: GPT-4o, o1, o3-mini, o3.
*   **Gemini**:
    *   **Models**: Gemini 1.5 Pro/Flash, Gemini 2.0 Flash, Gemini 2.5.

### Setting up a Provider
1.  In the Options page, click on the **Models** tab in the sidebar.
2.  Select your desired provider from the dropdown.
3.  Enter your **API Key** (stored locally in your browser).
4.  Select the specific **Model**.
5.  Click **Save**.

*Note: Your API keys are stored in Chrome's local storage and are never sent to our servers.*

## Prompt Commands

Prompt commands allow you to quickly insert pre-defined instructions or system prompts into your chat.

### Built-in Commands

The extension comes with several useful commands ready to use:

*   `/fix-bugs`: Analyze code for bugs and propose fixes.
*   `/explain-code`: Explain code step-by-step.
*   `/optimize`: Optimize code for performance/readability.
*   `/generate-tests`: Write comprehensive unit tests for code.
*   `/settings`: Open the settings page.
*   `/clear`: Clear the chat history.
*   `/help`: Show the available list of commands.

### Custom Commands

You can create your own commands to automate repetitive tasks or enforce specific personas.

1.  Navigate to **Prompt Commands** in the Options sidebar.
2.  Click **New Command**.
3.  **Name**: The trigger keyword (e.g., `refactor`).
4.  **Description**: A short help text.
5.  **Instructions**: The actual prompt text sent to the LLM.
    *   **Variables**: You can use `$ARGUMENTS` in your instructions. When you type `/refactor myFunc` in the chat, the text `myFunc` will replace `$ARGUMENTS`.
6.  **Send to LLM**: If checked, the command is sent immediately. If unchecked, it populates the input box for you to edit.

## WebMCP Tools

Access tool configurations under **MCP > WebMCP Tools**.

*   **Tool Permissions**: Enable or disable specific tools (e.g., filesystem access, network requests).

## General Settings

Access these settings by clicking **Settings** at the bottom of the sidebar.

*   **Theme**: Toggle between Light, Dark, or System mode.
*   **System**: Configure logging levels (e.g., Silent, Info, Debug).
*   **Data Management**: Export configuration or reset extension data.
