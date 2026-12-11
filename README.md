# GROQ-CHATBOT
# GROQ CHATBOT

## Overview

GROQ CHATBOT is an AI-powered conversational chatbot developed using the Groq API. It provides real-time responses to user queries and maintains conversational context to support continuous interactions.

The chatbot uses a rolling context window to retain the last 10 question-answer exchanges, allowing it to understand previous messages and provide context-aware responses.

## Features

- AI-powered conversational interface using the Groq API.
- Maintains context for the last 10 question-answer exchanges.
- Supports continuous conversations with unlimited user queries.
- Provides context-aware responses based on previous interactions.
- Terminates the chatbot when the user enters `exit`.
- Uses Python Requests for API communication.

## Technologies Used

- Python
- Groq API
- Requests Library
- Google Colab

## Project Structure

```text
GROQ-CHATBOT/
│
├── GROQ_CHATBOT.ipynb
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/S-Karthiga/GROQ-CHATBOT.git
```

### 2. Navigate to the Project Directory

```bash
cd GROQ-CHATBOT
```

### 3. Install Dependencies

```bash
pip install requests
```

### 4. Configure the API Key

Obtain a Groq API key from the Groq developer platform.

In Google Colab, securely configure the API key using Colab Secrets with the secret name:

```text
GROQ_API_KEY
```

Do not expose your API key in the source code or public repository.

### 5. Run the Notebook

Open `GROQ_CHATBOT.ipynb` in Google Colab and execute the notebook cells in order.

## Usage

1. Run the notebook cells to initialize the chatbot.
2. Enter a question in the input prompt.
3. Continue asking questions to interact with the chatbot.
4. The chatbot retains the last 10 question-answer exchanges as conversational context.
5. Enter `exit` to terminate the session.

## Context Management

The chatbot uses Python's `deque` with a maximum capacity of 20 messages.

This stores up to 10 user messages and 10 assistant responses. When the limit is reached, older messages are automatically removed to maintain the rolling context window.

The conversation history is maintained during the current execution session and is not permanently stored.

## Future Enhancements

- Add a graphical user interface.
- Implement persistent conversation history.
- Support multiple chatbot models.
- Add conversation export functionality.
- Improve error handling and response management.

## Author

**Karthiga**

GitHub: [S-Karthiga](https://github.com/S-Karthiga)

## License

This project is developed for educational and learning purposes.
