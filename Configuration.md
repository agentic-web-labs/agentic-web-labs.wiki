# Configuration

The Agentic Web Learning Tool comes with **Browser AI** (Chrome's on-device Gemini Nano) ready to use out of the box — no API keys required. For access to cloud-based models, you can configure additional LLM providers.

## Accessing Settings

1.  Right-click the extension icon in the Chrome toolbar.
2.  Select **Options**.
3.  The Options page features a sidebar with the following sections:
    *   **Models**: Configure LLM providers.
    *   **MCP**:
        *   **MCP Servers**: Connect to and manage external MCP servers.
        *   **WebMCP Tools**: Manage browser-side tools exposed to the agent.
        *   **MCP Inspector**: Inspect a specific MCP server's resources, prompts, and tools (activated by clicking **Inspect** on a server card in the MCP Servers tab).
    *   **Built-in AI**:
        *   **API Status**: View availability and download status for each Chrome Built-in AI API.
        *   **API Playgrounds**: Interactive environments for testing the Prompt, Writer, Rewriter, Summarizer, Proofreader, Translator, and Language Detector APIs.
        *   **Workflow Composer**: Visual node-based editor for creating automated workflows.
    *   **Prompt Commands**: Manage built-in and custom slash commands.
    *   **Settings** (Footer): Theme, log level, and data management (export/import/reset).

<!-- Screenshot: 2026-04-08-21-28-options-models.png -->
<img src="images/2026-04-08-21-28-options-models.png" alt="Options page — Models tab" width="1280" />

## Model Providers

The extension ships with **Browser AI** (on-device Gemini Nano) as the default provider — it requires no API keys and works immediately. You can optionally configure cloud-based providers for more powerful models.

### Supported Providers

| Provider | Authentication | Example Models |
|----------|---------------|----------------|
| **Browser AI** | None (on-device) | `prompt-api` (Chrome Built-in Gemini Nano) |
| **Anthropic** | API Key | `claude-opus-4-5`, `claude-sonnet-4-5`, `claude-opus-4-1`, `claude-opus-4`, `claude-haiku-4-5` |
| **OpenAI** | API Key | `gpt-5`, `gpt-4.1`, `gpt-4o`, `o3`, `o1` |
| **Google Gemini** | API Key | `gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-3-pro-preview`, `gemma-3-27b-it` |

**Browser AI** is always available in the Side Panel model selector regardless of API key configuration. It runs entirely on-device using Chrome's built-in Prompt API — no network requests or external accounts needed. See the [Evaluation Environment](Evaluation-Environment) guide for enabling Chrome's AI flags.

Many cloud models support **Extended Thinking** mode, which enables chain-of-thought reasoning. Models with this capability are marked in the provider's model list.

### Setting up a Cloud Provider
1.  In the Options page, click on the **Models** tab in the sidebar.
2.  Expand the provider accordion for your desired provider (Anthropic, OpenAI, or Gemini).
3.  Enter your **API Key** (stored locally in your browser).
4.  Select the specific **Model** from the dropdown.
5.  Optionally configure a **System Prompt** and **Thinking Mode** toggle.
6.  Click **Save**.

*Note: Browser AI does not appear in the Models tab since it requires no configuration. Your API keys for cloud providers are stored in Chrome's local storage and are never sent to our servers.*

## Prompt Commands

The **Prompt Commands** tab lets you manage both built-in and custom slash commands available in the Side Panel chat.

### Built-in Commands

| Command | Description | Sends to LLM |
|---------|-------------|:------------:|
| `/fix-bugs` | Analyze code for bugs and propose fixes | Yes |
| `/explain-code` | Explain code step-by-step | Yes |
| `/optimize` | Optimize code for performance/readability | Yes |
| `/generate-tests` | Write unit tests for code | Yes |
| `/settings` | Open the settings page | No |
| `/clear` | Clear chat history | No |
| `/help` | Show available commands | No |

### Custom Commands

You can create your own commands with:
*   **Name**: The slash command trigger (e.g., `/my-command`).
*   **Description**: A short description shown in the command list.
*   **Instructions**: The prompt template sent to the LLM. Use `$ARGUMENTS` as a placeholder for user-provided text.

<!-- Screenshot: 2026-04-08-21-29-options-prompt-commands.png -->
<img src="images/2026-04-08-21-29-options-prompt-commands.png" alt="Prompt Commands tab" width="1280" />

## General Settings

Access these settings by clicking **Settings** at the bottom of the sidebar.

### Theme
*   **Light**: Light color scheme.
*   **Dark**: Dark color scheme.
*   **Auto**: Follows your system preference.

### System
*   **Log Level**: Controls developer log verbosity — `DEBUG`, `WARN`, `ERROR`, or `SILENT` (default).

### Data Management
*   **Export Configuration**: Creates a timestamped JSON backup of all settings, API keys, MCP configs, workflows, prompt commands, and tool states (`AWL-backup-YYYY-MM-DD-HH-mm.json`).
*   **Import Configuration**: Restore settings from a previously exported JSON file. Validates the file format and workflow schemas before importing.
*   **Factory Reset**: Permanently deletes all local storage, API keys, and custom configurations, resetting the extension to its initial state.

<!-- Screenshot: 2026-04-08-21-29-options-settings.png -->
<img src="images/2026-04-08-21-29-options-settings.png" alt="Settings tab" width="1280" />
