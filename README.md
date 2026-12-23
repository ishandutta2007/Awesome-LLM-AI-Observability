![Awesome LLM & AI Observability](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-AI-Observability/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-LLM-AI-Observability?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome LLM & AI Observability

## 🚀 Top LLM & AI Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on LLM Tracing, Token & Cost Analytics, OpenTelemetry GenAI Instrumentation, Prompt Versioning & Hallucination Monitoring*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM & AI Observability**. These systems capture, trace, and analyze production large language model calls, RAG retrieval pipelines, and multi-step autonomous agent trajectories—tracking prompt/completion pairs, Time-To-First-Token (TTFT), token usage and dollar spend, hallucination/drift scores, prompt regressions, and OpenTelemetry GenAI semantic conventions.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The LLM and AI observability sector is estimated at **$2.7B–$3.4B in 2026** (growing at ~30–36% CAGR) as enterprises transition generative AI and multi-agent systems into production. The market exhibits a **hybrid structure**: it remains **highly fragmented at the innovation edge** with specialized open-source and developer-first tools, while **rapidly concentrating at the enterprise layer** through APM incumbents (Datadog, Dynatrace, Cisco/Splunk) and major M&A (e.g., ClickHouse acquiring Langfuse, Dynatrace acquiring Arize AI, and Cisco acquiring Galileo).

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Valuation / Revenue) | Starting Paid Tier | Free Tier Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog AI Integrations Monitoring (LLM Observability)](https://datadoghq.com)** | Full-stack AI observability platform offering end-to-end LLM chain tracing, token/cost tracking, hallucination/toxicity detection, and GPU infrastructure correlation. | ~$73B–$79B market cap (~$4.2B+ TTM revenue) | $160/month (Pro, annual; ~$200/mo monthly) for 100,000 LLM spans/mo | 40,000 LLM spans/month, 15-day retention (plus 14-day platform free trial) |
| **[LangSmith (LangChain)](https://langchain.com)** | Unified LLM debugging, tracing, and evaluation platform supporting real-time agent trajectory inspection, online evaluators, human annotation queues, and monitoring alerts. | $3B valuation (Series C; ~$14M–$16M ARR est.) | $39/user/month (Plus) | 5,000 base traces/month, 1 user seat, 14-day retention |
| **[Arize Phoenix Cloud (Arize AX)](https://arize.com)** | Enterprise AI observability and evaluation platform built on OpenTelemetry providing trace root-cause analysis, embedding drift visualization, and LLM-as-a-Judge experiments. | $915M acquisition by Dynatrace (~$25M–$45M ARR est.) | $50/month (Pro) | 25,000 trace spans/month, 1 GB ingestion/month, 15-day retention, 10 Signal issues/month |
| **[Braintrust](https://braintrust.dev)** | End-to-end AI evaluation, logging, and prompt playground platform unifying production trace monitoring with CI/CD regression scoring and dataset curation. | $800M valuation (Series B) | $249/month (Pro) for 5 GB processed data & 50,000 scores/mo | 1 GB processed data/month (~1M spans), 10,000 scores/month, 14-day retention |
| **[Galileo](https://rungalileo.io)** | GenAI observability and evaluation platform utilizing Luna evaluation models for real-time hallucination scoring, RAG context attribution, and guardrail alerting. | $100M–$250M est. valuation ($68M raised; acquired by Cisco) | $100/month (Pro, annual; ~$150/mo monthly) | 5,000 traces/month, unlimited users |
| **[WhyLabs](https://whylabs.ai)** | AI observability and security platform powered by `whylogs` monitoring LLM drift, prompt injections, PII leakage, and data quality across production pipelines. | ~$40M est. valuation ($14M raised; ~$2M–$10M ARR est.; acquired by Apple) | $125/month (Expert/Pro) | 1 model/project, daily/weekly monitoring (free forever) |
| **[Langfuse Cloud](https://langfuse.com)** | Managed cloud hosting for the open-source Langfuse platform delivering nested LLM trace trees, prompt version management, evaluation pipelines, and SOC 2 / GDPR compliance. | Acquired by ClickHouse ($4.5M raised prior) | $29/month (Core) for 100,000 units/mo | 50,000 billable units/month, 30-day retention, 2 users |
| **[Helicone](https://helicone.ai)** | Open-core AI gateway and LLM observability platform offering one-line proxy logging, semantic caching, rate limiting, prompt versioning, and per-user cost tracking. | ~$1M ARR est. ($1.5M–$2M+ raised, YC-backed) | $79/month (Pro) | 10,000 requests/month, 1 GB storage, 1 seat, 7-day retention |
| **[AgentOps](https://agentops.ai)** | Dedicated AI agent observability and replay platform capturing multi-agent tool calls, recursive loops, session costs, and failure diagnostics. | $2.6M pre-seed raised | $40/month (Pro) | 5,000 tracked events/month |
| **[Keywords AI](https://keywordsai.co)** | Unified LLM gateway and observability suite providing real-time request logs, latency/cost analytics, prompt management, and multi-model routing. | ~$500K seed raised (YC-backed) | $199/month (Team, annual; $249/mo monthly) | 100,000 logs/month, 1,000 scores, unlimited seats |



## Open-Source GitHub Projects



- **[Langfuse (`langfuse/langfuse`)](https://github.com)**  

  MIT-licensed open-source LLM engineering and observability platform featuring nested agent/RAG trace visualization, prompt management, dataset runs, and automated eval scoring.



- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com)**  

  Open-source AI observability and evaluation platform built on OpenTelemetry enabling self-hosted trace inspection, RAG relevance scoring, and embedding cluster analysis.



- **[OpenLLMetry (`traceloop/openllmetry`)](https://github.com)**  

  Apache-2.0 set of OpenTelemetry extensions automatically instrumenting 40+ LLM providers, vector databases (Pinecone, Qdrant, Milvus, Chroma), and agent frameworks.



- **[OpenInference (`Arize-ai/openinference`)](https://github.com)**  

  Apache-2.0 OpenTelemetry instrumentation suite and semantic conventions standardizing trace spans across LangChain, LlamaIndex, DSPy, CrewAI, AutoGen, and Bedrock.



- **[Comet Opik (`comet-ml/opik`)](https://github.com)**  

  Apache-2.0 open-source LLM evaluation and observability platform supporting high-volume trace logging, prompt playgrounds, and automated hallucination judges.



- **[Helicone Open Source (`Helicone/helicone`)](https://github.com)**  

  Apache-2.0 self-hostable LLM observability and proxy platform built on ClickHouse and PostgreSQL for request logging, latency tracking, caching, and cost analytics.



- **[Lunary (`lunary-ai/lunary`)](https://github.com)**  

  Apache-2.0 open-source LLMOps and observability toolkit providing real-time agent tracing, user feedback tracking, prompt templates, and PII masking.



- **[Agenta (`Agenta-AI/agenta`)](https://github.com)**  

  MIT-licensed open-source LLMOps platform combining production trace observability, collaborative prompt playgrounds, human annotation, and automated evaluations.



- **[TruLens (`truera/trulens`)](https://github.com)**  

  MIT-licensed open-source observability and evaluation toolkit tracking RAG Triad metrics (context relevance, groundedness, answer relevance) and agent trajectories.



- **[TensorZero (`tensorzero/tensorzero`)](https://github.com)**  

  Apache-2.0 open-source Rust LLM gateway and observability stack logging inferences, metrics, and human feedback into ClickHouse to drive automated prompt and model optimization.



- **[OpenObserve (`openobserve/openobserve`)](https://github.com)**  

  Apache-2.0 high-performance observability backend with native LLM/GenAI OTLP ingestion, token/cost dashboards, and low-cost Parquet/S3 storage.



- **[SigNoz (`SigNoz/signoz`)](https://github.com)**  

  OpenTelemetry-native APM and observability suite backed by ClickHouse visualizing OpenLLMetry/OpenInference LLM spans alongside backend microservice traces.



- **[LangWatch (`langwatch/langwatch`)](https://github.com)**  

  Open-source LLM Ops and observability platform featuring real-time DSPy optimization, guardrail alerts, user analytics, and OpenTelemetry trace ingestion.



- **[WhyLogs (`whylabs/whylogs`)](https://github.com)**  

  Apache-2.0 lightweight statistical profiling library for monitoring LLM prompt/response drift, toxicity, and data quality without exporting raw PII payloads.



- **[Evidently AI (`evidentlyai/evidently`)](https://github.com)**  

  Apache-2.0 open-source ML and LLM observability framework providing automated test suites and dashboards for text drift, hallucination metrics, and regression checks.



- **[ai-panel (`ai-dashboad/ai-panel`)](https://github.com/ai-dashboad/ai-panel)**  

  MIT-licensed self-hosted AI API gateway in Go (Kratos) and React, with OpenAI and Anthropic compatibility and cross-protocol conversion, multi-upstream key pools with automatic failover, RPM/TPM rate limits, and prepaid usage billing.



- **[LiteLLM Proxy (`BerriAI/litellm`)](https://github.com)**  

  MIT-licensed unified LLM gateway tracking per-key/per-team token spend, latency, and error rates while exporting OpenTelemetry traces to Langfuse, Phoenix, and Datadog.



- **[AgentOps Open-Source SDK (`AgentOps-AI/agentops`)](https://github.com)**  

  MIT-licensed Python SDK instrumenting multi-agent frameworks (CrewAI, AutoGen, LangGraph, OpenAI Agents) to capture tool calls, LLM costs, and session replays.



### Additional Strong Open-Source Options



- **[MLflow Tracing (`mlflow/mlflow`)](https://github.com)** for OpenTelemetry-compatible GenAI and agent execution tracing integrated directly with MLflow experiments and model registries.

- **[Promptfoo (`promptfoo/promptfoo`)](https://github.com)** for local CLI/WebUI prompt regression testing, side-by-side model comparison, and automated red-teaming.

- **[Grafana + Tempo + Loki (`grafana/grafana`)](https://github.com)** for visualizing OpenLLMetry GenAI traces, TTFT latency histograms, and token consumption dashboards.

- **[Uptrace (`uptrace/uptrace`)](https://github.com)** for an OpenTelemetry APM and trace analytics backend ingesting OpenLLMetry LLM spans into ClickHouse.

- **[PromptLayer / Pezzo (`pezzolabs/pezzo`)](https://github.com)** for an open-source cloud-native LLMOps toolkit offering centralized prompt management, instant rollbacks, and request observability.



**Frameworks for building custom systems**: Combine **OpenLLMetry / OpenInference** (for vendor-neutral OTel instrumentation) with **Langfuse** or **Arize Phoenix** (for trace inspection, prompt versioning & evals), **LiteLLM Proxy** (for token cost governance), and **WhyLogs / Evidently AI** (for drift monitoring) for a complete, open-source LLM observability stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer
