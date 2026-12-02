# Yasir Jalal

### AI Engineer

AI implementation and architecture · AI agents and assistants · Business and GTM automation

I build AI that runs real business work: AI agents, automations and integrations that take work off your team, and the architecture they run on.

Karachi, Pakistan · **[yasirjalal.com](https://www.yasirjalal.com/?utm_source=github)** · [LinkedIn](https://linkedin.com/in/yasir-jalal) · [yasir11.work@gmail.com](mailto:yasir11.work@gmail.com)

## About

I'm an AI Engineer at **Codet.ai**, a platform that takes a founder's idea and builds the business end to end: research and strategy, planning, implementation, deployment and operations, then growth through go-to-market automation, all run by multi-agent systems and workflows. I architected the workflow automation engine the platform runs on and led the 5–7 engineer team that built it. I now work with the core research team on knowledge, reasoning and memory for AI agents.

Most of this work lives in private company repositories, so this page describes it rather than linking to it. My [portfolio](https://www.yasirjalal.com/?utm_source=github) has interactive models of these systems.

## What I build

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/system-map-dark.svg">
  <img alt="How it fits together. AI agents and assistants: a plain-language business requirement goes to a workflow builder agent inside an agent harness. The agent decomposes intent, retrieves knowledge, finds or generates nodes, resolves dependencies and wires data and control flow, drawing on a knowledge graph with an ontology and on memory and context, and emits workflow JSON. AI implementation and architecture: a compiler turns the JSON into a state machine, triggers and REST API calls start runs, and the executor handles branching, loops, parallel steps and subflows, saves each step to a checkpoint store and resumes after failure, runs AI-generated code in a sandbox, and sits on a security layer. Business and GTM automation: the executor calls a node library that makes API calls to business APIs, AI models and databases, for use cases such as go-to-market automations, business processes and chatbots." src="assets/system-map-light.svg" width="100%">
</picture></p>

<sub>How it fits together: agents design a workflow, the engine executes it durably, and integrations connect it to business systems.</sub>

### 1. AI implementation and architecture

How AI fits into a product or process, and the systems it runs on.

- **Workflow automation engine (n8n-style, built from scratch).** Architected and built end to end: workflow format, compiler, execution, state and APIs. JSON workflows compile into LangGraph state machines.
- **Durable execution.** Triggers, branching, loops, parallel steps and nested workflows. Every step is checkpointed, failed runs resume instead of restarting, and undo on failure reverses partial side effects.
- **Integration nodes.** A reusable library for third-party APIs, AI models, databases, data processing and control flow, designed so agents can discover nodes and compose them into workflows.
- **Workflows as APIs.** Any workflow can be published as an authenticated REST API, with credential binding, request and response mapping, and error handling.
- **Security.** AI-generated Python and TypeScript runs in sandboxes (nsjail, V8 isolates), on a multi-tenant model with role-based access and central credential management.

### 2. AI agents and assistants

Agents and multi-agent systems that plan, reason and act, with the guardrails that keep them reliable.

- **Workflow builder agent.** Describe a business process in plain language; agents plan it, find or write the nodes, check the wiring and hand over a runnable workflow.
- **Planning agents.** Research and strategy agents that turn a business idea into a structured plan: market segmentation, business model, competitor analysis.
- **Agent harnesses.** Tool calling, state and memory, structured outputs, retries, schema validation and human approval at key decisions.
- **Knowledge graph for AI agents.** With the core research team: an ontology-driven knowledge graph with Graph RAG on PostgreSQL and pgvector, giving agents grounded facts, reasoning and policy checks.
- **Memory and context.** Prompts assembled from what the agent needs now and what it learned before, so later decisions improve.
- **Chatbots and assistants.** Assistants grounded in business knowledge through retrieval (RAG).

### 3. Business and GTM automation

Sales, marketing and operations work, automated end to end with a person approving what matters.

- **Lead generation.** LinkedIn lead enrichment: each lead's profile and activity fetched in parallel and turned into an enriched profile by AI.
- **Outbound.** An outbound calling agent that plans each call from the offer, market and timing (LLM streaming, Deepgram, Telnyx), and personalised cold email (SendGrid, Smartlead).
- **Content.** Social posts for SaaS products and online stores, product videos with AI presenters, ad campaigns, and automated posting and messaging (Meta Graph API, WhatsApp Business API).
- **Business processes.** Multi-step workflows across CRMs, databases and cloud apps, connected with APIs and webhooks, with retries and error paths built in.
- **Any platform.** Hands-on in n8n and Gumloop, Make studied in depth, and my own engine. Because I built an engine myself, I design automations around how each platform actually executes: cheaper to run and less likely to fail.

## Featured project

### [Adgen Agentic](https://github.com/j-yasir/adgen-agentic)

An AI marketing content team for small businesses. Four agents (Researcher, Strategist, Producer and Auditor), each built from its own sub-agents and tools, turn a one-line brief into on-brand ads and emails made from the business's real logo and product photos. A person approves at three checkpoints, and every step is checkpointed, so a failed run resumes exactly where it stopped.

<p><a href="https://github.com/j-yasir/adgen-agentic"><img alt="Adgen Agentic before and after: a FlowerWala logo and an ordinary phone photo of a white-rose bouquet become three finished, branded ads generated by the agents." src="assets/adgen-before-after.jpg" width="100%"></a></p>

*Python · LangGraph · FastAPI · PostgreSQL · pgvector · Next.js*

## Other projects

- **[Social Brain](https://github.com/j-yasir/SocialBrain)**: a RAG-based social content generator, with GPT-4 grounded in retrieved context, LangGraph agent workflows and DALL·E 3 images. Final-year project.

## Skills

| Area | Skills |
|---|---|
| Automation platforms | n8n, Gumloop, Make (studied in depth), my own workflow engine |
| Integrations | REST APIs, webhooks, CRM, Google Workspace, email, social platforms, cloud apps |
| AI agents and assistants | LangGraph, LangChain, multi-agent systems, chatbots, tool calling, structured outputs, MCP, Claude Code |
| Prompting and evaluation | Prompt engineering, context engineering, output evaluation, guardrails, human review |
| Knowledge and reasoning | Knowledge graphs, ontologies, Graph RAG, RAG, embeddings, pgvector |
| AI models | OpenAI, Anthropic Claude, Google Gemini, Vertex AI, Groq, Ollama |
| Creative AI | DALL·E 3, Flux, Seedream, Nano Banana, Veo, text-to-speech, lip-sync |
| Code and data | Python, TypeScript, JavaScript, FastAPI, PostgreSQL, YugabyteDB, Redis, Celery, SQLAlchemy, Pydantic |
| Cloud and security | Google Cloud, Docker, Kubernetes, CI/CD, role-based access, JWT, tenant isolation, sandboxed code |

## Experience

**Codet.ai**, Karachi

- **AI Engineer** · May 2025 – present. Architected the workflow automation engine and led a 5–7 engineer team; now on the core research team for agent knowledge and memory.
- **AI R&D Intern** · Apr 2025 – May 2025. Researched 50+ AI video ad tools and prototyped a multimodal ad pipeline on Google Vertex AI (LLMs, text-to-speech, image and video generation, lip-sync), orchestrated with LangGraph.

## Education

**BS Computer Science** · Institute of Business Administration (IBA), Karachi · 2021 – 2025

---

<sub>Portfolio with live demos: [yasirjalal.com](https://www.yasirjalal.com/?utm_source=github) · Reach me on [LinkedIn](https://linkedin.com/in/yasir-jalal) or by [email](mailto:yasir11.work@gmail.com).</sub>
