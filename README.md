# Open-Source RAG Pipeline

**Ask questions about any PDF, fully locally: open-source embeddings, FAISS vector search and a local LLM. No paid API, no external service.**

A modular Retrieval-Augmented Generation (RAG) pipeline where each stage (chunking, embedding, retrieval, generation) is isolated, testable and runnable on its own. It can be used from the command line, through a FastAPI server or in a Streamlit web UI.

It is also a template for production-grade Python: reproducible environments with `uv`, automation with `nox`, Ruff and mypy checks, 80% test-coverage gate and CI on every pull request.

---

## Architecture

```mermaid
flowchart LR
    subgraph Ingestion["Ingestion (offline)"]
        A[📄 PDF] -->|pdfplumber<br/>500-word chunks, 10% overlap| B[Chunks JSON]
        B -->|Sentence Transformers<br/>bge-small-en-v1.5| C[(FAISS index)]
    end

    subgraph Query["Query (online)"]
        Q[❓ Question] -->|same embedding model| E[Query vector]
        E -->|cosine similarity<br/>top-3| C
        C --> F[Retrieved passages]
        F --> G[Prompt with context]
        Q --> G
        G -->|Phi-3-mini, local| H[✅ Answer]
    end

    subgraph Interfaces
        I1[CLI]
        I2[FastAPI]
        I3[Streamlit UI]
    end

    Interfaces -.-> Q
```

| Stage | What it does | Tooling |
|---|---|---|
| **Chunking** | Extracts text page by page and splits it into overlapping word chunks, keeping page metadata | `pdfplumber` |
| **Embedding** | Encodes chunks into L2-normalized vectors and stores them in a FAISS index on disk | `sentence-transformers` (`BAAI/bge-small-en-v1.5`), `faiss-cpu` |
| **Retrieval** | Embeds the question with the same model and returns the top-3 most similar chunks | FAISS `IndexFlatIP` (cosine similarity) |
| **Generation** | Builds a prompt from the retrieved context and generates the answer locally | `transformers` (`microsoft/Phi-3-mini-4k-instruct`) |

---

## Quick start

**Prerequisites:** [uv](https://docs.astral.sh/uv/getting-started/installation/) and [nox](https://nox.thea.codes/). Python 3.12 is installed by uv automatically.

```bash
# 1. Install the tools (once)
curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool install "nox[uv]"

# 2. Clone and set up the environment
git clone https://github.com/leonardonery626/open_source_RAG.git
cd open_source_RAG
nox -s dev
```

Then pick how you want to use it:

### Option A: web UI (easiest)

```bash
nox -s ui
```

Open `http://localhost:8501`, upload a PDF, ask a question. The app shows the retrieved passages (with page number and similarity score) and the generated answer.

### Option B: command line

```bash
# Put exactly one PDF in src/supporting_files/
mkdir -p src/supporting_files && cp /path/to/your.pdf src/supporting_files/

nox -s etl_pipeline   # chunk the PDF + build the FAISS index

uv run python -m src.pipeline.retrieval  --prompt "your question"   # top-3 passages
uv run python -m src.pipeline.generation --prompt "your question"   # full RAG answer
```

### Option C: REST API

```bash
nox -s web_server     # serves on http://127.0.0.1:8011
```

| Endpoint | Body | Returns |
|---|---|---|
| `POST /rag/retrieval` | `{"prompt": "..."}` | Ranked list of retrieved chunks |
| `POST /rag/generate` | `{"prompt": "..."}` | `{"generated_answer": "..."}` |

> **First run:** the Phi-3 model (~7 GB) is downloaded on the first generation call, so expect a slow start. A GPU is used automatically if available; CPU works but is slower.

---

## Design choices

- **Everything local.** Embeddings, vector search and generation run on your machine: no API key, no cost per query, no data leaving the laptop.
- **One stage, one artifact.** Each stage writes a file (`generated_chunks.json`, `index.faiss`) consumed by the next. Any stage can be rerun or inspected on its own.
- **Logic separated from entry points.** Core logic lives in reusable builder classes (`src/func/`). The CLI, API and UI are thin layers on top, so all three share the same code.
- **Exact cosine search.** Vectors are L2-normalized, so FAISS inner product equals cosine similarity. Brute-force search is exact and fast enough for single documents.
- **Testable UI.** The Streamlit orchestration (`src/local_ui/pipeline.py`) has no Streamlit imports, so it is unit-tested like the rest.

---

## Development workflow

All tasks run through `nox`, each in an isolated environment:

| Command | Purpose |
|---|---|
| `nox -s dev` | Create / sync the project environment (run first) |
| `nox -s etl_pipeline` | Chunk the PDF and build the FAISS index |
| `nox -s ui` | Start the Streamlit UI |
| `nox -s web_server` | Start the FastAPI server |
| `nox -s format` | Check formatting and import order (Ruff) |
| `nox -s lint` | Lint with Ruff, with JUnit/HTML reports |
| `nox -s typing` | Static type checking (mypy) |
| `nox -s test` | pytest with coverage (fails under 80%) |
| `nox -s lock` | Upgrade `uv.lock` |

`format`, `lint`, `typing` and `test` run in GitHub Actions on every pull request ([`ci.yml`](.github/workflows/ci.yml)).

---

## Project structure

```
src/
├── func/            # Core logic: chunking, embedding, retrieval, generation builders
├── pipeline/        # CLI entry points wiring the builders together
├── local_server/    # FastAPI app (/rag/retrieval, /rag/generate)
├── local_ui/        # Streamlit app + UI-free orchestration
├── tools/           # File helpers (locates the PDF / JSON / FAISS files)
├── supporting_files/  # Your PDF and generated artifacts (create it, not versioned)
└── tests/unit/      # pytest suite covering every module
noxfile.py           # Automation sessions
pyproject.toml       # Dependencies, entry points, tool config
```

**Note:** the pipeline works on one document at a time. `src/supporting_files/` must hold exactly one PDF; uploading a new PDF in the UI replaces the previous one and its index.

---

## Roadmap

- [ ] Configurable `top_k`, chunk size and models from the CLI
- [ ] Multi-document support with metadata filtering
- [ ] Retrieval and answer-quality evaluation on a test question set
- [ ] Tracing and token / latency metrics per query
