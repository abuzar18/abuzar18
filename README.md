# Abuzar Zulfiqar

### AI/ML Engineer | AI Agents, RAG & LLM Automation | MLOps on AWS and Azure

I build AI systems that have to work outside a demo. My work covers agent workflows, enterprise search, document automation, data platforms and the cloud infrastructure around them. I am most useful when a promising prototype needs clearer architecture, better evaluation, safer releases or lower operating cost.

[![Portfolio](https://img.shields.io/badge/Portfolio-View_live_site-17211D?logo=githubpages&logoColor=white)](https://abuzar18.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abuzar_Zulfiqar-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abuzar-zulfiqar/)
[![Upwork](https://img.shields.io/badge/Upwork-Profile-14A800?logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/abuzarz4)
[![CV](https://img.shields.io/badge/CV-PDF-1F55A6)](https://abuzar18.github.io/assets/Abuzar-Zulfiqar-CV.pdf)
[![DEV](https://img.shields.io/badge/DEV-abuzar18-0A0A0A?logo=devdotto&logoColor=white)](https://dev.to/abuzar18)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?logo=medium&logoColor=white)](https://medium.com/@abuzarzulfiqar18)
[![Hashnode](https://img.shields.io/badge/Hashnode-Blog-2962FF?logo=hashnode&logoColor=white)](https://abuzar18.hashnode.dev/)

## What I build

- **Agentic AI systems:** planning, tool use, human approval gates, deterministic outputs, and evaluation
- **Enterprise knowledge assistants:** hybrid retrieval, citations, reranking, caching, and hallucination controls
- **MLOps & LLMOps platforms:** Docker, CI/CD, observability, model/version governance, and reliable releases
- **Cloud data systems:** FastAPI services, event-driven AWS pipelines, PostgreSQL, Redis, and Azure OpenAI
- **Decision intelligence:** conversational analytics, automated reporting, and executive-ready summaries
- **AI automation & evaluation:** n8n and Python workflows, CRM and API integrations, LLM-as-judge scoring and quality checks

## Selected professional outcomes

| Outcome | Engineering focus |
|---|---|
| Reduced a high-volume workflow from **126 seconds to 4 seconds** across **1.24M records** | AWS, PostgreSQL, indexing, connection pooling |
| Lowered LLM API cost by **35%** and inference latency by **40%** | caching, routing, prompt and retrieval optimization |
| Delivered **25+ AI assistants** with approximately **99.5% availability** | production operations, monitoring, incident prevention |
| Reduced document drafting and analysis time by **60% to 70%** | agentic workflows, structured outputs, validation |

> Metrics above are sanitized outcomes from professional engagements. Client code, data, and confidential architecture are never published.

## Larger R&D systems

### [AI Workbench](https://github.com/abuzar18/ai-workbench) · [case study](https://abuzar18.github.io/projects/ai-workbench/)

A voice and text assistant for Windows that drives local AI tools. Each request goes to the cheapest path that can handle it: rules with no model call, learned skills, one agent, or a planner, parallel specialists and a reviewer for large requests. Every task runs in its own process, and small local models are made dependable with JSON-schema outputs, per-task tool filtering and an eval suite. 11 agents, MCP connectors, 382 tests.

### [Cinematic Studio](https://github.com/abuzar18/cinematic-studio) · [case study](https://abuzar18.github.io/projects/cinematic-studio/)

The orchestration layer that turns an idea into a short film on an 8 GB GPU: an LLM writer with a four-provider fallback chain, renders that resume after a crash, and face-similarity checks that traced identity drift between shots to its causes instead of re-rolling. Standard-library Python, 209 tests.

## Open-source engineering references

### [Llama Agentic RAG](https://github.com/abuzar18/llama-agentic-rag)

Self-correcting, citation-grounded RAG on local Llama models (Ollama) built with LangGraph. Every retrieved chunk is graded for relevance, vague queries are rewritten, and a groundedness check turns unsupported answers into "I don't know". Ships with an LLM-as-judge evaluation harness (including unanswerable questions), a FastAPI service, an MCP server for Claude, Docker, and CI on Python 3.11 and 3.12.

### [Production AI Systems Blueprint](https://github.com/abuzar18/production-ai-systems-blueprint)

A model-independent reference implementation for a verifiable, citation-backed AI workflow. It demonstrates layered architecture, explicit pipeline state, FastAPI contracts, health checks, Docker packaging, automated tests, and GitHub Actions CI.

### [Agentic AI Control Plane](https://github.com/abuzar18/agentic-ai-control-plane)

A safety layer for business agents with explicit workflow state, risk policies, human approval gates, idempotent execution, typed audit events, FastAPI endpoints, Docker, and CI.

### [AWS MLOps Reference Platform](https://github.com/abuzar18/aws-mlops-reference-platform)

A cloud deployment reference with release promotion gates, drift measurement, inference health checks, immutable artifacts, CloudFormation infrastructure, automated tests, and CI/CD.

## Selected systems portfolio

These are sanitized summaries of commercial and applied research work. The public repositories above show the engineering patterns without exposing client code or data.

| System | Business outcome | Architecture focus |
|---|---|---|
| **[Agentic document and insurance-appeal engine](https://abuzar18.github.io/projects/insurance-appeal-agent/)** | Reduced complex drafting and review time by **60% to 70%** | graph workflows, human review, structured contracts, DOCX/PDF generation |
| **[High-throughput AWS data pipeline](https://abuzar18.github.io/projects/serverless-matching-30x/)** | Reduced p50 processing latency from **126s to 4s** across **1.24M records** | Lambda, SQS, PostgreSQL, PgBouncer, indexing, failure recovery |
| **[AI meeting intelligence and CRM automation](https://abuzar18.github.io/projects/meeting-intelligence-automation/)** | Automated transcription, summaries, decisions, and action-item synchronization | FastAPI, Azure OpenAI, object storage, Salesforce/CRM integrations |
| **[Citation-verified enterprise knowledge assistants (25+)](https://abuzar18.github.io/projects/policy-rag-assistants/)** | Reduced inference latency by **40%** and API cost by **35%** | automated ingestion and index sync, Pinecone, prompt routing, Redis caching, Kubernetes |
| **[Conversational BI and analytics assistant (SAM BOT)](https://abuzar18.github.io/projects/text-to-sql-bi-assistant/)** | Reduced recurring manual analysis by approximately **60%** | natural-language analytics, governed SQL/CSV tools, charts, FastAPI |
| **Web-grounded executive intelligence** | Automated extraction and evidence-backed synthesis from unstructured sources | browser automation, structured extraction, orchestration, citation trails |
| **AI profile enrichment with web verification** | Profile summaries for financial-services professionals, each claim checked against the web before release | LLM-as-judge prompt tuning, claim-level verification, freshness checks |
| **LLM-as-judge chatbot evaluation (proof of concept)** | Chatbot quality measured across releases instead of spot-checked | YAML rubrics, strict judge schema, connectors for S3, a database, Salesforce and CloudWatch |
| **Azure-to-AWS migration with an Amazon Bedrock agent** | Backend moved to AWS, plus an internal-docs assistant | FastAPI, API Gateway, Lambda, S3, Bedrock knowledge base, streaming responses |
| **ETL monitoring and executive dashboard** | Unified operational data quality, pipeline health, and decision reporting | ETL validation, anomaly monitoring, KPI modeling, visualization |
| **[Marketplace repricing engine](https://abuzar18.github.io/projects/marketplace-repricing-engine/)** (own store) | Keeps a live store's listing prices competitive with second-by-second rival checks | explicit pricing rules, adaptive write spacing, concurrency-safe state, 176 tests |
| **Edge Wi-Fi human-activity recognition** | Built a non-wearable activity-recognition research prototype | PyTorch, recurrent neural networks, signal processing, Raspberry Pi |

## Core stack

`Python` · `FastAPI` · `LangGraph` · `LangChain` · `Ollama` · `MCP` · `Azure OpenAI` · `AWS` · `Docker` · `Kubernetes` · `PostgreSQL` · `Redis` · `Pydantic` · `PyTorch` · `GitHub Actions`

## How I work

1. Define the business decision and measurable success criteria.
2. Design for traceability, failure recovery, security, and cost before choosing a model.
3. Ship a thin vertical slice, evaluate it with representative cases, then scale deliberately.
4. Leave teams with maintainable code, operational visibility, and clear documentation.

## Recent writing

- [Keeping 25 RAG Assistants Current: Sync Is the Part Nobody Demos](https://abuzar18.github.io/blog/keeping-rag-indexes-current/)
- [Three Years of Shipping Production AI](https://abuzar18.github.io/blog/three-years-production-ai/)
- [Five Ways an Unreviewed AI Architecture Breaks in Production](https://abuzar18.github.io/blog/ai-architecture-review-failure-modes/)
- [Building a RAG System That Says "I Don't Know"](https://abuzar18.github.io/blog/self-correcting-rag-llama-langgraph/)
- [From 126 Seconds to 4: The Unglamorous Fix Behind a 30x Speedup](https://abuzar18.github.io/blog/126-seconds-to-4-postgres-lambda-sqs/)

The scripts behind the numbers are in [production-ai-notes](https://github.com/abuzar18/production-ai-notes). Case studies and the rest of my writing: [abuzar18.github.io](https://abuzar18.github.io/).
