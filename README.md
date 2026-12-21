# 💬 AI Sales FAQ Agent (n8n)

An AI chatbot for a sales team, built with [n8n](https://n8n.io) and Google Gemini. It talks to customers, remembers the conversation, answers from the company's own documents (**RAG**), and hands the customer to a human when it doesn't know the answer.

> 🚧 Work in progress. This is project 2 of my AI automation learning path (Module 2: building AI agents).
> Project 1: [Lead Checker](https://github.com/sianor23/ai-learning-journey/tree/main/n8n-01-lead-checker)

## The fictional company
☕ **BerlinBrew Office Coffee** sells coffee machines, beans and maintenance to offices in Berlin (B2B). The agent's knowledge comes from the [sales handbook](knowledge-base/berlinbrew-sales-handbook.md). All data is invented for learning.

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

### System message: identity and honesty
- Without a system message the agent said *"I am Gemini, trained by Google"*. It had no role and no company.
- With a system message ("Brewy", the AI assistant of BerlinBrew; always say you are an AI; never invent prices; offer a human colleague), asking for the price of the premium machine gave an honest answer: *"I don't have specific pricing information… I'd be happy to connect you with a human colleague."*
- But it still added a made-up reason ("depends on your office size"). That is a small **hallucination**. When an AI has no facts, it fills the gap with plausible guesses. Next step: **RAG**, so it answers from real company documents.
