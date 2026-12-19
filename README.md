# AI Powered Research Assistant for Finding Papers, Journals and Conferences

An AI assistant that helps students and researchers find relevant papers, answer questions
from those papers with page-level citations, check whether a journal is Scopus-indexed, and
discover upcoming conferences.

> **Status: in development (Week 1 of 4).** This project is being built step by step by a
> team of three as a learning project in LLMs, RAG and AI agents.

## Planned features

- [ ] **Paper search:** find and rank papers from arXiv, Semantic Scholar and OpenAlex
- [ ] **Ask your papers (RAG):** upload PDFs and get answers that cite the paper and page
- [ ] **Journal check:** see whether a journal is Scopus-indexed, with its SJR ranking
- [ ] **Upcoming conferences:** deadlines filtered by field and date
- [ ] **AI planner:** an agent that picks the right tool for each question
- [ ] **Web app:** a simple Streamlit interface
- [ ] **MCP servers:** each tool usable from any MCP-compatible AI app

## Tech stack

| Area | Tools |
|---|---|
| Language | Python 3.11+ |
| Backend API | FastAPI |
| LLM | Ollama (local) or a hosted LLM API |
| RAG | PyMuPDF, embeddings, ChromaDB |
| Agents and tools | LLM tool calling, Model Context Protocol (MCP) |
| Frontend | Streamlit |
| Testing and CI | pytest, GitHub Actions |

## Getting started

```bash
git clone https://github.com/YOUR_USERNAME/ai-research-assistant.git
cd ai-research-assistant
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Some features need free API keys. Set them as environment variables; never commit them.

| Variable | Needed for | Get it from |
|---|---|---|
| `OPENALEX_API_KEY` | Paper search, journal lookup | openalex.org (free) |
| `SEMANTIC_SCHOLAR_API_KEY` | Paper search (optional) | semanticscholar.org/product/api |
| `ELSEVIER_API_KEY` | Scopus check (needs institutional access) | dev.elsevier.com |

## Roadmap

| Week | Dates | Focus |
|---|---|---|
| 1 | 21–27 Dec 2026 | Foundations: Git, APIs, LLM calls, embeddings |
| 2 | 28 Dec – 3 Jan | Core: search agent, RAG pipeline, journal and conference data |
| 3 | 4–10 Jan | Integration: planner agent, cited answers, Streamlit app |
| 4 | 11–17 Jan | Evaluation, polish, demo |

## How we work

- No direct commits to `main`: every change goes through a branch and a reviewed pull request.
- Every new feature comes with tests.
- Run `pytest` before opening a pull request.

## Team

| Name | Role |
|---|---|
| _Member A_ | Agents lead: search agent, planner, MCP |
| _Member B_ | RAG lead: PDF parsing, embeddings, cited answers |
| _Member C_ | Data and UI lead: journal check, conferences, Streamlit app |

## License

MIT
