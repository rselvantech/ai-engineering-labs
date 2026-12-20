# ai-engineering-labs

Applied AI engineering labs: LLM applications, RAG, agents, MCP services, evaluation, security and deployment. ML and deep-learning foundations are covered at working level to support design decisions.

**This is not a model-training or ML-research repo.** The foundations folders target working understanding, and training internals are covered at awareness level.

## Goal

Build practical competence in AI application engineering, moving toward AI solution architecture. Every topic has a target depth level, a runnable experiment and evidence of understanding recorded in the repo.

## Structure

| Folder | Focus |
| --- | --- |
| 01-foundations | Math and ML basics (Python lives in a separate repo) |
| 02-deep-learning | Neural networks and training, at working level |
| 03-transformers-and-llms | Tokenization, attention, decoding, context |
| 04-generative-ai | Open-weight models, fine-tune-or-RAG decisions |
| 05-llm-engineering | APIs, prompting, structured output, cost |
| 06-rag-and-vector-databases | Retrieval, chunking, hybrid search, pgvector |
| 07-agentic-ai | Agent patterns, tool loops, memory, orchestration |
| 08-mcp-and-integrations | MCP servers and security |
| 09-evaluation-and-security | Evals, LLM-as-judge, prompt injection |
| 10-deployment-and-architecture | Serving, observability, design docs |

Folders are created as learning reaches them. Each topic folder holds `notes.md`, notebooks where useful, and `status.md` (target level, achieved level, evidence, hours).

## Status

Early stage. No topics are completed yet.

## Related repositories

Python, Docker, Terraform, observability, GitOps, Git, Kubernetes and Linux labs live in separate repos under `rselvantech`. Topics here cite them as prerequisites where relevant.

## Conventions

- Notes are written in my own words and name their sources.
- No secrets in the repo: `.env` files and keys are git-ignored, and `.env.example` shows required variables.
- A course badge is never counted as evidence of completion.

## License

MIT
