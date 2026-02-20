# Feature: Workflows

The **Workflow Engine** allows you to move beyond simple chat interactions and build repeatable, automated sequences of tasks.

## Concepts

*   **Workflow**: A collection of steps designed to achieve a specific goal (e.g., "Scrape LinkedIn Jobs", "Daily News Summary").
*   **Step**: A single unit of work. Steps are categorized into:
    *   **AI Actions**: Utilize built-in AI APIs (Prompt, Writer, Rewriter, Proofreader, Translator, Language Detector, Summarizer).
    *   **Input/Output**: Interact with the page or user (DOM Input, Static Input, DOM Replacement, Clipboard Writer, File Creator, Text to Speech, Alert, Tooltip).
    *   **Logic & Control**: Control flow (Condition, Loop, Start, End).
    *   **Utilities**: Process data (Data Transformer, Math).
*   **Variables**: You can define variables (e.g., `{{SEARCH_QUERY}}`) to make your workflows reusable with different inputs.

## Creating a Workflow

1.  Navigate to the **Workflow Composer** tab in the **Options Page** (under **Built-in AI**).
2.  Click **New Workflow**.
3.  **Visual Editor**: Drag and drop blocks from the palette to construct your logic flow.
    *   *Start Block*: Define input variables here.
    *   *Action Blocks*: Connect nodes from the library (AI, I/O, Logic, etc.) to define the sequence.
4.  **Save**: Give your workflow a descriptive name and configure allowed domains.

![Workflow Composer](images/workflow-composer.png)

## Running a Workflow

1.  Open the **Side Panel** on any webpage.
2.  Switch to the **Workflows** tab.
3.  The list will show workflows enabled for the current domain.
4.  Click the **Run** button on the desired workflow card.
5.  Provide any necessary input variables when prompted.
6.  Watch the agent execute the steps autonomously.

## Example Use Cases

*   **Data Extraction**: **DOM Input** (extract text) -> **Data Transformer** (format JSON) -> **File Creator** (save report).
*   **Content Analysis**: **DOM Input** (get article text) -> **Summarizer API** (generate TL;DR) -> **Clipboard Writer** (copy result).
*   **Monitoring**: **Loop** (every X min) -> **DOM Input** (check price) -> **Condition** (if < $X) -> **Alert Notification**.
