# Story Bank — Master STAR+R Stories

This file accumulates your best interview stories over time. Each evaluation (Block F) adds new stories here. Instead of memorizing 100 answers, maintain 5-10 deep stories that you can bend to answer almost any behavioral question.

## How it works

1. Every time `/career-ops oferta` generates Block F (Interview Plan), new STAR+R stories get appended here
2. Before your next interview, review this file — your stories are already organized by theme
3. The "Big Three" questions can be answered with stories from this bank:
   - "Tell me about yourself" → combine 2-3 stories into a narrative
   - "Tell me about your most impactful project" → pick your highest-impact story
   - "Tell me about a conflict you resolved" → find a story with a Reflection

## Stories

<!-- Stories will be added here as you evaluate offers -->
<!-- Format:
### [Theme] Story Title
**Source:** Report #NNN — Company — Role
**S (Situation):** ...
**T (Task):** ...
**A (Action):** ...
**R (Result):** ...
**Reflection:** What I learned / what I'd do differently
**Best for questions about:** [list of question types this story answers]
-->

### [Data Infrastructure] Snowflake Financial Analytics Pipeline
**Source:** Report #001 — Hootsuite — Co-op/Intern Data Engineering
**S:** RBC needed analytics reporting for millions of transactional records; no data warehouse integration existed.
**T:** Integrate Snowflake into the data stack and enable downstream BI reporting.
**A:** Designed the Snowflake integration, wrote pipeline logic, coordinated requirements with data analysts.
**R:** Reporting pipeline shipped; downstream teams could query financial data at scale.
**Reflection:** Would add data quality validation earlier — it was retrofitted after the fact, which created rework.
**Best for questions about:** data pipeline experience, working with large datasets, cross-team collaboration

### [Data Integrity] Liquibase Schema Migrations
**Source:** Report #001 — Hootsuite — Co-op/Intern Data Engineering
**S:** Production DB schema at RBC needed continuous evolution across active banking services without downtime risk.
**T:** Maintain safe, reversible schema migrations across dev and production.
**A:** Wrote Liquibase changelogs, staged rollouts, tested rollback procedures before each deployment.
**R:** Zero production rollback incidents during tenure; team adopted the migration pattern going forward.
**Reflection:** Rollback-first thinking should be built into every schema change from day one, not added later.
**Best for questions about:** data integrity, risk management, production reliability, attention to detail

### [Performance] Redis High-Frequency Read Optimization
**Source:** Report #001 — Hootsuite — Co-op/Intern Data Engineering
**S:** Latency on key endpoints at RBC was degrading internal tool performance under load.
**T:** Optimize read paths for high-frequency banking queries without changing the data model.
**A:** Integrated Redis caching layer in front of PostgreSQL for hot query paths; measured before/after.
**R:** Latency reduced on key endpoints; the pattern was replicated to other services by the team.
**Reflection:** Should have measured baseline latency first — the before/after case was harder to quantify without it.
**Best for questions about:** performance optimization, caching, database design, impact measurement

### [CI/CD / Collaboration] Cross-Team Release Pipeline
**Source:** Report #001 — Hootsuite — Co-op/Intern Data Engineering
**S:** Platform team and app teams at RBC had misaligned release processes — deployments were manual and inconsistent.
**T:** Build CI/CD that worked for both Python and Node.js services across teams.
**A:** Designed GitHub Actions workflows, coordinated with dev teams on triggers and approval gates.
**R:** Deployment cycle accelerated; manual overhead cut significantly; teams adopted a unified release pattern.
**Reflection:** Would have involved more stakeholders earlier — rework on workflow configs came from late feedback.
**Best for questions about:** cross-team collaboration, process improvement, communication, DevOps

### [GenAI / LLMOps] RAG Pipeline for Enterprise AI Agents
**Source:** Report #002 — Amdocs — Software Engineer Intern (GenAI / Log Mining)
**S:** Enterprise clients at AlwaysWorks AI needed AI agents that could accurately answer analytics queries against their internal knowledge bases.
**T:** Build a production RAG pipeline from data ingestion through to LLM reasoning.
**A:** Designed chunking strategy, embedding pipeline, vector DB indexing, and retrieval + LLM reasoning layer using OpenAI APIs and FastAPI microservices.
**R:** Production RAG system serving multiple enterprise client organizations with measurably improved query accuracy.
**Reflection:** Retrieval quality is 80% a data problem — garbage chunking means garbage answers. Would spend more time on data prep and retrieval evaluation up front.
**Best for questions about:** GenAI engineering, RAG, LLM systems, production AI, data pipeline design

### [Observability / Log Analysis] New Relic Monitoring at RBC
**Source:** Report #002 — Amdocs — Software Engineer Intern (GenAI / Log Mining)
**S:** RBC's deployment pipeline had no visibility into production performance regressions after releases.
**T:** Integrate observability tooling that catches issues before they reach end users.
**A:** Added New Relic into the CI/CD pipeline; configured alerts on key performance and error signals.
**R:** Performance regressions caught at pipeline stage before hitting production; team had real-time log visibility.
**Reflection:** Observability is most valuable when built in early — retrofitting monitoring after the fact is expensive and creates blind spots.
**Best for questions about:** log analysis, observability, monitoring, production reliability, DevOps

### [NLP / Unstructured Data] Voice AI Intent Classification
**Source:** Report #002 — Amdocs — Software Engineer Intern (GenAI / Log Mining)
**S:** Zoom AI agent at AlwaysWorks needed to classify user intent from real-time transcribed speech — noisy, unstructured data with low latency tolerance.
**T:** Build an NLP classification layer that could route intents from unstructured audio transcriptions in under a second.
**A:** Designed LLM-based intent routing using the transcribed audio stream; engineered prompts for reliable classification on ambiguous inputs.
**R:** Sub-second intent classification enabling live task execution during Zoom meetings; system deployed to production.
**Reflection:** Unstructured data (speech) is harder than logs — noisy, ambiguous, context-dependent. This built strong intuition for working with messy real-world inputs.
**Best for questions about:** NLP, unstructured data, LLM engineering, real-time systems, feature engineering

### [Fast Learning] Real-Time Audio Streaming Pipeline — First Time
**Source:** Report #056 — EQ Bank — Applied AI Experimentation Intern (added during interview prep)
**S:** AlwaysWorks AI needed a Zoom AI agent that could listen to live meetings and respond in under a second. No one on the team had built a real-time audio pipeline before.
**T:** Design and ship a WebSocket-based voice pipeline — audio capture, streaming STT, LLM intent routing, TTS synthesis — in time for a client demo.
**A:** Started with the Zoom SDK docs and WebSocket streaming patterns, which I'd never used in production. Mapped the full data flow on paper first, then built in stages: audio capture → STT stream → LLM prompt → TTS output. Identified the biggest latency risk (STT buffering) early and solved it by switching to a streaming STT API instead of a batched one. Delivered a working prototype within days.
**R:** Voice AI agent shipped to production; sub-second end-to-end latency achieved in live Zoom meetings with real enterprise clients.
**Reflection:** The fastest way to learn something new under pressure is to map the whole system before touching code — it surfaces the hardest problem early, before you're deep in implementation.
**Best for questions about:** learning quickly, working under pressure, ambiguity, fast iteration, real-time systems
