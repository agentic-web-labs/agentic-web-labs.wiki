# Feature: Built-in AI

The Agentic Web Learning Tool integrates with **Chrome's Built-in AI APIs**, which run on-device using the **Gemini Nano** model. These APIs allow the extension to perform AI tasks directly in the browser without requiring external API keys or network calls.

## Supported APIs

| API | Description | Chrome Flag |
|-----|-------------|-------------|
| **Prompt API** | General-purpose language model interaction with multimodal input support | `PromptApiForGeminiNano` |
| **Writer API** | Content generation with configurable tone, length, and format | `WriterApiForGeminiNano` |
| **Rewriter API** | Content refinement and rephrasing | `RewriterApiForGeminiNano` |
| **Summarizer API** | Text summarization with multiple strategies (key-points, TL;DR, teaser, headline) | `SummarizationApiForGeminiNano` |
| **Proofreader API** | Spelling and grammar checking | `ProofreaderApiForGeminiNano` |
| **Translator API** | On-device translation between languages | `TranslationApi` |
| **Language Detector API** | Automatic language detection | `LanguageDetectionApi` |

*Note: These APIs require Chrome with specific feature flags enabled. See the [Evaluation Environment](Evaluation-Environment) guide for setup instructions.*

## API Status

The **API Status** tab (under **Built-in AI** in the Options page) displays the availability of each Chrome Built-in AI API.

*   **Ready**: The API is available and the model is loaded.
*   **After Download**: The API is available but the Gemini Nano model needs to be downloaded first. You can trigger the download from this page.
*   **Downloading**: The model is currently being downloaded, with a progress indicator.
*   **Not Enabled**: The required Chrome flag is not enabled.

<!-- Screenshot: 2026-04-07-05-34-options-api-status.png -->
<img src="images/2026-04-07-05-34-options-api-status.png" alt="API Status tab" width="1280" />

## API Playgrounds

The **API Playgrounds** tab provides interactive environments for experimenting with each Built-in AI API.

<!-- Screenshot: 2026-04-07-05-34-options-api-playgrounds.png -->
<img src="images/2026-04-07-05-34-options-api-playgrounds.png" alt="API Playgrounds overview" width="1280" />

### Prompt Lab

The Prompt Lab lets you experiment with the **Prompt API** for general-purpose language model interactions.

*   **System Prompt**: Define a system-level instruction for the model.
*   **Initial Prompts**: Set up multi-turn conversation context.
*   **Temperature & Top-K**: Tune the model's creativity and output diversity.
*   **Expected Input Languages**: Specify which languages the input text will be in (English, Spanish, Japanese).
*   **Expected Output Languages**: Specify which languages the model should respond in.

<!-- Screenshot: 2026-04-07-05-34-playground-prompt-lab.png -->
<img src="images/2026-04-07-05-34-playground-prompt-lab.png" alt="Prompt Lab playground" width="1280" />

### Writer's Studio

The Writer's Studio provides access to both the **Writer API** and the **Rewriter API**.

*   **Writer**: Generate content with configurable tone (formal, neutral, casual), length (short, medium, long), and format (plain text, markdown).
*   **Rewriter**: Refine existing text with similar tone, length, and format options.
*   **Output Language**: Select the language for generated content (English, Spanish, Japanese).

<!-- Screenshot: 2026-04-07-05-34-playground-writers-studio.png -->
<img src="images/2026-04-07-05-34-playground-writers-studio.png" alt="Writer's Studio playground" width="1280" />

### Summarization Station

The Summarization Station lets you test the **Summarizer API** with various strategies.

*   **Type**: Choose a summarization strategy — key-points, TL;DR, teaser, or headline.
*   **Format**: Output as markdown or plain text.
*   **Length**: Short, medium, or long summaries.
*   **Output Language**: Language for the summary output.
*   **Expected Input Languages**: Specify the language(s) of the source text.
*   **Shared Context**: Provide additional context to guide the summarization.

<!-- Screenshot: 2026-04-07-05-35-playground-summarization-station.png -->
<img src="images/2026-04-07-05-35-playground-summarization-station.png" alt="Summarization Station playground" width="1280" />

### Polyglot Panel

The Polyglot Panel provides access to the **Translator API** and **Language Detector API**.

*   **Language Detection**: Automatically detect the language of input text with confidence scores.
*   **Translation**: Translate text between supported language pairs.
*   **Auto-detect Source**: Use the Language Detector to automatically determine the source language before translating.

<!-- Screenshot: 2026-04-07-05-35-playground-polyglot-panel.png -->
<img src="images/2026-04-07-05-35-playground-polyglot-panel.png" alt="Polyglot Panel playground" width="1280" />

### Proofreader

The Proofreader playground tests the **Proofreader API** for spelling and grammar verification.

*   **Expected Input Languages**: Specify the language(s) of the text to proofread.

<!-- Screenshot: 2026-04-07-05-35-playground-proofreader.png -->
<img src="images/2026-04-07-05-35-playground-proofreader.png" alt="Proofreader playground" width="1280" />

## Language Configuration

Several Built-in AI APIs support language configuration:

*   **`outputLanguage`**: Sets the language for generated output (supported by Writer, Rewriter, and Summarizer APIs).
*   **`expectedInputLanguages`**: Declares the expected language(s) of the input text (supported by Summarizer, Proofreader, and Prompt APIs).
*   **`expectedOutputs` / `expectedInputs`**: The Prompt API uses structured objects with `type` and `languages` fields for more granular control.

Currently supported languages: **English (`en`)**, **Spanish (`es`)**, and **Japanese (`ja`)**.

## Using Built-in AI in Workflows

All Built-in AI APIs are available as workflow nodes in the **Workflow Composer**. See [Workflows](Feature-Workflows) for details on the available node types and built-in workflow examples.
