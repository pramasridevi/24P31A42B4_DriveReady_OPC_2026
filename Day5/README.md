# 🍰 Sweet Crumbs – AI Bakery Assistant

An AI-powered conversational bakery assistant built using **LangChain, LangGraph, Groq LLM, ChromaDB, and Google Sheets**. It helps customers explore bakery products, check prices, understand bakery policies, and place cake orders through natural language conversations.

## 🚀 Project Overview

Sweet Crumbs is an intelligent virtual assistant designed for a home bakery. It understands customer messages, retrieves relevant bakery information, answers frequently asked questions, and records confirmed orders automatically.

The assistant combines **Retrieval-Augmented Generation (RAG)** with AI agent tools and conversational memory to provide helpful and context-aware responses.

## ✨ Features

- **AI-Powered Conversations:** Understands customer messages in natural language.
- **Product Price Checking:** Provides accurate prices and calculates totals for different bakery products.
- **Bakery Timings:** Checks opening hours for each day of the week.
- **FAQ Retrieval (RAG):** Uses ChromaDB to retrieve relevant information about delivery, payments, cancellations, allergens, storage, and other bakery policies.
- **Order Management:** Collects customer details and validates orders using Pydantic.
- **Google Sheets Integration:** Automatically saves confirmed orders into a Google Sheet.
- **Conversational Memory:** Uses LangGraph's InMemorySaver to maintain conversation context for individual customers.
- **Multilingual Support:** Designed to respond in English or Telugu according to the customer's language.

## 🛠️ Tech Stack

| Technology |
