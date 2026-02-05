# Evaluation Environment

This guide details how to set up a comprehensive evaluation environment for the Agentic Web Learning Tool, specifically enabling the Chrome built-in AI APIs (Prompt, Writer, Rewriter, Summarization, Translation, Language Detection, and Proofreader) which are essential for the extension's core functionality.

## Prerequisites

Ensure you have the following installed (as detailed in [Getting Started](Getting-Started)):
*   **Git**
*   **Node.js** (via nvm)
*   **pnpm** (v10+)
*   **jq** (Required for the launcher script)
    *   macOS: `brew install jq`
    *   Linux: `sudo apt install jq`
*   **Global NPM Packages** (Required for `chrome-mcp-proxy`):
    *   `chrome-devtools-mcp`
    *   `mcp-proxy`

    ```bash
    npm install -g chrome-devtools-mcp mcp-proxy
    ```

## The Chrome Launcher

The repository includes a setup script `bin/install.sh` that configures convenient aliases/functions for launching your system's installed Chrome with specific AI configurations.

### 1. Install the Launcher

Run the installation script to set up the environment:

```bash
cd bin
chmod +x install.sh
./install.sh
```

This script will:
*   Detect your installed Chrome version.
*   Generate a `chrome_launcher.sh` script in your user bin directory.
*   Add a source command to your shell profile (`.bashrc` or `.zshrc`).

### 2. Reload Shell

After installation, reload your shell configuration (or restart your terminal) to activate the aliases:

```bash
source "$HOME/bin/chrome_launcher.sh"
```

### 3. Launch Chrome with AI Flags

Use the `chrome-ai` command to launch a specific instance of Chrome. This command:
*   Finds your system Chrome installation (Dev, Canary, or Stable).
*   Sets up a persistent user profile at `~/.chrome-ai-profile` to cache model downloads.
*   Enables flags like `PromptApiForGeminiNano`, `WriterApiForGeminiNano`, etc.
*   Opens a remote debugging port (default: 9222).

You can pass additional Chrome flags or URLs as arguments.

```bash
chrome-ai [url] [flags]
```

*Note: The first time you use a feature, Chrome may need to download the Gemini Nano model in the background. This can take a few minutes.*

## Building the Extension

While Chrome is running (or before launching it), build the extension from source.

```bash
pnpm install
pnpm build
```

This will generate the unpacked extension in `dist/extension`.

## Loading the Extension

1.  In the Chrome instance launched by `chrome-ai`, navigate to `chrome://extensions`.
2.  Enable **Developer mode** (top right).
3.  Click **Load unpacked**.
4.  Select the `dist/extension` folder from your repository root.

## Connecting to MCP Servers

If you need to connect to local MCP servers, you can use the `chrome-mcp-proxy` command which bridges the extension (via Chrome's DevTools protocol) to a local MCP server.

```bash
# In a new terminal (ensure the launcher is sourced)
chrome-mcp-proxy [debug_port]
```

This typically runs on port 4000 and connects to the Chrome instance on port 9222 (default). If `chrome-ai` launched on a different port (check its output), pass it as the argument (e.g., `chrome-mcp-proxy 9223`).
