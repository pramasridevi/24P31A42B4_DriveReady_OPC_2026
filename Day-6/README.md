# Day 6 – AI-Powered Bakery Assistant Using LangGraph

## 📌 Overview

Day 6 focuses on building an intelligent bakery assistant using **LangChain, LangGraph, and Groq LLM**.

The assistant understands customer messages, identifies their intent, and routes requests to the appropriate AI agent. It can handle cake orders, answer frequently asked questions, provide product prices, check bakery timings, and respond to general greetings.

The project demonstrates how to build an agentic AI workflow using intent classification, conditional routing, and specialized AI agents.

## 🎯 Objectives

- Implement structured output using Pydantic.
- Classify customer messages based on their intent.
- Build workflows using LangGraph.
- Implement conditional routing.
- Create specialized FAQ and Order agents.
- Integrate custom tools with AI agents.
- Stream workflow execution and inspect individual steps.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration and agent creation |
| LangGraph | Workflow orchestration and conditional routing |
| Groq API | LLM inference |
| GPT-OSS-120B | Language model |
| Pydantic | Structured output and validation |
| ChromaDB | FAQ retrieval using RAG |
| Google Sheets | Storing bakery orders |
| Google Colab | Development environment |

## ⚙️ Project Workflow

The assistant follows an intent-based workflow.

1. **Customer Input:** Receives a message from the customer.
2. **Intent Classification:** Uses an LLM with structured output to classify the message.
3. **Conditional Routing:** LangGraph directs the message to the appropriate node.
4. **Agent Execution:** The selected agent handles the request.
5. **Response Generation:** Returns a relevant response to the customer.

## 🔄 Workflow Architecture

```text
             Customer Message
                    |
                    v
           Intent Classification
                    |
                    v
             Conditional Router
                    |
          +---------+---------+
          |         |         |
          v         v         v
       ORDER       FAQ       OTHER
          |         |         |
          v         v         v
     Order Agent FAQ Agent  General
          |         |       Response
          v         v         |
     Get Price  Search FAQ    |
     Log Order  Get Price     |
          |     Check Hours   |
          +---------+---------+
                    |
                    v
              Final Response
```

## 🧠 Core Components

### 1. Intent Classification

Uses Pydantic structured output to classify customer messages into three categories:

- `order` – Customers who want to purchase or book cakes.
- `faq` – Questions about prices, timings, and bakery policies.
- `other` – Greetings or unrelated messages.

### 2. LangGraph Workflow

Uses `StateGraph` to define and execute the workflow.

Main components:

- `START` – Entry point of the workflow.
- `classify` – Identifies the customer's intent.
- `route` – Determines the next execution path.
- `faq` – Handles frequently asked questions.
- `order` – Handles cake orders.
- `other` – Handles general messages.
- `END` – Completes the workflow.

### 3. Specialized AI Agents

**FAQ Agent**

Handles:
- Bakery product prices.
- Opening and closing hours.
- Delivery policies.
- Payment methods.
- Cancellation policies.
- Cake ingredients and allergens.

**Order Agent**

Handles:
- Customer name collection.
- Cake selection.
- Order quantity.
- Pickup date.
- Eggless preferences.
- Price calculation.
- Order validation and Google Sheets storage.

### 4. Custom Tools

| Tool | Function |
|---|---|
| `get_price()` | Calculates the total price of bakery products. |
| `is_open()` | Checks bakery opening hours. |
| `search_faq()` | Retrieves relevant bakery information from ChromaDB. |
| `log_order()` | Validates and saves customer orders to Google Sheets. |

## 🍰 Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## 📚 RAG Integration

ChromaDB is used as a vector database to store bakery FAQs.

The `search_faq()` tool retrieves relevant information based on customer questions.

The knowledge base includes delivery, payment, cancellation, allergens, storage, eggless options, pickup timings, and other bakery policies.

## 🧪 Sample Test Cases

| Customer Message | Expected Intent |
|---|---|
| Do you deliver to my area? | FAQ |
| Book 2 eggless plum cakes for 24 Dec | Order |
| Good morning! | Other |
| Is the plum cake nut-free? | FAQ |

## 🚀 Installation and Setup

### 1. Install Dependencies

```bash
pip install -q langchain langchain-groq langgraph chromadb gspread pydantic
```

### 2. Configure Groq API Key

Add `GROQ_API_KEY` to Google Colab Secrets.

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

### 3. Configure Google Sheets

Authenticate your Google account to enable order storage.

```python
from google.colab import auth

auth.authenticate_user()
```

### 4. Run the Notebook

Open the notebook in Google Colab and execute the cells in sequence.

## 📈 Learning Outcomes

Through this task, I learned:

- Structured output using Pydantic.
- Intent classification using LLMs.
- Building AI workflows with LangGraph.
- Conditional edges and workflow routing.
- Creating multiple specialized AI agents.
- Integrating custom tools with LangChain.
- Implementing RAG with ChromaDB.
- Streaming and debugging LangGraph workflows.

## 🔮 Future Enhancements

- Develop a web interface for customer interactions.
- Integrate WhatsApp-based ordering.
- Add automated order confirmation notifications.
- Implement real-time order tracking.
- Support additional Indian languages.
- Add persistent conversation memory.

## 👩‍💻 Author

**Rama Sri Devi**

B.Tech – Computer Science Engineering (AI & ML)

---

⭐ If you find this project interesting, consider giving the repository a star!
