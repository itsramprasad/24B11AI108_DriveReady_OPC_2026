# AutoMate AI 🚗
### Your Journey. Your Intelligent Co-Pilot.

AutoMate AI is a simple AI-powered automotive assistant. It helps users understand cars and make better decisions when buying a new or used vehicle.

This project is built using **Python, LangChain, and the Groq language model**. It runs in **Google Colab** and allows users to ask questions through an interactive chat.

> **Project note:** This is a Day 1 learning prototype. It provides general automotive guidance. It is not connected to live car prices, dealer stock, or an official vehicle-information database.

---

## 1. Why AutoMate AI?

Choosing a car can be difficult. A buyer may have questions about budget, fuel type, family needs, safety, maintenance, or used-car condition.

AutoMate AI gives users a place to ask these questions in simple English. It can explain important points, compare vehicle options at a general level, and suggest what a buyer should check before making a decision.

## 2. What can it do?

- **Car-buying guidance:** Helps users think about budget, family size, driving needs, location, and personal preferences.
- **Fuel-type explanations:** Explains petrol, diesel, CNG, hybrid, and electric vehicles.
- **Vehicle comparisons:** Gives high-level comparisons and explains the advantages and disadvantages of different options.
- **First-time buyer help:** Suggests useful questions and points to consider before buying a first car.
- **Safety explanations:** Explains features such as ABS, airbags, and ADAS in simple language.
- **Maintenance guidance:** Explains basic vehicle maintenance topics.
- **Used-car checklist:** Suggests inspection questions and reminds buyers to check documents and arrange an independent mechanical inspection.

## 3. How does it work?

The project follows a simple flow:

1. **User asks a question** — for example, “I need a family car. What should I consider?”
2. **Prompt is prepared** — LangChain combines the question with AutoMate AI's instructions and recent chat history.
3. **Question is sent to the model** — the `ChatGroq` connection sends the prompt to the configured Groq-hosted model.
4. **Answer is generated** — the language model prepares a response.
5. **Output is displayed** — `StrOutputParser` converts the model response into plain text.
6. **Chat history is updated** — the question and answer are saved in memory so the next question can use the earlier conversation.

### Simple architecture

```text
User
  |
  v
Interactive Chat
  |
  v
LangChain Prompt
(System Instructions + Chat History + User Question)
  |
  v
Groq Language Model
(openai/gpt-oss-120b)
  |
  v
Text Output Parser
  |
  v
Answer shown to User
  |
  v
Conversation History Updated
```

## 4. Technology used

| Technology | Why it is used |
|---|---|
| Python | Main programming language |
| Google Colab | To run the notebook and Python task |
| LangChain | To connect the prompt, model, and conversation flow |
| LangChain Core | To create prompts, manage messages, and parse output |
| LangChain-Groq | To connect LangChain with Groq |
| Groq API | Provides access to the hosted language model |
| Colab Secrets | Stores the API key securely |

**Model configured in this project:** `openai/gpt-oss-120b`

## 5. Project files

```text
AutoMate-AI/
│
├── README.md
│   Project information and setup guide
│
├── task.py
│   Main Python source code for the task
│
└── AutoMate_AI_Day_01.ipynb
    Google Colab notebook with step-by-step code
```

- **`README.md`** explains the project and how to run it.
- **`task.py`** contains the Python implementation.
- **`AutoMate_AI_Day_01.ipynb`** presents the same workflow in notebook cells, with explanations and testing prompts.

## 6. How to run the project

This code is designed for **Google Colab** because it reads the API key using `google.colab.userdata`.

### Step 1: Open Google Colab

