# Configuration

To use the Agentic Web Learning Tool effectively, you need to configure your Language Model (LLM) providers and other extension settings.

## Accessing Settings

1.  Right-click the extension icon in the Chrome toolbar.
2.  Select **Options**.
3.  Navigate to the **Settings** or **Models** tab (depending on the specific version layout).

## Model Providers

The extension relies on external LLMs to power the chat and agent capabilities. You must configure at least one provider.

### Supported Providers
*   **OpenAI**: Requires an API Key.
*   **Anthropic**: Requires an API Key.
*   **Google Gemini**: Requires an API Key.
*   **Ollama**: For local inference (requires running Ollama locally).

### Setting up a Provider
1.  In the Options page, go to the **Models** section.
2.  Select your desired provider from the dropdown.
3.  Enter your **API Key** (stored locally in your browser).
4.  Select the specific **Model** (e.g., `gpt-4o`, `claude-3-5-sonnet`).
5.  Click **Save**.

*Note: Your API keys are stored in Chrome's local storage and are never sent to our servers.*

## Prompt Commands

You can configure custom "System Prompts" or "Commands" to guide the agent's behavior.

*   **System Prompt**: Defines the persona and core rules for the agent (e.g., "You are a helpful coding assistant").
*   **Custom Commands**: You can save frequently used prompts as quick commands.

## General Settings

*   **Theme**: Toggle between Light and Dark mode.
*   **Tool Preferences**: Enable or disable specific categories of tools (e.g., allow filesystem access, allow network requests).
