# Day 3 – Your First AI Agent with LangChain

## Overview
Today's task focuses on understanding AI agents and building a bakery assistant using LangChain and the Groq API.

## Concepts Learned
- **Chatbot vs AI Agent:** A chatbot answers questions, while an agent can use tools and take actions to achieve a goal.
- **Four Parts of an Agent:** Brain (LLM), instructions (system prompt), tools and memory.
- **Agent Loop:** Think → Act → Observe → Repeat.
- **Three Levels of AI:** Traditional software, Generative AI and Agentic AI.
- **LangChain:** Connecting language models, prompts and output parsers.
- **Testing AI Assistants:** Using CSV test cases to check response accuracy.

## Implementation
- Configured the Groq LLM using `ChatGroq`.
- Created a reusable prompt using `ChatPromptTemplate`.
- Maintained conversation history using `MessagesPlaceholder`.
- Built a LangChain chain using `prompt | llm | StrOutputParser()`.
- Implemented a chat function to remember previous messages.
- Created automated tests using CSV files to check expected responses.
- Explored LangChain's `create_agent()` with an empty tool list as an introduction to agents.

## Technologies Used
- Python
- LangChain
- LangChain-Groq
- Groq API
- CSV

## Execution
1. Add `GROQ_API_KEY` to Google Colab Secrets.
2. Install the required LangChain packages.
3. Run the assistant setup and chat code.
4. Provide the required CSV test file and execute `run_tests()`.

## Learning Outcome
Learned the fundamentals of AI agents, LangChain components, conversation memory and automated testing of AI-powered assistants.

**Next Step:** Adding real tools to the agent and enabling it to perform actions.