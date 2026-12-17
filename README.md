# KnowledgeAI

**Document research with inspectable evidence and human review**

KnowledgeAI is a full-stack AI engineering project by **Hasitha Gayan**. The recorded local application indexes documents, retrieves relevant passages, and lets users inspect the source behind an answer. Agent Studio keeps drafts open for review and requires explicit approval before Markdown export.

[Verification results](docs/portfolio/verification.md) · [Architecture](#architecture) · [Developer portfolio](https://hasithagayan.github.io/)

![Agent Studio showing a synthetic Study Brief with findings, actions, open items, and a verified average of 6.0](docs/portfolio/study-brief.png)

*Recorded in the local application using fictional notes. The draft is awaiting review.*

## What the local application demonstrates

- **Document Q&A with citations.** Index text, Markdown, text-based PDFs, and DOCX files. Inspect the exact passage and document revision behind a cited answer.
- **Chat and structured answers.** Save conversations and request structured responses. Response format and factual grounding are evaluated separately.
- **Agent Studio.** Summarize documents, extract fields, compare sources, draft evidence reports, and organize study notes. Review drafts before exporting them.

## Architecture

The recorded workspace uses **Python, FastAPI, Pydantic, PostgreSQL, browser JavaScript, and Ollama**. Retrieval is scoped to the authenticated workspace. Citation inspection, deterministic calculations, and approval remain application responsibilities.

```mermaid
flowchart LR
  B[Browser] --> A[FastAPI]
  A --> P[(PostgreSQL workspace data)]
  A --> I[Document ingestion]
  I --> E[Local all-minilm embeddings]
  E --> P
  A --> R[Workspace-scoped retrieval]
  R --> P
  R --> C[Answer and source inspection]
  A --> S[Agent Studio]
  S --> Q[Local Qwen3]
  Q --> D[Draft with exact excerpts and verified calculations]
  D --> H[Human review]
  H --> X[Approved Markdown export]
```

## Verified results

| Check | Recorded result |
| --- | --- |
| Typo in a question about the Visitor procedure | **Facilities team**, with the exact PDF citation |
| Shortened Cedar Annex Revision 2 title | **11 credits**, with the exact cited passage from Revision 2 |
| Saved conversation | **6 minutes**, correctly **1 minute above** a 5-minute target |
| Formula rendering | A fixed-input browser fixture rendered a stacked MathML fraction |
| Study Brief | Local **Qwen3 0.6B** selected the three expected groups. The app preserved exact source excerpts, calculated **6.0**, and kept the draft awaiting review. |

The capped verification used **four local embedding requests and one local chat request**. Earlier engineering verification recorded **1,151 offline Python tests** and **20 Chrome fixture check groups**. The browser fixtures used simulated AI. [Method and limitations](docs/portfolio/verification.md)

## Repository and release status

This repository tracks the earlier cloud implementation. The recording documents a later local build and its bounded verification. The separate static portfolio exhibit uses recorded examples and scripted or deterministic interactions. See [local version history](docs/local-version-history.md) for earlier milestones.

The results cover selected synthetic cases. Independent AI acceptance and hosted AI qualification remain outstanding. **The production AI release gate is closed.**
