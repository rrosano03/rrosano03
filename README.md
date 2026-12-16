# Raphael Rosano

**Software Developer | Applied AI Engineering**
Brasília, Brazil · Fluent in English · [LinkedIn](https://www.linkedin.com/in/raphael-rosano/)

I build software and LLM-based systems with a focus on reliability, structured outputs, evaluation, and automation. My approach combines deterministic business rules, model-based reasoning, and reproducible testing.

## Focus areas

- Applied AI and LLM engineering
- Prompt and context engineering
- Retrieval-augmented generation (RAG)
- LLM evaluation and reliability
- AI safety and risk management
- Software engineering and automation

## Featured projects

### [clinic-rag-guardrails](https://github.com/rrosano03/clinic-rag-guardrails)

RAG assistant for a fictional clinic, with rules enforced in code before and after the model call. It combines hybrid search on SQLite, an embedding-based intent classifier, and an output guard that checks answers against the source documents.

- 0 of 66 adversarial scenarios broke a rule, both with a small local model and with OpenAI. With the rules only in the prompt, the local model failed 11 of 25.
- Main limitation: coverage. It answered 18–19 of 30 legitimate questions at the default threshold; the report traces each failure to its cause.
- 94 offline automated tests, run in CI on Node.js 22 and 24.

`TypeScript` `Node.js` `RAG` `SQLite` `embeddings` `OpenAI API`

### [llm-context-management-engine](https://github.com/rrosano03/llm-context-management-engine)

Command-line chatbot with SQLite session persistence that compares four context strategies: full history, sliding window, token budget, and incremental summarization.

- 419 offline automated tests, run in CI on Node.js 22 and 24.
- In a small real-model evaluation (one run per combination), summarization kept 7–8 of 10 user facts vs 2 of 10 for a sliding window, at 14–36% higher calculated cost.

`TypeScript` `Node.js` `SQLite` `OpenAI API` `Zod`

### [llm-lead-qualification-system](https://github.com/rrosano03/llm-lead-qualification-system)

Three-stage prompt pipeline for B2B lead qualification. Scoring and routing run in code, and each LLM output is validated, repaired once, then replaced by a rule-based fallback if needed.

- Correct leads rose from 80.6% to 100% on a 12-case suite; a 6-case holdout revealed generalization limitations.
- Fault injection: 17/17 cases behaved as expected and exposed a real fallback bug.
- Metrics recompute offline in CI from stored agent-session outputs.

`Python` `JSON output contracts` `fault injection` `holdout evaluation`

### [fintech-ai-support-assistant](https://github.com/rrosano03/fintech-ai-support-assistant)

Command-line support assistant for a fictional fintech. Code masks sensitive data and escalates critical cases to a human before any model call. In safe mode, a structured self-critique call audits each answer before it is shown.

- 16 offline automated tests (9 mock-based integration, 7 unit), run in CI on Node.js 22 and 24.
- Historical LLM-judge evaluation: 39/42 runs passed (14 cases × 3 runs, single run date).

`TypeScript` `Node.js` `OpenAI API` `node:test`

### [enterprise-ai-capability-assessment](https://github.com/rrosano03/enterprise-ai-capability-assessment)

AI adoption assessment for a fictional e-commerce support team: where to use LLMs and where rules fit better, a manual four-model test, a cost model, a NIST AI RMF risk register and a proposed pilot architecture.

`Decision analysis` `LLM cost modeling` `NIST AI RMF`

### [ai-engineering-lab](https://github.com/rrosano03/ai-engineering-lab)

Index of my postgraduate coursework: model selection, failure-mode analysis, prompt engineering and evaluation, with offline reproductions in CI.

`Python` `pandas` `GitHub Actions`

## Tech stack

| Area | Tools |
|---|---|
| Languages | Python · TypeScript · JavaScript |
| Runtime and frameworks | Node.js · React Native |
| Data | PostgreSQL · SQLite |
| Tooling | Git · GitHub Actions |

## Education

- **Computer Science**, CEUB (in progress)
- **Postgraduate program in Applied AI Engineering**, Coders University (in progress)
