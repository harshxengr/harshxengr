# Hi, I'm Harsh Saini 👋

**Backend & Applied AI Engineer** | CS graduate (2026) | Roorkee, India

I build LLM-powered applications in Python, focusing on retrieval pipelines, structured information extraction, REST APIs, vector search and containerized deployments.

I care about measuring AI quality, grounding outputs in source evidence, handling uncertainty reliably, and writing code that is easy to test and deploy.

I'm looking for an **Backend / Applied AI / GenAI Engineer** role (remote, or on-site in tier 1 Indian cities).

---

## Featured Projects

### [ResumeMatch AI](https://github.com/harshxengr/ResumeMatch-AI) | Evidence-Grounded Resume Analysis & Skill-Gap Assessment

An explainable AI system that compares resumes against job requirements, verifies supporting evidence, and identifies skill gaps without relying on LLM-generated scores.

**Live demo:** [resumematch-ai-kt0v.onrender.com](https://resumematch-ai-kt0v.onrender.com/) | [API Docs](https://resumematch-ai-kt0v.onrender.com/docs)

- Built a schema-constrained LLM extraction pipeline using Groq and Pydantic to extract job requirements, skills, experience and supporting evidence from PDF and DOCX documents.
- Implemented hybrid skill matching using exact matches, normalized aliases, curated skill relationships and contextual classification to distinguish demonstrated, claimed, learning-stage and negated skills.
- Separated LLM extraction from deterministic scoring, with source-evidence validation, alternative skill requirements and scope-aware experience assessment.
- Developed asynchronous batch processing with bounded concurrency, request deadlines, partial failure handling, and inference latency and token usage logging.
- Added unit, API integration and regression tests covering document validation, structured outputs, scoring and concurrency.
- Containerized with Docker and deployed on Render with a public sample demo and token-protected live inference.
- **Stack:** Python, FastAPI, Pydantic, Groq API, asyncio, pypdf, python-docx, pytest, Docker.

### [Nirdesh AI](https://github.com/harshxengr/Nirdesh) | RAG over RBI Regulations, with Measured Accuracy

Ask a question in plain English and get an answer with the document and page it came from. If the documents don't contain the answer, it says so instead of guessing.

**Live demo:** [nirdesh-ai.onrender.com](https://nirdesh-ai.onrender.com/)

- End-to-end retrieval pipeline: PDF download and parsing, 200-word chunking, local embeddings (`bge-small-en-v1.5`), and exact cosine search with PostgreSQL + pgvector.
- FastAPI service that answers only from the top 5 retrieved passages and returns page-level citations.
- Evaluation harness on a 61-question test set: **90% retrieval hit@5, 82% answer correctness (LLM-judged), and 100% refusal on unanswerable questions.**
- Ran controlled experiments on chunk size and retrieval depth, and rejected a change that improved retrieval but lowered answer quality.
- Packaged with Docker and deployed on Render, with hosted PostgreSQL on Neon.
- **Stack:** Python, FastAPI, PostgreSQL, pgvector, fastembed, Groq API, Docker.

*Both applications are hosted on Render's free tier and may experience cold starts after inactivity.*

---

## Tech Stack

| Area | Technologies |
| --- | --- |
| **Language** | Python |
| **Applied AI** | RAG, embeddings, structured LLM outputs, prompt engineering, hybrid skill matching, AI evaluations |
| **LLM & Retrieval** | Groq API, fastembed, pgvector |
| **Backend** | FastAPI, REST APIs, Pydantic, asyncio |
| **Databases** | PostgreSQL, pgvector, Redis |
| **Testing & Quality** | pytest, Ruff, unit testing, integration testing |
| **DevOps & Tools** | Docker, GitHub Actions, uv, Git, Postman, Linux |

---

## Connect

- LinkedIn: [linkedin.com/in/harshxengr](https://www.linkedin.com/in/harshxengr/)
- X: [@harshxengr](https://x.com/harshxengr)
- Email: [singhharshsaini7@gmail.com](mailto:singhharshsaini7@gmail.com)
