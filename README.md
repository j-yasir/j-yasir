# Yasir Jalal

### AI Engineer

Agentic AI · Multi-agent systems · AI systems architecture · Automation and integrations

I architect and build AI systems end to end: the runtimes they execute on, the multi-agent systems that plan and reason inside them, and the automations that connect them to real business tools.

Karachi, Pakistan · **[yasirjalal.com](https://www.yasirjalal.com/?utm_source=github)** · [LinkedIn](https://linkedin.com/in/yasir-jalal) · [yasir11.work@gmail.com](mailto:yasir11.work@gmail.com)

## About

I'm an AI Engineer at **Codet.ai**, an AI-native platform where multi-agent systems help founders build and grow a business. I've owned core platform architecture, led a 5–7 engineer team across workflow execution and node infrastructure, and now work with the core research team on knowledge, reasoning and memory for agents. Most of this work lives in private company repositories, so this page describes it rather than linking to it.

## What I build

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/system-map-dark.svg">
  <img alt="How it fits together. Multi-agent systems: a plain-language business requirement goes to a workflow generation agent inside an agent harness. The agent decomposes intent, retrieves knowledge, finds or generates nodes, resolves dependencies and wires data and control flow, drawing on a knowledge graph with an ontology and on memory and context, and emits workflow JSON. AI systems architecture: a compiler turns the JSON into a state machine, triggers and REST API calls start runs, and the executor handles branching, loops, parallel steps and subflows, saves each step to a checkpoint store and resumes after failure, runs AI-generated code in a sandbox, and sits on a security layer. Automation and integrations: the executor calls a node library that makes API calls to business APIs, AI models and databases, for use cases such as go-to-market automations, business processes and chatbots." src="assets/system-map-light.svg" width="100%">
</picture></p>

<sub>How it fits together: agents design a workflow, the runtime executes it durably, and nodes connect it to business systems.</sub>

### 1. AI systems architecture

Designing production AI infrastructure and implementing it end to end.

- **Workflow runtime (n8n-style).** Architected and built from the data model and workflow representation through compilation, execution, state management and APIs. Declarative JSON workflows compile into LangGraph state machines.
- **Execution engine.** Triggers, conditional routing, loops, parallel execution, batching, nested workflows, checkpointing, failure recovery and Saga-based compensation.
- **Node infrastructure.** A reusable node library covering third-party integrations, AI models, databases, data processing and control flow, designed so agents can discover nodes and compose them into workflows.
- **API layer.** Any workflow can be published as an authenticated REST API with authorization, credential binding, request/response mapping and error handling.
- **Security.** Sandboxed execution of AI-generated Python and TypeScript (nsjail, V8 isolates), a multi-tenant resource model with role-based access across users, organizations and projects, and centralized credential management.
- **Next-generation runtime.** Now building a new runtime in TypeScript on V8 isolates and Kubernetes, independent of LangGraph.

### 2. Multi-agent systems

Agents that plan, reason and act, and the harnesses that keep them reliable.

- **Workflow generation system.** Agents that turn a plain-language business requirement into a complete, runnable workflow: intent decomposition, knowledge-graph retrieval, node discovery and generation, dependency resolution, and automatic data and control-flow wiring.
- **Planning agents.** Strategy and planning agents that turn business ideas into structured specifications.
- **Agent harnesses.** Tool calling, orchestration, state and memory, structured outputs, and durable multi-step execution with checkpoints, retries, schema validation and human-approval gates.
- **Reasoning and ontology.** With the core research team, building CHHG (Causal Hierarchical HyperGraph): an ontology-driven knowledge graph with Graph RAG over PostgreSQL and pgvector, semantic and logical reasoning, and policy enforcement.
- **Memory and context.** Dynamic context and prompt compilation, and memory that learns from prior activity so that later decisions improve.

### 3. AI automation and integrations

Connecting AI to the business tools that teams already use.

- **Go-to-market automations.** Lead generation, email marketing, creative posts, UGC-style video ads, Meta and Google Ads, and automated posting, all running as workflows on the runtime above.
- **Business process automations.** Multi-step workflows that combine triggers, AI steps, data processing and error handling to replace repetitive manual work.
- **Chatbots and assistants.** Conversational assistants grounded in business knowledge through retrieval-augmented generation (RAG).
- **API integrations.** Integration nodes for third-party business APIs, including credential handling, testing, and fixing them when they break.
- **Generative media.** Pipelines that produce images, video, voice-over and lip-synced video for marketing content.

## Featured project

### [Adgen Agentic](https://github.com/j-yasir/adgen-agentic)

An autonomous multi-agent marketing team for small businesses. A business researcher agent learns the brand from its website, then Researcher, Strategist, Producer and Auditor agents, each built from its own sub-agents and tools, turn a one-line brief into on-brand image ads and marketing emails made from the business's real logo and product photos. A human approves at three checkpoints, and every step is checkpointed, so a failed run resumes exactly where it stopped.

<p><a href="https://github.com/j-yasir/adgen-agentic"><img alt="Adgen Agentic before and after: a FlowerWala logo and an ordinary phone photo of a white-rose bouquet become three finished, branded ads generated by the agents." src="assets/adgen-before-after.jpg" width="100%"></a></p>

*Python · LangGraph · FastAPI · PostgreSQL · pgvector · Next.js*

## Other projects

- **[Social Brain](https://github.com/j-yasir/SocialBrain)**: a RAG-based social content generator, with GPT-4 grounded in retrieved context, LangGraph agent workflows and DALL·E 3 images. Final-year project.

## Skills

| Area | Skills |
|---|---|
| Agentic AI | LangGraph, LangChain, multi-agent systems, agent harnesses, tool calling, planning, agent memory, structured outputs, Claude Code |
| Knowledge and reasoning | Knowledge graphs, ontology design, Graph RAG, RAG, embeddings, vector search, context engineering, prompt engineering |
| Workflow and automation | Workflow runtimes and compilers, durable execution, checkpointing, Saga patterns, n8n, triggers, API integrations |
| Backend | Python, TypeScript, FastAPI, REST APIs, PostgreSQL, pgvector, YugabyteDB, Redis, Celery, SQLAlchemy, Pydantic |
| LLMs | OpenAI, Anthropic Claude, Google Gemini, Vertex AI, Groq, Ollama |
| Generative media | DALL·E 3, Flux, Seedream, Nano Banana, Veo, Google text-to-speech, lip-sync |
| Cloud and infrastructure | Google Cloud (Vertex AI, Cloud Storage, Filestore, Secret Manager), Docker, Kubernetes, CI/CD, observability |
| Security | RBAC, JWT, tenant isolation, credential management, sandboxed execution (nsjail, V8 isolates) |

## Experience

**Codet.ai**, Karachi

- **AI Engineer** · May 2025 – present
- **AI R&D Intern** · Apr 2025 – May 2025. Researched 50+ AI UGC ad platforms and prototyped a multimodal ad-generation pipeline on Google Vertex AI (LLMs, text-to-speech, image and video generation, lip-sync), orchestrated with LangGraph.

## Education

**BS Computer Science** · Institute of Business Administration (IBA), Karachi · 2021 – 2025

---

<sub>Portfolio with live demos: [yasirjalal.com](https://www.yasirjalal.com/?utm_source=github) · Reach me on [LinkedIn](https://linkedin.com/in/yasir-jalal) or by [email](mailto:yasir11.work@gmail.com).</sub>
