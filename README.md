# Awesome-LLM-AI-Observability

# Top LLM & AI Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on LLM Tracing, Token & Cost Analytics, OpenTelemetry GenAI Instrumentation, Prompt Versioning & Hallucination Monitoring*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM & AI Observability**. These systems capture, trace, and analyze production large language model calls, RAG retrieval pipelines, and multi-step autonomous agent trajectories—tracking prompt/completion pairs, Time-To-First-Token (TTFT), token usage and dollar spend, hallucination/drift scores, prompt regressions, and OpenTelemetry GenAI semantic conventions.

**Examples** include Datadog AI Integrations Monitoring (LLM Observability), Langfuse, Arize Phoenix, Helicone, Braintrust, LangSmith, WhyLabs, Galileo, AgentOps, and Keywords AI (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted LLM observability suites (`Langfuse`, `Arize Phoenix`, `Comet Opik`, `Helicone`, `Lunary`, `Agenta`, `TruLens`), OpenTelemetry AI instrumentation (`OpenLLMetry`, `OpenInference`), high-scale OTLP backends (`OpenObserve`, `SigNoz`, `TensorZero`), and zero-PII data/drift profiling (`WhyLogs`, `Evidently AI`) — ideal for AI platform engineers, MLOps teams, and SREs building transparent, vendor-independent LLMOps stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog AI Integrations Monitoring (LLM Observability)](https://datadoghq.com)**  
  Full-stack AI observability platform offering end-to-end LLM chain tracing, token/cost tracking, hallucination/toxicity detection, and GPU infrastructure correlation.

- **[Langfuse Cloud](https://langfuse.com)**  
  Managed cloud hosting for the open-source Langfuse platform delivering nested LLM trace trees, prompt version management, evaluation pipelines, and SOC 2 / GDPR compliance.

- **[Arize Phoenix Cloud (Arize AX)](https://arize.com)**  
  Enterprise AI observability and evaluation platform built on OpenTelemetry providing trace root-cause analysis, embedding drift visualization, and LLM-as-a-Judge experiments.

- **[Helicone](https://helicone.ai)**  
  Open-core AI gateway and LLM observability platform offering one-line proxy logging, semantic caching, rate limiting, prompt versioning, and per-user cost tracking.

- **[Braintrust](https://braintrust.dev)**  
  End-to-end AI evaluation, logging, and prompt playground platform unifying production trace monitoring with CI/CD regression scoring and dataset curation.

- **[LangSmith (LangChain)](https://langchain.com)**  
  Unified LLM debugging, tracing, and evaluation platform supporting real-time agent trajectory inspection, online evaluators, human annotation queues, and monitoring alerts.

- **[WhyLabs](https://whylabs.ai)**  
  AI observability and security platform powered by `whylogs` monitoring LLM drift, prompt injections, PII leakage, and data quality across production pipelines.

- **[Galileo](https://rungalileo.io)**  
  GenAI observability and evaluation platform utilizing Luna evaluation models for real-time hallucination scoring, RAG context attribution, and guardrail alerting.

- **[AgentOps](https://agentops.ai)**  
  Dedicated AI agent observability and replay platform capturing multi-agent tool calls, recursive loops, session costs, and failure diagnostics.

- **[Keywords AI](https://keywordsai.co)**  
  Unified LLM gateway and observability suite providing real-time request logs, latency/cost analytics, prompt management, and multi-model routing.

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
