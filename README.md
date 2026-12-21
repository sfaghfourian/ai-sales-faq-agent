# 💬 AI Sales FAQ Agent (n8n)

An AI chatbot for a sales team, built with [n8n](https://n8n.io) and Google Gemini. It talks to customers, remembers the conversation, answers from the company's own documents (**RAG**), and hands the customer to a human when it doesn't know the answer.

> 🚧 Work in progress. This is project 2 of my AI automation learning path (Module 2: building AI agents).
> Project 1: [Lead Checker](https://github.com/sianor23/ai-learning-journey/tree/main/n8n-01-lead-checker)

## Plan
| Step | Feature | What I learn | Status |
|---|---|---|---|
| 2.1 | First agent: chat trigger + AI Agent + Gemini | Workflow vs. agent | ✅ |
| 2.2 | Memory | The agent remembers the conversation | ✅ |
| 2.3 | Tools | The agent decides on its own when to use a tool | ⬜ |
| 2.4 | **RAG** | Embeddings, vector store, answers from company documents | ⬜ |
| 2.5 | Human handoff | Escalates to a person instead of guessing | ⬜ |
| 2.6 | Evaluation + compliance | Test set, EU AI Act transparency ("I am an AI") | ⬜ |

## Workflow vs. agent
- **Workflow:** I define every step in advance. The AI is just one step.
- **Agent:** I give a goal and tools. The AI decides which tool to use, when, and in what order.
- An agent has three parts: **model** (the brain), **memory**, and **tools**.

## Log
### 2.1 + 2.2: first agent and memory
- `When chat message received` → `AI Agent` with a **Google Gemini Chat Model**
- **Without memory:** I said "My name is Soroush.", then asked "What is my name?", and the agent answered *"I don't know your name"*. Each message reaches the model on its own.
- **With `Simple Memory`** (context window = the last 5 messages): the agent answered *"Your name is Soroush."*
- Lesson: an LLM is stateless. Memory works by sending the earlier messages again with each new one. A bigger window means more context, but also more tokens and more cost.
