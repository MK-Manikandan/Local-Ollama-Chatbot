# Local Ollama Chatbot

A modular, terminal-based chatbot interface designed to run local Large Language Models (LLMs) using the [Ollama](https://ollama.com/) framework. This tool provides a refined user experience with streaming responses, performance metrics, and session persistence.

## 🚀 Features

- **Cross-Platform Compatibility**: Fully functional on both **Windows** and **Unix-based systems** (Linux/macOS).
- **Model Management**: Automatically detects locally installed Ollama models and provides a selection menu.
- **Automatic Cleanup**: To optimize system resources, it identifies and stops other running Ollama models before starting your session.
- **Streaming Responses**: Real-time text generation for a more interactive feel.
- **Performance Metrics**: Displays token usage (input/output) and timing statistics (generation/total request time) for every interaction.

## 🛠️ How It Works

1.  **Initialization**: The script clears the terminal and looks for an existing `chat_context.json` file.
2.  **Context Loading**: If a previous session is found, you are prompted to load it. If accepted, the history is loaded into the session context.
3.  **Model Selection**: You select a model from your local library. The script then stops any other active Ollama models to ensure maximum performance.
4.  **Chat Loop**: The interface enters a continuous loop where user input is sent to the LLM. Responses are streamed directly to the terminal.
5.  **Shutdown**: Upon exiting, the script stops the active model to free up system memory.

## ⌨️ Commands

During the chat session, you can use the following specialized commands:

- `bye`: Exits the chat session and triggers the shutdown process.
- `chat_context`: Displays the entire conversation history of the current session (excluding the hidden system persona and initial greeting).
- `stats`: Displays session statistics, including token usage (input/output), total generation time, and average processing speed.

## 💾 Context Persistence

The program manages a `chat_context.json` file to help you maintain continuity across sessions:

- **Auto-Detection**: On startup, the program automatically detects if `chat_context.json` is present and asks if you would like to resume the previous conversation.
- **Smart Save**: When you exit the chat (using `bye` or `Ctrl+C`), the program explicitly asks if you want to save the current session context.
- **Format**: Data is stored in a standard JSON format compatible with the Ollama API message structure.

## 📋 Prerequisites

- **Ollama**: Must be installed and running on your system.
- **Python 3.x**: Required to execute the script.
- **Ollama Python Library**: Install via pip:
  ```bash
  pip install ollama
  ```

## 🏃 Running the Program

Simply execute the script from your terminal:

```bash
python local_chatbot.py
```