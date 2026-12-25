# Raheem Al-Ajweh

**AI Automation & Product Operations Specialist** · Computer & Information Engineering Student · Syria (Remote · GMT+3)

I turn recurring business problems into reliable, cost-controlled AI systems — owning product specifications, architecture decisions (ADRs), cost governance, and live-database verification using spec-driven, AI-assisted development workflows.

---

## Featured Projects

### [Boltane](https://raheemgh.github.io/Boltane/) *(Pre-launch MVP · Private Core)*
Arabic-first, multi-tenant AI WhatsApp customer-service platform for small businesses on **Cloudflare Python Workers**, **Supabase/PostgreSQL**, and **OpenRouter**.
- **Scale & Quality:** `11/50` planned V2 stages delivered (`~33k+` LOC Python/SQL/tests, `48` modules, `14` ADRs), `650+` unit tests, `149` live Supabase/PostgreSQL checks, and a `20+` rule convention guard.
- **Core Capabilities Built:** Durable inbound inbox with deduplication, Meta `BSUID` dual-identity merging, single-call `PL/pgSQL` usage gate & automatic monthly reset, PII phone masking, multi-model fallback, and per-turn cost ledger.
- **Public Links:** [Landing Site](https://raheemgh.github.io/Boltane/) · [Project Overview Repo](https://github.com/raheemgh/Boltane)

### [HVP (Hierarchical Verified Pipeline)](https://github.com/raheemgh/hvp) *(Open-Source R&D Archive · Concluded Dec 2026)*
Research prototype testing whether multiple cheap LLMs behind strict automated verification outperform a single model with a test-and-repair loop (`Python 3.11+`, `~7.7k` src LOC, `~8.8k` test LOC, **`839` collected tests**, `~8k` bench/tooling LOC, `10` spec docs, `56` logged change requests).
- **The Result:** Concluded after head-to-head testing showed equal accuracy at higher cost (final TypeScript SMT stress test: pyramid `100/100` at `$0.104` vs. single model + repair `100/100` at `$0.043` — **`~2.4×` cost**). Total recorded paid API spend: under `$1`.
- **Key Finding:** The biggest quality gain came not from adding models, but from fixing a prompt that silently truncated long specifications (`22% → 100%`).
- **Read:** [Experiment Log & Results](https://github.com/raheemgh/hvp/blob/main/EXPERIMENTS.md)

### [layerun](https://github.com/raheemgh/layerun) *(Open-Source Minimal Demo)*
Zero-dependency Python distillation (`463` LOC including `unittest` coverage) of the layered LLM orchestration loop explored in HVP: `route → execute → strict JSON validate → retry/fallback → metadata-only log`. Runs offline via `FakeModel` or optionally with OpenRouter.

### [Telegram AI Support Bot](https://github.com/raheemgh/telegram-ai-support-bot) *(Showcase & Video Demo)*
Automated Telegram customer-support and lead-capture bot built with **Python**, **Flask**, and **SQLite**.
- Bilingual Arabic/English responses, state-machine escalation (`active → warned → escalated → blocked`), lead detection, and owner-only admin controls.
- **Watch Demo:** [YouTube Shorts Demo](https://www.youtube.com/shorts/zDRrgDAteyc)

### Independent Research — Neural Networks Fundamentals
Self-directed implementation of forward propagation, backpropagation, and multiple loss functions from scratch in **NumPy** (no ML frameworks).

---

## Core Stack & Tools
`Python (FastAPI, Flask, httpx, NumPy, Pandas, Matplotlib)` · `PostgreSQL / Supabase (PL/pgSQL, RLS, PostgREST)` · `SQLite` · `Cloudflare Workers` · `OpenRouter API` · `Meta WhatsApp Cloud API` · `Telegram Bot API` · `pytest` · `ruff` · `mypy` · `JSON Schema` · `Git` · `Linux (WSL / Codespaces)`

---

## Contact
- **Email:** raheemajwaki@gmail.com
- **LinkedIn:** [linkedin.com/in/raheem-al-ajweh-a66251363](https://www.linkedin.com/in/raheem-al-ajweh-a66251363/)
