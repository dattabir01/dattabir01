> Senior AI architect — fourteen years building production systems in regulated industries. Currently leading an 18-person GenAI pod across BFSI, healthcare, and insurance engagements.

The work I care about sits at the seam between LLMs and the production constraints they tend to ignore — cross-tenant isolation, predictable spend, deterministic guardrails, auditable behavior. The repos below are personal reference implementations of those patterns; the engagements that put them through real users live inside customer environments under NDA.

### Selected work

- **[regulatory-document-navigator](https://github.com/dattabir01/regulatory-document-navigator)** — Agentic compliance assistant on Vertex AI: corpus chat, gap analysis, audit-ready draft generation. The "ask a question, get something you can defend" use case for regulated industries.

- **[invoice-ocr-engine](https://github.com/dattabir01/invoice-ocr-engine)** — Async REST service that turns invoice images into structured, queryable records. FastAPI + async SQLAlchemy/Postgres. Built around the observation that OCR stops being useful the moment the output isn't queryable.

- **[autonomous-b2b-presales-rfp-engine](https://github.com/dattabir01/autonomous-b2b-presales-rfp-engine)** — Multi-agent decomposition where parallel specialist agents earn their keep: Technical (Agentic RAG) and Financial/Compliance lanes run concurrently and synthesize. The opposite of `single-planner-agent` on purpose — different problem class.

- **[VideoRAG-Phase-1](https://github.com/dattabir01/VideoRAG-Phase-1)** — RAG pipeline on GCP: Cloud Functions, Vertex AI Search, Gemini, FastAPI.

### Currently

Interested in customer-embedded delivery — forward-deployed work where the highest-leverage skill is debugging in a terminal next to the people who actually use the system.

### A note on what isn't here

Most of my production work — multi-tenant agent platforms in healthcare and BFSI, fine-tuned LLMs for medical coding (+25% ICD-10 accuracy), an enterprise RAG claims-validation system on AWS — lives inside customer environments under NDA and won't appear in this profile. The public repos demonstrate the *patterns*; the engagements demonstrate the experience.

---

Kolkata, India · [linkedin.com/in/dattab01](https://linkedin.com/in/dattab01) · abir.datta.aiarchitect@gmail.com
