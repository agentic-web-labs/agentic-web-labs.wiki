# Feature: Workflows

The **Workflow Engine** allows you to move beyond simple chat interactions and build repeatable, automated sequences of tasks.

## Concepts

*   **Workflow**: A collection of steps designed to achieve a specific goal (e.g., "Scrape LinkedIn Jobs", "Daily News Summary").
*   **Step**: A single unit of work. Steps can be:
    *   **LLM Action**: Ask the AI to decide what to do based on the current context.
    *   **Script Action**: Execute a specific piece of JavaScript.
    *   **Delay**: Wait for a specified time.
*   **Variables**: You can define variables (e.g., `{{SEARCH_QUERY}}`) to make your workflows reusable with different inputs.

## Creating a Workflow

1.  Navigate to the **Workflow Composer** tab in the **Options Page** (under **Built-in AI**).
2.  Click **New Workflow**.
3.  **Visual Editor**: Drag and drop blocks to construct your logic flow.
    *   *Start Block*: Define input variables here.
    *   *Action Blocks*: Connect these to define the sequence.
4.  **Save**: Give your workflow a descriptive name.

## Running a Workflow

1.  Open the **Side Panel** on any webpage.
2.  Switch to the **Workflows** mode (if available in the UI) or ask the agent to "Run the [Workflow Name] workflow".
3.  Provide any necessary input variables when prompted.
4.  Watch the agent execute the steps autonomously.

## Example Use Cases

*   **Data Extraction**: Visit a list of URLs -> Extract the "Contact Us" email -> Save to a file.
*   **Testing**: Go to my staging site -> Login with test credentials -> Verify the dashboard loads.
*   **Monitoring**: Check a product page every hour -> If price drops below $X, send a notification.
