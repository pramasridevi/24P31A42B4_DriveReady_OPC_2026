# 🍰 Sweet Crumbs Home Bakery – AI Workforce

### An AI-Powered Multi-Agent System for Intelligent Bakery Operations

## 📌 Project Overview

**Sweet Crumbs Home Bakery – AI Workforce** is an AI-powered multi-agent application designed to automate and coordinate common bakery business operations.

The system uses a supervisor-based architecture to manage multiple specialized AI agents. Each agent is responsible for a specific business function, allowing customer requests to be processed through an organized workflow.

Built using **Python, LangGraph, and Groq**, the application demonstrates how AI agents can collaborate, make decisions, and handle bakery operations efficiently.

## 🎯 Objectives

- Automate customer interactions and bakery-related tasks.
- Coordinate multiple specialized AI agents through a supervisor.
- Manage order requests and owner approval workflows.
- Generate marketing content for bakery promotions.
- Handle order acceptance and rejection through defined workflows.
- Improve operational efficiency through agent collaboration.

## 🤖 AI Agents

The application uses specialized agents for different responsibilities:

| Agent | Responsibility |
|---|---|
| Sales Agent | Handles customer enquiries, product information, and sales-related requests. |
| Marketing Agent | Generates promotional content and social media posts. |
| Owner Approval Agent | Handles requests that require owner approval. |
| Operations Agent | Manages approved order-related operations. |
| Decline Agent | Handles requests that cannot be accepted or approved. |

A supervisor coordinates these agents and directs requests to the appropriate workflow.

## ⚙️ Key Features

- **Multi-Agent Architecture:** Multiple specialized agents work together to handle bakery operations.
- **Supervisor-Based Coordination:** Routes customer requests to the appropriate agent.
- **AI-Powered Responses:** Uses Groq-powered language models to process and respond to requests.
- **Structured Output:** Organizes agent responses for consistent workflow execution.
- **Order Approval Workflow:** Supports owner approval before proceeding with relevant orders.
- **Marketing Content Generation:** Creates Instagram-ready promotional content.
- **Request Handling:** Supports order acceptance, rejection, and customer enquiries.

## 🏗️ System Architecture

The application follows a supervisor-based multi-agent workflow.

```text
              Customer Request
                     |
                     v
              Supervisor Agent
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Sales      Marketing   Owner Approval
       Agent        Agent        Agent
                                  |
                         +--------+--------+
                         |                 |
                         v                 v
                    Operations          Decline
                       Agent             Agent
                         |                 |
                         v                 v
                   Order Handling    Rejection Response
```

The supervisor determines which agent should handle the request and coordinates the workflow accordingly.

## 🛠️ Technology Stack

- **Programming Language:** Python
- **Agent Framework:** LangGraph
- **LLM Integration:** Groq
- **Workflow Management:** LangGraph StateGraph
- **Environment Management:** Python Virtual Environment
- **Version Control:** Git and GitHub

## 📂 Project Structure

```text
Day8/
│
├── agents.py          # Specialized bakery AI agents
├── team.py            # Agent coordination and team workflow
├── graph.py           # Graph-based workflow implementation
├── tools.py           # Tools used by the agents
├── app.py             # Main application entry point
├── requirements.txt   # Project dependencies
├── README.md          # Project documentation
│
└── Other supporting files
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/pramasridevi/24P31A42B4_DriveReady_OPC_2026.git
```

### 2. Navigate to the Day8 Folder

```bash
cd 24P31A42B4_DriveReady_OPC_2026/Day8
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder with your actual API key. Never upload your `.env` file or API credentials to GitHub.

### 7. Run the Application

```bash
python app.py
```

## 🧪 Test Scenarios

The application is designed to demonstrate the following bakery workflows:

| Scenario | Description |
|---|---|
| Product Enquiry | A customer asks about cupcake pricing. |
| Order Approval | A customer places an order that proceeds through the approval workflow. |
| Order Rejection | An order request is rejected through the appropriate workflow. |
| Marketing Generation | The marketing agent generates an Instagram promotional post. |

These scenarios demonstrate how specialized agents collaborate to handle different business requirements.

## 📚 Key Learning Outcomes

Through this project, the following concepts were explored:

- Understanding multi-agent AI systems.
- Building workflows using LangGraph.
- Implementing supervisor-based agent coordination.
- Integrating Groq with AI applications.
- Using structured outputs in agent workflows.
- Designing business-oriented AI automation systems.
- Testing multi-agent workflows with different scenarios.

## 🔮 Future Enhancements

- Integrate a bakery product and inventory database.
- Add customer order tracking.
- Implement WhatsApp-based customer communication.
- Introduce payment gateway integration.
- Develop a web-based bakery management dashboard.
- Add analytics for sales and customer trends.



---

*Developed as part of the AI Application Building Challenge – Day 8.*
