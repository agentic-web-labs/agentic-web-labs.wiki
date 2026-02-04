# Feature: Built-in AI

The Agentic Web Learning Tool integrates deeply with Chrome's **Built-in AI** capabilities (Gemini Nano), allowing you to run powerful AI models directly on your device without sending data to the cloud.

## API Status Dashboard

The **API Status** tab (under **Built-in AI** in the Options page) is your command center for knowing the status of local models.

* **Model Availability**: Shows which APIs (Prompt, Writer, Rewriter, Summarizer, etc.) are available on your system.
* **Download Status**: If a model requires downloading, this dashboard allows you to trigger the download and monitor progress.
* **Troubleshooting**: Provides status indicators (Ready, Error, After Download) to help diagnose environment issues.

## Playgrounds

The extension includes a suite of "Playgrounds" designed to let you experiment with each API in isolation.

### Prompt Lab

* **API**: Prompt API (Language Model)
* **Description**: A chat interface for interacting with the Gemini Nano model.
* **Features**:
  * Set custom **System Prompts**.
  * Adjust **Temperature** and **Top K** parameters.
  * View token usage statistics.

### Writer's Studio

* **API**: Writer API & Rewriter API
* **Description**: Tools for generating and refining text.
* **Features**:
  * **Writer**: Generate new content based on a prompt.
  * **Rewriter**: Refine existing text with options for **Tone** (Formal, Casual) and **Length** (Short, Long).
  * _Note_: Options are strictly typed to match Chrome's API capabilities.

### Summarization Station

* **API**: Summarization API
* **Description**: Summarize long blocks of text.
* **Features**:
  * Choose summary **Type** (Key Points, Teaser, Headline, Abstract).
  * Select **Format** (Markdown, Plain Text).
  * Adjust **Length** (Short, Medium, Long).

### Polyglot Panel

* **API**: Translation API & Language Detection API
* **Description**: On-device language tools.
* **Features**:
  * **Detect**: Identify the language of input text.
  * **Translate**: Translate text between supported language pairs.
  * _Note_: Target languages rely on currently installed language packs.

### Proofreader

* **API**: Proofreader API
* **Description**: Checks text for grammar and spelling errors.
* **Limitations**: Currently restricted to **English** input due to API limitations.

## Setup

To enable these features, you should run Chrome with specific flags. Please refer to the **[Evaluation Environment](Evaluation-Environment)** guide for detailed setup instructions using the `chrome-ai` launcher.
