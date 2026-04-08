# Feature: Workflows

The **Workflow Engine** allows you to move beyond simple chat interactions and build repeatable, automated sequences of tasks using a visual node-based editor.

## Concepts

*   **Workflow**: A directed graph of nodes and edges designed to achieve a specific goal.
*   **Node**: A single unit of work. Each node has a type that determines its behavior (see [Node Types](#node-types) below).
*   **Edge**: A connection between two nodes that determines execution order. Edges can connect to specific handles (e.g., a Loop node's `item` and `done` outputs).
*   **Variables**: Template variables (e.g., `{{SEARCH_QUERY}}`) make workflows reusable with different inputs.

### Workflow Metadata

Each workflow carries metadata that controls its behavior:

*   **`allowedDomains`**: An array of URL patterns the workflow is permitted to run on (e.g., `["<all_urls>"]` or `["https://example.com/*"]`).
*   **`isWebMCP`**: Whether the workflow uses WebMCP tools and requires page context.
*   **`autosave`**: Whether the workflow auto-saves changes.

## Node Types

The Workflow Composer supports a wide range of node types:

### Control Flow
*   **Start**: Entry point of the workflow.
*   **End**: Exit point of the workflow.
*   **Loop**: Iterates over an array of items, outputting each item individually via the `item` handle and signaling completion via the `done` handle.
*   **Condition**: Branches execution based on a condition.

### Built-in AI API Nodes
*   **Prompt API**: General-purpose language model interaction with configurable system prompts, temperature, and language settings.
*   **Writer API**: Content generation with tone, length, format, and output language.
*   **Rewriter API**: Text refinement with similar options to the Writer API.
*   **Summarizer API**: Summarization with configurable type (key-points, TL;DR, teaser, headline), format, length, output language, and expected input languages.
*   **Proofreader API**: Spelling and grammar checking.
*   **Translator API**: Translation between language pairs.
*   **Language Detector API**: Automatic language detection.

### DOM Interaction
*   **DOM Input**: Extracts content from the current page using a CSS selector. Supports `innerHTML`, `innerText`, `textContent`, and `value` extraction modes. Can extract from single or multiple matching elements.
*   **DOM Replacement**: Writes content back to the page. Supports the same modes as DOM Input (`innerHTML`, `innerText`, `textContent`, `value`). Can also replace the current text selection via `replaceSelection` mode.
*   **Selection Tool**: Captures the user's current text selection on the page.

### Data Processing
*   **Data Transformer**: Transforms data using a template string (e.g., prepending or appending content).
*   **Math**: Performs mathematical operations.
*   **Static Input**: Provides a fixed value as input.

### Output
*   **Alert Notification**: Displays a browser alert with a custom or computed message.
*   **Clipboard Writer**: Copies text to the clipboard.
*   **File Creator**: Creates and downloads a file with the given content.
*   **Text to Speech**: Reads text aloud using the browser's speech synthesis.
*   **Tooltip**: Displays a tooltip on the page.

<!-- Screenshot: 2026-04-07-05-35-options-workflow-composer.png -->
<img src="images/2026-04-07-05-35-options-workflow-composer.png" alt="Workflow Composer" width="1280" />

## Creating a Workflow

1.  Navigate to the **Workflow Composer** tab in the **Options Page** (under **Built-in AI**).
2.  Click **New Workflow**.
3.  **Visual Editor**: Drag and drop nodes onto the canvas and connect them with edges.
    *   *Start Node*: Every workflow begins here.
    *   *End Node*: Every workflow ends here.
    *   Connect nodes by dragging from an output handle to an input handle.
4.  **Configure Nodes**: Click a node to configure its properties (CSS selectors, API parameters, templates, etc.).
5.  **Save**: Give your workflow a descriptive name.

## Built-in Workflows

The extension ships with three predefined demo workflows:

### Smart Translator
Automatically translates paragraph text into Spanish.
*   **Flow**: DOM Input (get `<p>` text) → Loop → Translator API (English → Spanish) → DOM Replacement (set translated text) → Alert Notification → End.

### Quick Summarizer
Summarizes the current page into key points.
*   **Flow**: DOM Input (get `<p>` text) → Summarizer API (key-points, markdown, medium length) → Alert Notification → End.

### Let It Snow!
Injects a snowfall animation effect into the current page.
*   **Flow**: DOM Input (read body HTML) → Data Transformer (inject snow CSS/HTML) → DOM Replacement (update body) → End.
*   *Warning*: This workflow resets DOM state (forms, video playback, etc.).

## Running a Workflow

1.  Open the **Side Panel** on any webpage.
2.  Switch to the **Workflows** mode or ask the agent to "Run the [Workflow Name] workflow".
3.  Provide any necessary input variables when prompted.
4.  The workflow status indicator shows the current execution state in real time.

## Example Use Cases

*   **Translation**: Extract all paragraphs → Loop through each → Translate to a target language → Replace the original text.
*   **Summarization**: Extract page content → Summarize into key points → Display as an alert or copy to clipboard.
*   **Data Extraction**: Use DOM Input to select specific elements → Transform the data → Save to a file.
*   **Page Manipulation**: Read page content → Transform with templates → Write back using DOM Replacement.
