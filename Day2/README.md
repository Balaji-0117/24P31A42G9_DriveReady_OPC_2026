# Day 2 – Prompts, Memory and Python Agents

## Overview

Today's task focuses on building a memory-enabled AI chatbot for **Sweet Crumbs Home Bakery** using Python and the Groq API.

## Concepts Learned

- **System Prompts:** Defining the AI's role, facts, rules, and response format.
- **Message Roles:** Understanding system, user, and assistant messages.
- **Conversation Memory:** Maintaining chat history so the chatbot can remember previous interactions.
- **Python Dictionaries & JSON:** Managing the bakery menu and its prices.
- **Functions & Type Hints:** Creating reusable functions with defined input and return types.
- **Decorators:** Using `@log_call` to log function execution.
- **Exception Handling:** Handling API rate limits and connection errors using `try-except`.

## Implementation

The chatbot is designed to:

- Answer questions about bakery products and prices.
- Provide information about eggless cake availability.
- Follow the 24-hour advance-order policy.
- Remember customer details and previous orders during the conversation.
- Calculate product prices using a Python function.
- Handle API errors with friendly messages.
- Maintain recent conversation history for better responses.

## Technologies Used

- Python
- OpenAI Python SDK
- Groq API
- `json` and `functools` modules

## Execution

Run the Day 1 API setup first to initialize the `client`, then execute the Day 2 Python code in Google Colab.