Open [Google Colab](https://colab.research.google.com/) and upload `AutoMate_AI_Day_01.ipynb`, or open a notebook and upload `task.py`.

### Step 2: Install the required packages

Run this command in a Colab code cell:

```python
!pip install -U langchain langchain-groq
```

### Step 3: Create a Groq API key

1. Visit [Groq Console](https://console.groq.com/keys).
2. Create an API key.
3. Copy the key and keep it private.

### Step 4: Add the key to Colab Secrets

1. In Google Colab, open the **Secrets** panel (key icon).
2. Add a new secret named `GROQ_API_KEY`.
3. Paste your Groq API key as its value.
4. Enable notebook access for the secret.

The code reads the key from Colab Secrets. It stops with an error if the key is missing.

**Security tip:** Do not write your API key directly in the Python code or upload it to a public GitHub repository.

### Step 5: Run the code

For the notebook, run all cells from top to bottom. For `task.py`, run it in the configured Google Colab environment.

After successful setup, AutoMate AI displays a welcome message and waits for the user's questions.

## 7. Main code sections explained

### A. Importing libraries

The code imports Python and LangChain tools. These provide the model connection, prompt template, message history, and text output parser.

### B. Loading the API key

The program reads `GROQ_API_KEY` from Colab Secrets. This avoids writing the private key directly in the source code.

### C. Connecting to the model

`ChatGroq` is used to configure the language model. The project selects `openai/gpt-oss-120b` and sets `temperature=0` to make responses less random.

### D. Creating the system prompt

The system prompt defines how AutoMate AI should behave. It tells the assistant to:
- Help with car-buying decisions and automotive questions.
- Respond in English.
- Ask a follow-up question when important details are missing.
- Avoid inventing current prices, mileage, specifications, ratings, or availability.
- Explain trade-offs and keep answers friendly and simple.

### E. Creating the conversation chain

`ChatPromptTemplate` arranges the system instructions, conversation history, and new user question. `MessagesPlaceholder` provides a place for previous messages.

The pipeline operator `|` connects the prompt, language model, and output parser into one chain.

### F. Managing conversation memory

The variable `chat_history` stores user and assistant messages during the current session. The project keeps a maximum of **8 conversation turns**.

One turn means one user question and one assistant answer. The history is temporary and is cleared when the Colab runtime restarts.

### G. Resetting the chat

The `reset_chat()` function clears the stored conversation history. The user can type `reset` to start a fresh conversation.

### H. Interactive chat

The final loop accepts questions continuously. It displays the assistant's response, handles reset commands, and stops when the user types `exit`, `quit`, or `bye`.

## 8. Example questions to try

```text
I am buying my first car. What information do you need from me?

Explain petrol, diesel, CNG, hybrid, and electric cars.

I have a family of five. What should I consider before choosing a car?

What should I check before buying a second-hand car?

Explain ABS, airbags, and ADAS in simple English.

What are the advantages and disadvantages of an electric car for city driving?
```

## 9. Chat commands

| Command | What it does |
|---|---|
| `reset` | Clears the current conversation history |
| `exit` | Ends the chat |
| `quit` | Ends the chat |
| `bye` | Ends the chat |

## 10. Limitations

AutoMate AI is a learning prototype, so it has some limitations:

- It does not check live car prices or on-road costs.
- It does not access dealer inventory or vehicle availability.
- It does not verify current variants, mileage, exact specifications, crash-test ratings, or recalls.
- Its answers may be incomplete or outdated.
- Conversation history is temporary and is not saved permanently.

Always verify important details using current official sources. Before buying a used car, check its documents and arrange an independent inspection by a qualified mechanic. The assistant does not replace professional mechanical, legal, or financial advice.

## 11. What I learned from this project

This task helped demonstrate how to:

- Connect a Python program to a hosted language model.
- Use LangChain to prepare prompts and connect model steps.
- Give an AI assistant a specific role using system instructions.
- Send questions and receive text responses.
- Maintain short-term conversation memory.
- Store and access an API key securely using Colab Secrets.

## 12. Future improvements

The project can be improved in later versions by adding:

- A trusted car-specification database.
- Side-by-side comparison tables.
- Retrieval from official vehicle documents.
- Approved tools for checking current prices and listings.
- A simple web interface.
- Optional support for more languages.

## Useful links

- [Google Colab](https://colab.research.google.com/)
- [Groq API Keys](https://console.groq.com/keys)
- [Groq Model Catalogue](https://console.groq.com/docs/models)
- [LangChain Documentation](https://python.langchain.com/docs/)

---

**AutoMate AI — Your Journey. Your Intelligent Co-Pilot.**
