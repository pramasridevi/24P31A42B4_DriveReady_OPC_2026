# 🍰 AI-Powered Bakery Order Assistant

An AI-powered bakery order management system built using **Python, LangChain, LangGraph, and Groq LLM**. This project demonstrates how Agentic AI can automate customer order processing while keeping the bakery owner involved in the final approval process.

The assistant understands customer messages, extracts structured order details, calculates the total price, requests owner approval, and saves confirmed orders automatically.

## 📌 Project Overview

Traditional bakery order management often requires manually collecting customer details, checking order information, calculating prices, and confirming orders.

This project simplifies that workflow using an AI-powered agentic system.

Customers can enter their orders in natural language, and the AI extracts the required information into a structured format. Before an order is confirmed, the system pauses and requests approval from the bakery owner.

## ✨ Key Features

- **Natural Language Order Processing:** Understands customer orders written in conversational language.
- **AI-Powered Information Extraction:** Extracts customer name, cake type, quantity, pickup date, and eggless preference.
- **Structured Order Validation:** Uses Pydantic models to validate extracted order details.
- **Automatic Price Calculation:** Calculates the total based on the selected bakery item and quantity.
- **Human-in-the-Loop Approval:** Pauses the workflow and asks the bakery owner to approve or reject an order.
- **Automated Order Storage:** Saves approved orders in a CSV file.
- **Conditional Workflow Execution:** Routes orders to confirmation or rejection depending on the owner's decision.
- **Conversation Thread Management:** Uses unique thread IDs to manage individual order interactions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration |
| LangGraph | Agent workflow orchestration |
| Groq | LLM inference |
| Pydantic | Structured data extraction and validation |
| Python-dotenv | Environment variable management |
| CSV | Order storage |

## 🏗️ Agentic AI Workflow

The application follows a structured workflow with four main stages.

1. **Sales Agent:** Receives the customer message and extracts order details using the LLM.
2. **Owner Approval:** Pauses execution and requests the bakery owner's approval.
3. **Operations:** If approved, calculates confirmation details and saves the order to the CSV file.
4. **Decline:** If rejected, returns a message explaining that the order cannot be confirmed immediately.

### Workflow Architecture

```text
        Customer Message
               |
               v
        Sales / Extraction
               |
               v
       Structured Order
               |
               v
        Owner Approval
               |
          +----+----+
          |         |
        YES         NO
          |         |
          v         v
      Operations  Decline
          |         |
          v         v
      Save Order  Rejection
       to CSV     Message
          |         |
          +----+----+
               |
               v
              END
```

## 💰 Bakery Menu and Pricing

The application uses the following predefined menu prices:

| Bakery Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

The total order price is calculated using:

**Total Price = Item Price × Quantity**

## 📂 Project Structure

```text
Day7/
│
├── app.py
│   └── Main application and customer interaction
│
├── graph.py
│   └── LangGraph workflow and order processing
│
├── tools.py
│   └── Groq LLM configuration, menu and CSV storage
│
├── requirements.txt
│   └── Required Python dependencies
│
├── tests/
│   └── test.csv
│
├── data/
│   └── orders.csv (generated when approved orders are saved)
│
├── .env
│   └── Environment variables (not committed)
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/pramasridevi/24P31A42B4_DriveReady_OPC_2026.git
```

### 2. Navigate to Day7

```bash
cd 24P31A42B4_DriveReady_OPC_2026/Day7
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the Groq API Key

Create a `.env` file in the Day7 directory and add:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder with your actual Groq API key.

### 6. Run the Application

```bash
python app.py
```

## 🧪 Example Interaction

**Customer:**

```text
I'm Ravi, book 2 eggless plum cakes for 24 Dec.
```

**AI Assistant:**

The system extracts the following information:

| Field | Extracted Value |
|---|---|
| Customer Name | Ravi |
| Item | Plum Cake |
| Quantity | 2 |
| Pickup Date | 24 Dec |
| Eggless | Yes |
| Total | ₹1000 |

**Owner Approval:**

```text
OWNER, approve?
Ravi · 2 x plum cake · 24 Dec · eggless=True · Rs 1000

yes / no:
```

**If approved:**

```text
Bot: Confirmed, Ravi! 2 x plum cake
for 24 Dec, Rs 1000.
```

The order is saved in `data/orders.csv`.

**If rejected:**

```text
Bot: Sorry, we can't confirm this order
right now. The owner will contact you shortly.
```

## 📚 Key Concepts Learned

- Building AI-powered applications using LangChain.
- Creating stateful workflows with LangGraph.
- Using structured LLM outputs with Pydantic.
- Implementing Human-in-the-Loop (HITL) workflows.
- Understanding conditional edges and workflow routing.
- Managing execution using thread IDs and checkpoints.
- Integrating Groq models into Python applications.
- Persisting approved order information using CSV files.

## 🎯 Learning Outcome

This project demonstrates how an AI agent can understand natural language, extract structured information, make workflow decisions, and interact with humans before performing important actions.

It highlights the practical implementation of **Human-in-the-Loop Agentic AI systems** for real-world business automation.

---

**Day 7 | 12 Days of Agentic AI Workshop**

*Learning by Building • Exploring AI Agents • Practical Implementation*
