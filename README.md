# AJE-101 — AI Agents & Agentic Frameworks

> Ajentik Academy · Cohort 1 · Soloway · 10 Developers

A comprehensive curriculum for developers to learn AI agents, agentic frameworks, AI harness patterns, and AI APIs — from fundamentals to production deployment.

---

## Table of Contents

### Module 1 — Foundations of AI Agents
- [ ] 1.1 What is an AI Agent? Definitions, taxonomy, and mental models
- [ ] 1.2 Agent vs Chatbot vs Copilot — understanding the spectrum
- [ ] 1.3 LLM fundamentals for agent builders (prompting, context windows, tokens)
- [ ] 1.4 The agent loop: Perceive → Reason → Act → Observe
- [ ] 1.5 Tool use and function calling — how agents interact with the world
- [ ] 1.6 Hands-on: Build your first agent with a single tool

### Module 2 — AI APIs & Provider Landscape
- [ ] 2.1 OpenAI API — Chat Completions, Assistants, function calling
- [ ] 2.2 Anthropic API — Claude, system prompts, tool use
- [ ] 2.3 Google Gemini API — multimodal, grounding, code execution
- [ ] 2.4 Open-source models — Qwen, Llama, Mistral, DeepSeek
- [ ] 2.5 Local inference — vLLM, Ollama, llama.cpp
- [ ] 2.6 Streaming, structured output, and JSON mode
- [ ] 2.7 API cost management, rate limits, and fallback strategies
- [ ] 2.8 Hands-on: Multi-provider agent with automatic fallback

### Module 3 — Agentic Frameworks & Patterns
- [ ] 3.1 Framework landscape — LangChain, LangGraph, CrewAI, AutoGen, Semantic Kernel
- [ ] 3.2 Ajentik framework deep dive — AgentBuilder, providers, skills, hooks
- [ ] 3.3 ReAct pattern — reasoning + acting in a loop
- [ ] 3.4 Plan-and-execute — multi-step task decomposition
- [ ] 3.5 Reflection and self-correction patterns
- [ ] 3.6 Chain-of-Thought and Tree-of-Thought reasoning
- [ ] 3.7 Hands-on: Build a ReAct agent from scratch, then with Ajentik

### Module 4 — Memory & Context Management
- [ ] 4.1 Context window strategies — sliding window, summarisation, eviction
- [ ] 4.2 Short-term memory — conversation history, scratchpads
- [ ] 4.3 Long-term memory — vector stores, embeddings, RAG
- [ ] 4.4 Ajentik memory system — ContextWindow, MemoryStore, MemoryIndex, hooks
- [ ] 4.5 pgvector, Pinecone, Chroma — choosing your vector store
- [ ] 4.6 Hands-on: Agent with persistent memory and RAG retrieval

### Module 5 — Multi-Agent Orchestration
- [ ] 5.1 Why multi-agent? When one agent isn't enough
- [ ] 5.2 Orchestration patterns — Pipeline, FanOut, Supervisor, Swarm
- [ ] 5.3 Ajentik orchestration — AgentTeam, Pipeline, FanOut, Supervisor, InterAgentAdapter
- [ ] 5.4 Agent communication — message passing, shared state, handoffs
- [ ] 5.5 Concurrency control and resource management
- [ ] 5.6 Hands-on: Build a PR review swarm (specialists + supervisor)

### Module 6 — Skills, Plugins & Tool Ecosystems
- [ ] 6.1 Defining skills — `defineSkill()`, SkillBuilder, SkillDirectory
- [ ] 6.2 Plugin architecture — registry, loader, discovery, manifest validation
- [ ] 6.3 MCP (Model Context Protocol) — servers, tools, and integration patterns
- [ ] 6.4 Building MCP servers (Rack-based, Ruby, Node.js)
- [ ] 6.5 Containerised task workers — the Molfar component pattern
- [ ] 6.6 Input/output contracts, secrets, and artifacts
- [ ] 6.7 Hands-on: Build a custom skill + MCP server + containerised worker

