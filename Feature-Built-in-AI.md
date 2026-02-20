# Feature: Built-in AI

The Agentic Web Learning Tool integrates deeply with Chrome's **Built-in AI** capabilities (Gemini Nano), allowing you to run powerful AI models directly on your device without sending data to the cloud.

## API Status Dashboard

The **API Status** tab (under **Built-in AI** in the Options page) is your command center for knowing the status of local models.

![API Status Dashboard](images/api-status.png)

* **Model Availability**: Shows which APIs (Prompt, Writer, Rewriter, Summarizer, etc.) are available on your system.
* **Download Status**: If a model requires downloading, this dashboard allows you to trigger the download and monitor progress.
* **Troubleshooting**: Provides status indicators (Ready, Not Available, Needs Download) and direct links to `chrome://flags` and `chrome://components` to diagnose environment issues.

## Playgrounds

The extension includes a suite of "Playgrounds" designed to let you experiment with each API in isolation.

### Prompt Lab

![Prompt Lab](images/prompt-lab.png)

* **API**: Prompt API (Language Model)
* **Description**: A chat interface for interacting with the Gemini Nano model.
* **Features**:
  * Set custom **System Prompts**.
  * Adjust **Temperature** and **Top K** parameters.
  * View token usage statistics (Context Window, Tokens Used).

### Writer's Studio

![Writer's Studio](images/writers-studio.png)

* **API**: Writer API & Rewriter API
* **Description**: Tools for generating and refining text, including **Shared Context** support.
* **Features**:
  * **Writer**: Generate new content with options for **Tone** (Neutral, Formal, Casual), **Length** (Short, Medium, Long), and **Format** (Markdown, Plain Text).
  * **Rewriter**: Refine existing text with options for **Tone** (As Is, More Formal, More Casual), **Length** (As Is, Shorter, Longer), and **Format** (As Is, Markdown, Plain Text).

### Summarization Station

![Summarization Station](images/summarization-station.png)

* **API**: Summarization API
* **Description**: Summarize long blocks of text.
* **Features**:
  * Choose summary **Type** (Key Points, TL;DR, Teaser, Headline).
  * Select **Format** (Markdown, Plain Text).
  * Adjust **Length** (Short, Medium, Long).

### Polyglot Panel

![Polyglot Panel](images/polyglot-panel.png)

* **API**: Translation API & Language Detection API
* **Description**: On-device language tools.
* **Features**:
  * **Detect**: Identify the language of input text with confidence scores.
  * **Translate**: Translate text between supported language pairs.
  * **Source**: Supports **Auto-Detect** or manual selection.
  * _Note_: Supports a fixed set of 13 languages (English, Spanish, Japanese, French, German, Chinese, Hindi, Portuguese, Russian, Italian, Korean, Turkish, Vietnamese).

### Proofreader

![Proofreader](images/proofreader.png)

* **API**: Proofreader API
* **Description**: Checks text for grammar and spelling errors.
* **Features**:
  * **Configuration**: Toggle **Include Error Types** and **Include Explanations**.
  * **Review**: View original vs corrected text with detailed explanations.
  * **Limitations**: Currently restricted to **English** input due to API limitations.

## Setup

To enable these features, you should run Chrome with specific flags. Please refer to the **[Evaluation Environment](Evaluation-Environment)** guide for detailed setup instructions using the `chrome-ai` launcher.
