# Day 1 – How LLMs Work and My First API Call

## Overview

On Day 1 of the AI Agents workshop, I learned the fundamentals of Large Language Models (LLMs) and made my first API call using Python in Google Colab.

The practical task was to connect to the Groq API using the OpenAI Python library, send prompts to an LLM, and build a simple AI assistant for **Sweet Crumbs Home Bakery**.

## What I Learned

- **API:** An API allows my Python program to send a request to a hosted AI model and receive its response.
- **LLM (Large Language Model):** An LLM generates text by predicting the next token repeatedly.
- **Tokens:** Text is processed in small units called tokens. API usage and context limits are measured in tokens.
- **Temperature:** Controls the randomness of a model's responses. A lower value is useful for focused, consistent answers; a higher value allows more variation.
- **System message:** Defines the assistant's role, behaviour, rules and response format.
- **No automatic memory between calls:** If I want the model to use earlier conversation details, my application must send the relevant conversation history again.
- **Context window:** The amount of input and output the model can handle in one request.
- **Hallucination:** An LLM can produce a confident-sounding answer that is not supported by facts. Clear instructions and reliable information help reduce this risk.

## Task 1 – My First API Call

First, I installed the OpenAI Python package and imported the required libraries. I used a Groq API key stored in Google Colab Secrets and configured the OpenAI client to use Groq's API endpoint.

```python
!pip install -q openai

from google.colab import userdata
from openai import OpenAI

client = OpenAI(
    api_key=userdata.get("GROQ_API_KEY"),
    base_url="https://api.groq.com/openai/v1"
)

response = client.chat.completions.create(
    model="openai/gpt-oss-20b",
    messages=[
        {"role": "system", "content": "You are a funny joker"},
        {"role": "user", "content": "tell me a joke"}
    ]
)

print(response.choices[0].message.content)
```

### What this code does

1. Installs and imports the OpenAI Python library.
2. Retrieves the Groq API key from Google Colab Secrets.
3. Creates an API client configured with Groq's endpoint.
4. Sends a system instruction and a user prompt to the model.
5. Prints the assistant's generated response.

**Result:** The model returned a joke based on the prompt and the system instruction.

## Task 2 – Sweet Crumbs Home Bakery Assistant

Next, I created a simple AI assistant for a fictional home bakery named **Sweet Crumbs Home Bakery**.

The system prompt provides the assistant with the bakery's facts, rules and response format. I used a low temperature (`0.2`) to keep answers focused and consistent, especially when responding about prices and order requirements.

```python
SYSTEM = """ROLE:   You are the assistant for Sweet Crumbs Home Bakery.
FACTS:  We bake to order. Orders need 24 hours' notice. All cakes have eggless versions.
        Plum cake Rs 500. Chocolate cake Rs 650. Cupcake Rs 80.
RULES:  Never promise a delivery time. If the answer isn't in FACTS, say "I'll check with the owner."
FORMAT: Under 50 words, friendly, English or Telugu matching the customer."""

response = client.chat.completions.create(
    model="openai/gpt-oss-20b",
    temperature=0.2,
    messages=[
        {"role": "system", "content": SYSTEM},
        {"role": "user", "content": "Can I get an eggless cake today evening?"}
    ],
)

print(response.choices[0].message.content)
# print(response.usage)
```

### Bakery information provided to the assistant

| Item | Information |
|---|---|
| Plum cake | ₹500 |
| Chocolate cake | ₹650 |
| Cupcake | ₹80 |
| Eggless option | Available for all cakes |
| Order notice | 24 hours required |

### Rules followed by the assistant

- Never promise a delivery time.
- If the answer is not available in the given facts, respond: **"I'll check with the owner."**
- Keep the response under 50 words.
- Be friendly and reply in English or Telugu, matching the customer's language.

### Expected behaviour

For the question, **"Can I get an eggless cake today evening?"**, the assistant should explain that eggless cakes are available, but orders require 24 hours' notice. Therefore, it should not confirm an order for the same evening.

## Key Takeaways

1. I learned how to connect a Python program to a hosted LLM through an API.
2. I learned how system and user messages guide the model's response.
3. I used a system prompt to define a business assistant's role, facts, rules and output format.
4. I learned why a low temperature is suitable for fact-based responses.
5. I understood that the model should not invent business information when the answer is not provided.
6. I learned that API usage information can be inspected through `response.usage`.

## Day 1 Completion

<details>
<summary>Completed tasks</summary>

- [x] Installed the OpenAI Python package.
- [x] Configured the OpenAI client to use the Groq API.
- [x] Retrieved the API key securely using Google Colab Secrets.
- [x] Made my first chat completion API call.
- [x] Created a system prompt for Sweet Crumbs Home Bakery.
- [x] Set a low temperature for a focused response.
- [x] Sent a customer question and printed the model's response.

</details>

---

**Day:** 1  
**Topic:** How LLMs Work and Your First API Call  
**Tools:** Python, Google Colab, OpenAI Python SDK, Groq API  
**Model used:** `openai/gpt-oss-20b`
