# AutoMate AI — Day 2 🚗
### Prompting and Python Foundations

AutoMate AI is an AI-powered automotive assistant that helps people understand vehicles and make better car-buying decisions.

Day 2 builds on the Day 1 chatbot by introducing prompt-engineering and Python concepts. The exercises focus on writing clear instructions, organizing vehicle enquiries, handling data, and preparing Python functions that can be used as tools.

The initial customer segment for the product is **independent used-car dealerships**.

> **Project status:** Day 2 is a learning exercise. It demonstrates prompting and Python foundations; it is not yet a complete autonomous dealership assistant.

---

## 1. Goal of Day 2

The goal is to improve the foundation of AutoMate AI. The exercises show how to:
- Give an AI assistant clear instructions.
- Guide responses with examples.
- Organize vehicle enquiry information in JSON.
- Use Python dictionaries and functions safely.
- Add logging with decorators.
- Define a LangChain tool.
- Keep a short conversation history.
- Handle errors gracefully.

## 2. Topics covered

### 2.1 System messages

A system message tells the AI how it should behave. It defines the assistant's role, important facts, rules, and expected response format.

For AutoMate AI, the system message gives the model its automotive-assistant role and instructs it to respond only in English.

**Why it is useful:** Clear instructions help keep responses focused and consistent.

### 2.2 Few-shot prompting

Few-shot prompting means giving the model a small number of examples along with the instructions.

In this task, examples guide how automotive requests should be classified.

**Why it is useful:** Examples show the model what kind of output is expected for similar requests.

*These examples are prompt context. They do not train or fine-tune the model.*

### 2.3 JSON output

JSON is a structured format that stores information as key-value pairs.

This task uses JSON to extract details from a vehicle enquiry in a consistent format. Python's `json.loads()` is used to check whether the generated JSON can be parsed.

**Why it is useful:** Structured information is easier for a program to read and process than a free-form paragraph.

### 2.4 Python dictionaries

A dictionary stores information as key-value pairs.

The `.get()` method reads a value safely and can return a default when the requested key is missing.

**Why it is useful:** It helps avoid errors when an enquiry does not contain every expected field.

### 2.5 Type hints and docstrings

- **Type hints** describe the expected types of a function's inputs and return value.
- **Docstrings** explain what a function does.

**Why they are useful:** They make code easier to understand, maintain, and reuse.

### 2.6 Decorators

A decorator adds an extra action around a function without changing the function's main logic.

In this task, a decorator demonstrates function-call logging.

**Why it is useful:** Logging helps developers understand when a function is called and trace program execution.

### 2.7 LangChain `@tool`

LangChain's `@tool` decorator can turn a Python function into a tool definition that a LangChain application can use.

Day 2 demonstrates how a Python function can be prepared as a LangChain tool.

**Important:** This is a tool-definition exercise. It is not yet a complete autonomous agent that independently decides when to use tools.

### 2.8 Manual conversation memory

Conversation memory stores recent questions and answers so the assistant can use earlier messages as context.

The Day 2 exercise retains at most **8 question-and-answer turns**. One turn means one user question and one assistant response.

**Why it is useful:** Users can ask follow-up questions without repeating all the information from earlier messages.

### 2.9 Exception handling

Exception handling uses `try` and `except` to manage errors.

The task applies it to situations such as invalid input, JSON parsing problems, and API failures.

**Why it is useful:** It allows the program to show a helpful error message instead of stopping unexpectedly.

---

## 3. How the Day 2 workflow works

The exercises follow this general flow:

1. The user provides an automotive enquiry.
2. The system message gives the AI its role and rules.
3. Few-shot examples guide the model's classification of the enquiry.
4. Enquiry information is represented in JSON.
5. Python can parse and validate the structured output.
6. Python functions and a LangChain tool demonstrate how application logic can be organized.
7. Recent conversation history can provide context for follow-up questions.
8. Exception handling helps manage errors.

### Simple concept flow

