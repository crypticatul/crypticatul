<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <img src="./assets/hero-light.svg" width="100%" alt="Atul Singh — Founder & CEO of Cognitiev. Autonomous agents, shipped to production." />
</picture>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-iamtheatul-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iamtheatul/)
[![Cognitiev](https://img.shields.io/badge/Founder-Cognitiev.com-6C63FF?style=for-the-badge&logo=rocket&logoColor=white)](https://cognitiev.com/)
[![Followers](https://img.shields.io/github/followers/crypticatul?style=for-the-badge&logo=github&label=Followers&color=181717)](https://github.com/crypticatul?tab=followers)
![Profile Views](https://komarev.com/ghpvc/?username=crypticatul&style=for-the-badge&color=00D9FF&label=Profile+Views)

</div>

---

## 🧠 About Me

<img src="./AtulDp3_2.png" height="260px" align="right" />

I'm **Atul Singh** — **Founder & CEO of [Cognitiev](https://cognitiev.com/)** 🚀 — and a hands-on builder in the **Agentic AI** space. I've bootstrapped Cognitiev from zero to a portfolio of production AI products — lean, resourceful, and without external funding — while shipping code every single day.

My obsession: **autonomous, goal-driven AI agents** that plan, reason, use tools, collaborate, and self-correct. I design multi-agent architectures that go beyond chat — systems that *do work*: orchestrating workflows, grounding themselves in enterprise data, and operating safely with humans in the loop.

**Doctor Cognitiev**, my flagship product, delivers early diagnosis and continuous home therapy for neuro-divergent children — an agentic AI companion recognized by medical professionals.

- 🔭 Currently building: **Multi-agent orchestration platforms & agentic RAG pipelines** at Cognitiev
- 🤖 Deep in: **LangGraph, MCP, tool-calling agents, evals & agent observability**
- 👯 Open to collaborate on: **Agentic AI & GenAI applications**
- 🤔 Looking for help with: **Sales & Marketing**
- 💬 Ask me about anything — except Maths 😅
- ⚡ Fun fact: I invest most of my free time researching Defence Forums

<br clear="right"/>

---

## 🤖 Agentic AI — What I Build

| Capability | What it means in production |
|---|---|
| 🧩 **Multi-Agent Orchestration** | Planner–executor–critic topologies, supervisor graphs, agent handoffs |
| 🛠️ **Tool Use & Function Calling** | Structured outputs, MCP servers, API/tool routing, sandboxed execution |
| 📚 **Agentic RAG** | Hybrid retrieval, query decomposition, self-querying, re-ranking, citation grounding |
| 🔁 **Reflection & Self-Correction** | Critic loops, guardrails, retry policies, output validation |
| 🧪 **Evals & Observability** | Trace-level debugging, LLM-as-judge, regression suites, cost/latency budgets |
| 🧑‍⚖️ **Human-in-the-Loop** | Approval gates, escalation paths, confidence-based routing |
| 🧠 **Memory Architectures** | Episodic + semantic memory, vector stores, session state, knowledge graphs |

---

## 🚀 Flagship Products — Built & Shipped at Cognitiev

> Production systems I architect and code end-to-end — frontend, backend, and AI agent layers.

### 🎙️ Cognitiev AI Studio — Enterprise Omnichannel Agentic AI Platform

Real-time, telephony-grade conversational AI agents that handle live phone calls, IVR flows, voicemail detection, and outbound dialing — with sub-second latency.

<img src="./assets/voice-pipeline.svg" width="100%" alt="Live voice pipeline: caller audio streams through Deepgram STT into the LLM agent with MCP tools, out through Cartesia TTS — round trip under one second." />

| Layer | Stack |
|---|---|
| 🤖 **Agent Runtime** | Python · **LiveKit Agents + MCP tool servers** · OpenAI · Deepgram STT · Cartesia & Azure TTS · Silero VAD · DeepFilterNet3 server-side noise cancellation |
| ⚙️ **Backend** | Node.js · TypeScript · Express 5 · Prisma + PostgreSQL · Redis (ioredis) · LiveKit Server SDK · Twilio & SIP trunking · Stripe billing · S3/R2 storage · Prometheus metrics |
| 🎨 **Frontend** | React 19 · TypeScript · Vite · LiveKit Components · Redux Toolkit + TanStack Query · Tailwind CSS 4 · Radix UI · Framer Motion · Recharts · Socket.IO |
| 🔊 **Voice Pipeline** | Streaming STT → LLM → TTS with barge-in, browser + server noise suppression, call transcripts, sentiment analytics, RAG knowledge base |
| 📦 **Infra** | Docker · docker-compose · GitHub Actions · SIP/PSTN inbound-outbound runbooks |

### 📊 Cognitiev CRM — AI-Native Customer Relationship Platform

Full-stack CRM with an agentic AI roadmap — lead pipelines, QR-based engagement, and analytics dashboards.

<img src="./assets/crm-pipeline.svg" width="100%" alt="CRM pipeline: QR lead capture flows into AI scoring, through pipeline stages, into analytics and revenue growth." />

| Layer | Stack |
|---|---|
| 🏗️ **App** | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 |
| 🗄️ **Data** | Prisma · PostgreSQL · Zod validation · JWT auth (jose) |
| 📈 **Product** | Recharts analytics · QR code workflows · Dockerized dev environment |

### 🩺 [Doctor Cognitiev](https://doctor.cognitiev.com/) — Early Detection. Brighter Futures.

AI-powered developmental screening and voice-guided home therapy for children aged 0–6 — built on validated clinical instruments (M-CHAT-R, Vanderbilt), with Red-Amber-Green risk triage, multi-language caregiver guidance, and DPDP-compliant data governance. Recognized by medical professionals.

<img src="./assets/doctor-pathway.svg" width="100%" alt="Doctor Cognitiev care pathway: voice screening, AI analysis with M-CHAT-R and Vanderbilt, red-amber-green risk triage, personalized voice therapy at home, longitudinal progress tracking for ages 0 to 6." />

---

## 🛠️ Current Tech Stack

### 🤖 Agentic AI & Orchestration
<p>
<img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-FF6F61?style=for-the-badge&logo=langchain&logoColor=white" />
<img alt="CrewAI" src="https://img.shields.io/badge/CrewAI-FF5A50?style=for-the-badge&logo=crewai&logoColor=white" />
<img alt="AutoGen" src="https://img.shields.io/badge/AutoGen-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" />
<img alt="OpenAI Agents SDK" src="https://img.shields.io/badge/OpenAI_Agents_SDK-412991?style=for-the-badge&logo=openai&logoColor=white" />
<img alt="MCP" src="https://img.shields.io/badge/Model_Context_Protocol-000000?style=for-the-badge&logo=anthropic&logoColor=white" />
<img alt="LlamaIndex" src="https://img.shields.io/badge/LlamaIndex-121212?style=for-the-badge&logo=meta&logoColor=white" />
<img alt="n8n" src="https://img.shields.io/badge/n8n_Agents-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
</p>

### 🧠 LLMs & Model Providers
<p>
<img alt="OpenAI" src="https://img.shields.io/badge/OpenAI_GPT-412991?style=for-the-badge&logo=openai&logoColor=white" />
<img alt="Anthropic Claude" src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
<img alt="Gemini" src="https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" />
<img alt="Llama" src="https://img.shields.io/badge/Llama-0467DF?style=for-the-badge&logo=meta&logoColor=white" />
<img alt="Mistral" src="https://img.shields.io/badge/Mistral-FA520F?style=for-the-badge&logo=mistralai&logoColor=white" />
<img alt="Groq" src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white" />
<img alt="Ollama" src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
<img alt="Hugging Face" src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
</p>

### 📚 RAG, Vector Stores & Data
<p>
<img alt="Pinecone" src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white" />
<img alt="ChromaDB" src="https://img.shields.io/badge/ChromaDB-FE5F00?style=for-the-badge&logoColor=white" />
<img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logoColor=white" />
<img alt="FAISS" src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" />
<img alt="pgvector" src="https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white" />
</p>

### ⚙️ Backend & APIs
<p>
<img alt="Python" src="https://img.shields.io/badge/Python-14354C?style=for-the-badge&logo=python&logoColor=white" />
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" />
<img alt="Express" src="https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white" />
<img alt="WebSockets" src="https://img.shields.io/badge/WebSockets_%2F_SSE-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
<img alt="Celery" src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" />
</p>

### 🎨 Frontend
<p>
<img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" />
<img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
<img alt="shadcn/ui" src="https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white" />
<img alt="Framer Motion" src="https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white" />
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E" />
</p>

### 🗄️ Databases & Storage
<p>
<img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-13AA52?style=for-the-badge&logo=mongodb&logoColor=white" />
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
</p>

### ☁️ Cloud, DevOps & Observability
<p>
<img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" />
<img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
<img alt="GCP" src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" />
<img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" />
<img alt="LangSmith" src="https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img alt="Langfuse" src="https://img.shields.io/badge/Langfuse-000000?style=for-the-badge&logoColor=white" />
<img alt="Sentry" src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white" />
</p>

---

## 📊 GitHub Analytics

<div align="center">

<img src="https://raw.githubusercontent.com/Cognitiev/profile-metrics/main/metrics-overview.svg" width="95%" alt="Profile Overview — rank, repo stats, lines of code, achievements" />

<br/><br/>

<img src="https://raw.githubusercontent.com/Cognitiev/profile-metrics/main/metrics-languages.svg" width="60%" alt="Language Breakdown" />

<br/><br/>

<img src="https://streak-stats.demolab.com?user=crypticatul&theme=tokyonight&hide_border=true" alt="GitHub Streak" />

</div>

### 📈 Commit Activity & Coding Habits

<div align="center">

<img src="https://raw.githubusercontent.com/Cognitiev/profile-metrics/main/github-metrics.svg" width="95%" alt="Full Dashboard — 3D commit calendar, push activity, commit-hour heatmap, notable contributions" />

</div>

### 🐍 Contribution Snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cognitiev/profile-metrics/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Cognitiev/profile-metrics/output/github-contribution-grid-snake.svg" />
  <img src="https://raw.githubusercontent.com/Cognitiev/profile-metrics/output/github-contribution-grid-snake.svg" alt="Contribution Snake" width="95%" />
</picture>

</div>

---

<div align="center">

### 💡 *"Agents are not the future of software — they're the present. I just build them before the docs exist."*

**⭐ From [crypticatul](https://github.com/crypticatul) — building Cognitiev, one commit at a time.**

</div>
