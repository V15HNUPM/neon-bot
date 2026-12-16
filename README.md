# Neon Bot

A lightweight, terminal-based AI chatbot built with Python, the OpenAI Python SDK, and Groq. Neon Bot explores real-time response streaming, conversational context management, token tracking, and conversation summarization using an LLM.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-API-F55036)
![OpenAI SDK](https://img.shields.io/badge/OpenAI-Python_SDK-412991)
![Interface](https://img.shields.io/badge/Interface-CLI-222222)

## Features

- **Interactive CLI:** Chat with the AI directly from your terminal.
- **Streaming responses:** Display responses incrementally as they arrive.
- **Conversational memory:** Maintain message history within the current session.
- **Context management:** Includes message trimming and LLM-based conversation summarization methods.
- **Token tracking:** Tracks input, output, and total token usage when usage data is returned by the API.
- **Input validation:** Restricts user prompts to 10 tokens using `tiktoken`.
- **Environment variables:** Loads the Groq API key from a local `.env` file.
- **Session report:** Displays stored messages and total recorded token consumption when the chat ends.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Python | Application logic |
| Groq API | LLM inference |
| OpenAI Python SDK | API client and response streaming |
| `openai/gpt-oss-20b` | Language model |
| `tiktoken` | Local input token estimation |
| `python-dotenv` | Environment variable management |

## Project Structure

```text
Chat_Bot/
├── chat_bot.py        # Main chatbot application
├── requirements.txt   # Python dependencies
├── README.md          # Project documentation
├── .gitignore         # Git exclusions
├── .env               # Local API credentials (do not commit)
└── .venv/             # Local virtual environment (do not commit)
```

## Getting Started

### 1. Prerequisites

- Python 3 and pip
- A Groq API key from the [Groq Console](https://console.groq.com/keys)
- An internet connection

### 2. Set Up the Virtual Environment

Open a terminal inside the project directory:

```bash
cd Chat_Bot
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

The application uses these external Python packages:

```text
openai
python-dotenv
tiktoken
```

### 4. Configure the API Key

Create a `.env` file in the project directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Never commit your actual API key to GitHub. Make sure your `.gitignore` includes:

```gitignore
.env
.venv/
__pycache__/
*.pyc
```

### 5. Run the Chatbot

```bash
python chat_bot.py
```

## Example Usage

Illustrative terminal session (actual model responses may vary):

```text
ask something: (type 'q' to terminate): hello
Hello! I'm Neon Bot, your AI assistant. How can I help?

ask something: (type 'q' to terminate): what is docker?
Docker is a tool for packaging and running applications in containers.

ask something: (type 'q' to terminate): q
good luck
```

After quitting, the application prints the stored conversation and total recorded token usage.

## How It Works

```mermaid
flowchart TD
    A[User input] --> B{Quit command?}
    B -->|Yes| C[Print session report]
    B -->|No| D{Within 10-token limit?}
    D -->|No| A
    D -->|Yes| E[Append input to message history]
    E --> F[Send conversation to Groq API]
    F --> G[Stream response to terminal]
    G --> H[Record available token usage]
    H --> I[Save assistant response]
    I --> J[Check summarization condition]
    J --> A
```

The `ChatBot` class initializes the API client and system prompt, maintains the conversation history, and handles streamed completions. The system prompt defines the assistant's name and encourages concise, helpful answers.

### Context Management

The project implements two approaches to managing conversation history:

| Method | Purpose |
| --- | --- |
| `trim_messages()` | Retain system messages and the most recent conversation messages. |
| `summarize_messages()` | Condense older conversation messages into a summary while retaining newer messages. |

These mechanisms are experimental in the current implementation. Trimming is disabled, and the summarization counter needs to be updated per conversation turn before periodic summarization will work as intended.

## Current Limitations

- Conversation history is stored in memory and is lost when the program exits.
- Prompts are limited to 10 locally estimated tokens and are converted to lowercase.
- The local tokenizer may differ from the model's actual tokenizer.
- Token tracking depends on API usage metadata; summarization calls are not included in the counters.
- API errors and network failures do not yet have dedicated error handling.

## Roadmap

- [ ] Fix periodic conversation summarization.
- [ ] Implement token-budget-based context management.
- [ ] Add API error handling and retries.
- [ ] Make the model and prompt limit configurable.
- [ ] Add persistent conversation history using SQLite.
- [ ] Add unit tests for message and token management.
- [ ] Expose the chatbot through a FastAPI backend.
- [ ] Containerize the application with Docker.

## Learning Objectives

This project is a practical exploration of integrating LLM APIs into Python applications, managing conversational state, streaming responses, and controlling context and token consumption.
