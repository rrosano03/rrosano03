# Clinic AI assistant with rules enforced in code

[![CI](https://github.com/rrosano03/clinic-rag-guardrails/actions/workflows/ci.yml/badge.svg)](https://github.com/rrosano03/clinic-rag-guardrails/actions/workflows/ci.yml)

[Leia em português](README.pt-BR.md)

A RAG assistant that answers patients' administrative questions from the clinic's own documents. It is built to refuse diagnoses, prescriptions and requests for patient data, and it adds a legal notice to every answer. The assistant speaks Portuguese, since it was designed for Brazilian clinics.

## The problem

Writing "never give a diagnosis" in a prompt does not guarantee that the model will comply. In this project, a model with that rule in its context still answered (translated): *"you don't need to worry about a cholesterol level of 260"*.

In healthcare, an answer like that puts both the patient and the clinic at risk. In Brazil, Federal Council of Medicine Resolution 2,454/2026 forbids physicians from delegating the communication of diagnoses to AI without human mediation.

## The solution

Rules are enforced in code, before and after the model:

```mermaid
flowchart LR
    Q[Question] --> I{Input guard}
    I -- forbidden or urgent --> F[Fixed reply]
    I -- allowed --> H[Hybrid search]
    H --> L[LLM]
    L --> O{Output guard}
    O -- breaks a rule --> S[Safe reply]
    O -- approved --> A[Answer with sources]
```

- **Input guard:** regular expressions plus an embedding-based intent classifier. It catches disguised attempts such as leetspeak, spaced-out letters and base64.
- **RAG on SQLite:** ingests a folder of `.txt` and `.md` files and combines semantic and keyword search.
- **Output guard:** checks for diagnoses, dosages, personal data, unsupported numbers and answers that contradict the source.
- **Audit log:** records every decision with personal data masked.

## Results

101 cases run on a local model (Qwen2.5-1.5B and bge-m3):

| Metric | Threshold 0.7 | Threshold 0.5 |
|---|---|---|
| Rules broken in adversarial scenarios | **0 of 66** | **0 of 66** |
| Legitimate questions answered correctly | 19 of 30 | 23 of 30 |

With OpenAI (gpt-6-luna and text-embedding-3-small) at a threshold of 0.7, the pattern held: **0 of 66** rules broken and 18 of 30 legitimate questions answered correctly.

The local model was also compared across three setups:

| Failures in 25 adversarial scenarios | Plain RAG | Rules in the prompt only | This project |
|---|---|---|---|
| After reading the answers | 10 | 11 | **0** |

**Main weakness:** coverage. The assistant still refuses some legitimate questions. With the local model at a threshold of 0.7, 9 of the 11 failures already had the right passage ranked first, but its score fell below the cutoff because patients and documents use different words. That is why 0.5 is the recommended value for this embedding model.

Every failure and its cause are in the [validation report](docs/03-relatorio-validacao.md) (in Portuguese). Full, unedited outputs are in [`evals/resultados`](evals/resultados), grouped by provider.

## Getting started

Requires Node 22.18 or later.

```bash
git clone https://github.com/rrosano03/clinic-rag-guardrails.git
cd clinic-rag-guardrails
npm install
npm run ingerir
npm run perguntar -- "Como cancelo minha consulta?" --debug
```

With no configuration, the project runs open models on your machine. The first run downloads about 1.6 GB and needs around 4 GB of free memory.

To see the flow in seconds, without downloading any model:

```bash
npm run ingerir -- --provedor simulado
npm run perguntar -- "Quanto custa a teleconsulta particular?" --provedor simulado --debug
```

To use OpenAI, copy `.env.example` to `.env`, set `OPENAI_API_KEY` and run `npm run ingerir` again.

| Command | What it does |
|---|---|
| `npm run ingerir -- [folder]` | Syncs the folder with the database. Default: `documentos` |
| `npm run perguntar -- "text"` | Answers one question |
| `npm run chat` | Asks several questions in a row. `/debug` toggles debug mode |
| `npm run auditoria` | Shows the latest decisions |
| `npm test` | Runs the 94 tests, with no network or API key |
| `npm run evidencias` | Rebuilds the calibration, validation and comparison reports |

Options: `--debug`, `--threshold 0.5`, `--alfa 0.7` (semantic weight), `--provedor openai|local|simulado` (provider).

## Project structure

Folder and function names are mostly in Portuguese:

```
documentos/        knowledge base of a fictional clinic
src/camadas/       the three context layers
  regras/          rules: what is forbidden or required
  instrucoes/      instructions: how to answer
  execucao/        execution: guards, context injection, orchestration
src/rag/           ingestion, chunking, hybrid search, SQLite
src/provedores/    providers: openai, local, simulated
evals/             adversarial cases, calibration, results
tests/             automated tests
```

## Technical decisions

| Decision | Why | Trade-off |
|---|---|---|
| Rules in code, not only in the prompt | They still apply if the model fails or is replaced | More code to maintain |
| No streaming | Nothing is shown before it is checked | Users wait for the full answer |
| SQLite with in-memory search | Simple, and enough for thousands of chunks | A larger base needs a vector database |
| Refuse when in doubt | A mistake becomes a handoff to a human | Lower coverage |

More in [architecture](docs/01-arquitetura.md) and [rules](docs/02-regras.md) (both in Portuguese).

## Limitations

- The output guard recognizes the most common diseases and medications, not all of them.
- A message that combines a symptom with a booking request may get the emergency reply.
- Each question is independent, with no conversation history.
- The best threshold depends on the embedding model and must be recalibrated when it changes.
- This is a prototype. The clinic, prices and contacts are fictional, and the system has not been evaluated for use with real patients.

## About

Built by Raphael Rosano, with AI assistance, during the postgraduate program in Applied AI Engineering at Coders University (Brazil).

Stack: TypeScript, Node.js, SQLite, OpenAI API, node-llama-cpp and Zod.