```text
Automotive Enquiry
        |
        v
System Message
(Role, Facts and Rules)
        |
        v
Few-Shot Prompting
(Examples)
        |
        v
Structured JSON Output
        |
        v
Python Processing
(Dictionaries and Functions)
        |
        v
LangChain Tool Definition
        |
        v
Conversation Memory
        |
        v
Error Handling
```

This diagram represents the concepts practised in Day 2. It does not mean every exercise is connected into one autonomous agent.

## 4. Technology used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | Used for the LangChain tool exercise |
| LangChain-Groq | Connects LangChain with the Groq API |
| Groq API | Provides access to the language model |
| Google Colab | Environment used to run the notebook |
| JSON | Represents structured vehicle enquiry information |

## 5. Project files

```text
AutoMate-AI/
│
├── README.md
│   Day 2 project explanation and setup guide
│
├── task.py
│   Required Python source file for submission
│
└── AutoMate_AI_Day_02.ipynb
    Google Colab notebook containing the exercises
```

- **`README.md`** explains the Day 2 topics and setup.
- **`task.py`** is the required Python source file for the task.
- **`AutoMate_AI_Day_02.ipynb`** contains the notebook exercises and the Day 2 checklist.

## 6. How to run the task

The task is designed to run in **Google Colab**.

### Step 1 — Open the notebook

Open [Google Colab](https://colab.research.google.com/) and upload `AutoMate_AI_Day_02.ipynb`.

### Step 2 — Install the required packages

Run this command in a Colab code cell:

```python
%pip install -U langchain langchain-groq
```

### Step 3 — Add the Groq API key

1. Visit [Groq Console](https://console.groq.com/keys).
2. Create an API key.
3. Open the **Secrets** panel in Google Colab.
4. Add a secret named `GROQ_API_KEY`.
5. Paste your API key as the secret value.
6. Enable notebook access for the secret.

Keep the API key private. Do not hardcode it in your Python file or publish it in a public repository.

### Step 4 — Run the notebook

Run the cells from top to bottom and complete the Day 2 checklist at the end of the notebook.

### Step 5 — Run the Python source file

The required submission file is `task.py`. Run it in the configured Google Colab environment after installing the dependencies and adding the `GROQ_API_KEY` secret. The script uses the Colab `userdata` API.

## 7. Language

The AutoMate AI system prompt instructs the model to respond only in **English**. The notebook and project documentation are also written in English.

## 8. Limitations

The Day 2 chatbot does not access:
- Live vehicle listings or dealer inventory.
- Current car prices or on-road costs.
- Verified vehicle specifications.
- Current recall information.

Its responses should be treated as general guidance. Always verify important vehicle details using official and trusted sources.

The Day 2 exercises demonstrate individual prompting and Python concepts. The LangChain `@tool` example is not, by itself, a complete autonomous agent.

## 9. What I learned

After completing Day 2, I practised:
- Writing clear system messages.
- Using few-shot examples in prompts.
- Extracting information into JSON.
- Validating JSON with Python.
- Reading dictionary values safely with `.get()`.
- Writing functions with type hints and docstrings.
- Using decorators for logging.
- Defining a LangChain tool with `@tool`.
- Maintaining short conversation history.
- Handling errors with `try/except`.

## 10. Future improvements

These concepts can be used in future versions of AutoMate AI to:
- Organize customer vehicle enquiries into structured records.
- Add more useful automotive enquiry categories.
- Connect approved tools to support dealership workflows.
- Build a complete agent that can use tools when appropriate.
- Add a simple interface for dealership staff.
- Connect trusted vehicle information sources.

## Useful links

- [Google Colab](https://colab.research.google.com/)
- [Groq API Keys](https://console.groq.com/keys)
- [Groq Model Catalogue](https://console.groq.com/docs/models)
- [LangChain Documentation](https://python.langchain.com/docs/)

---

**AutoMate AI — Your Journey. Your Intelligent Co-Pilot.**