### Module 7 — AI Harness & Workflow Automation
- [ ] 7.1 Pipeline orchestration with Argo Workflows and Kubernetes
- [ ] 7.2 Yanok Core architecture — pipelines, task templates, executions
- [ ] 7.3 Building integration components (molfar.json, Dockerfiles, I/O conventions)
- [ ] 7.4 Composite workflows — multi-step operations across services
- [ ] 7.5 Event-driven automation — triggers, schedulers, cron
- [ ] 7.6 Human-in-the-loop (HITL) patterns
- [ ] 7.7 Hands-on: End-to-end automated pipeline with AI agent + integrations

### Module 8 — Infrastructure for AI Agents
- [ ] 8.1 Multi-cloud deployment — AWS (EKS) and Azure (AKS)
- [ ] 8.2 Infrastructure as Code with Terraform
- [ ] 8.3 GitOps with ArgoCD — app-of-apps pattern
- [ ] 8.4 GPU clusters for inference — on-demand Azure GPU, vLLM serving
- [ ] 8.5 Secret management — Infisical, Kubernetes secrets
- [ ] 8.6 Monitoring — Prometheus, Grafana, Loki
- [ ] 8.7 Local inference setup — Qwen + Whisper + TTS for low-latency
- [ ] 8.8 Hands-on: Deploy an agent service to Kubernetes with GitOps

### Module 9 — Voice & Multimodal Agents
- [ ] 9.1 Speech-to-text — Whisper, Deepgram, cloud APIs
- [ ] 9.2 Text-to-speech — ElevenLabs, local TTS, XTTS
- [ ] 9.3 Conversational agents — real-time voice loops
- [ ] 9.4 Multimodal inputs — images, documents, video
- [ ] 9.5 Hands-on: Build a voice-enabled care agent (Elderwise pattern)

### Module 10 — Production & Reliability
- [ ] 10.1 Testing agents — unit, integration, contract, eval-driven
- [ ] 10.2 Error handling — FrameworkError, retry utilities, graceful degradation
- [ ] 10.3 Observability — structured logging, tracing, cost tracking
- [ ] 10.4 Security — credential encryption, OAuth2, API key rotation
- [ ] 10.5 CI/CD for agents — GitHub Actions, automated validation
- [ ] 10.6 Recursive improvement loops — self-evaluating, self-improving agents
- [ ] 10.7 Hands-on: Production-ready agent with full observability stack

### Module 11 — Real-World Applications
- [ ] 11.1 Healthcare — CGA automation, eldercare agents (Elderwise case study)
- [ ] 11.2 Clinic operations — appointment, review, and workflow automation
- [ ] 11.3 Enterprise — document processing, compliance, reporting
- [ ] 11.4 Developer tools — code review swarms, PR automation
- [ ] 11.5 Capstone project — design and deploy a production agent system

---

## Cohort Structure

| Week | Modules | Focus |
|------|---------|-------|
| 1 | 1–2 | Foundations + AI APIs |
| 2 | 3–4 | Frameworks + Memory |
| 3 | 5–6 | Multi-Agent + Skills |
| 4 | 7–8 | Harness + Infrastructure |
| 5 | 9–10 | Voice/Multimodal + Production |
| 6 | 11 | Applications + Capstone |

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Agent Framework | Ajentik (TypeScript, valibot, zod) |
| LLM Providers | OpenAI, Anthropic, Qwen, Llama, Copilot |
| Orchestration | Argo Workflows, Kubernetes |
| Platform | Yanok Core (Rails 8, Vue.js 3, PostgreSQL, pgvector) |
| Infrastructure | Terraform, ArgoCD, Azure/AWS, vLLM |
| Voice | Whisper, ElevenLabs, local TTS |
| Components | Molfar containerised workers (Node.js 22) |

## Getting Started

```bash
git clone git@github.com:yademy/aje-101.git
cd aje-101
```

Each module folder will contain:
- `README.md` — lesson content and theory
- `exercises/` — hands-on coding exercises
- `solutions/` — reference implementations
- `resources/` — links, papers, further reading

---

> **Ajentik Academy** · Built by [Ajentik AI](https://ajentik.ai) · Powered by agentic swarm
