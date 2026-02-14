# Multi-Agent Financial AI System

This project is a **multi-agent AI application** built using **phi agents** and **Groq LLaMA-3 models**.
It provides real-time financial insights and web-based information.

---

## Features
- Analyst recommendations
- Stock fundamentals
- Latest company news
- Web search with sources
- Multi-agent orchestration

---

## Tech Stack
- Python
- phi.agent
- Groq LLaMA-3
- Yahoo Finance API
- DuckDuckGo Search

---

## Agents
1. **Web Search Agent**
   - Searches live web data
   - Provides sources

2. **Financial Agent**
   - Stock price
   - Analyst recommendations
   - Fundamentals
   - Company news

3. **Multi-Agent Orchestrator**
   - Combines both agents into one response

---

##  Environment Variables
Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key_here
