# cobia-ai-executive-assistant

# 🧠 Cobia – AI Executive Assistant  
*Built via vibe coding during the Duke AI Hackathon*

---

## 🚀 Overview
Cobia gives everyday professionals the power of an executive assistant.  
Our MVP demonstrates **real LLM reasoning and multi-agent orchestration**, not static mocks.

This project uses **OpenAI GPT models** to power dynamic, reasoning-driven agents that coordinate tasks like scheduling, prioritization, and drafting — just like a real executive assistant.

---

## 🏗️ System Architecture

### 🔹 Layer 1: C-Suite (Agents)
A collection of LLM-powered agents that perform specialized executive tasks:
- **Orchestrator** – Routes tasks between agents and combines results.
- **Conversational Agent** – Handles user dialogue and intent recognition.
- **Scheduler Agent** – Proposes meeting times based on requests.
- **Prioritizer Agent** – Scores and flags urgent communications.
- **Drafting Agent** – Writes professional, context-aware emails.
- **Memory Agent** – Stores tone, preferences, and recurring patterns.

### 🔹 Layer 2: Mission Control (Dashboard)
Displays live agent outputs:
- Urgent Tasks  
- Unified Schedule  
- Email Drafts  

---

## 🧩 How It Works

1. **Conversational Agent** – Interprets a user prompt or incoming email and classifies intent  
   *(e.g., “schedule_meeting”, “draft_reply”, “prioritize_email”)*

2. **Orchestrator** – Uses LLM reasoning to plan a sequence of agent calls  
   *(e.g., Prioritizer → Scheduler → Drafting → Memory)*

3. **Specialist Agents** – Each agent executes using real LLM logic or lightweight functions:
   - `Prioritizer` scores urgency.
   - `Scheduler` proposes available times.
   - `Drafting` generates natural email text.
   - `Memory` adjusts tone and signature.

4. **Mission Control Output** – The Orchestrator merges all agent results into structured JSON that powers your Figma dashboard.

---

### 🧠 Example Flow
