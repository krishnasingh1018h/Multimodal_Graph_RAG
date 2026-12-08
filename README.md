# Learning Companion

A source-grounded study app for uploading course materials, asking cited questions, generating quizzes, and tracking topic mastery.

The project has a **FastAPI backend** and a **React + Vite frontend**. It uses LangGraph to orchestrate ingestion, tutoring, and quiz flows, Chroma for document retrieval, and a NetworkX concept graph.

## Features

- **Upload course materials:** PDF, PowerPoint (`.ppt` / `.pptx`), text, subtitles (`.srt` / `.vtt`), and images (`.jpg`, `.jpeg`, `.png`).
- **Ask the tutor:** answers from indexed material with citations, and declines questions that are not covered.
- **Generate and grade quizzes:** questions are grounded in retrieved course material; submitted answers include feedback and update mastery.
- **Track mastery:** view Bayesian Knowledge Tracing (BKT) scores by topic.
- **Choose a model provider:** OpenRouter free models are the defaults; OpenAI, Google, NVIDIA NIM, and local LM Studio are also supported.

## Run locally on Windows

<<<<<<< HEAD
Run the commands from the repository root in **two separate PowerShell terminals**. Python 3.11 is recommended for the backend.
=======
| Capability | How |
|---|---|
| 📥 Multimodal ingestion (G0) | PDF (Docling) + slides (1 slide = 1 doc) + video transcripts → `CitationUnit` chunks in Chroma |
| 💬 Grounded tutor chat (G1) | `retrieve → grade → expand → generate → verify`, inline citations, refusal gate for off-material questions |
| 📝 Adaptive quizzes (G2) | Scope-aware generation, hash dedup, sympy check for numerical, cited feedback |
| 🧠 Learner model (G3) | Custom BKT per student × topic + forgetting decay → difficulty adaptation + revision queue |
| 📊 Evaluation | 3-profile simulator (strong/avg/weak) + RAGAS (faithfulness, relevancy, precision, recall) |
| 🖥️ Serving | FastAPI (`/ingest /chat /quiz /quiz/grade /mastery /history`) + React web UI (Upload \| Tutor \| Quiz \| Dashboard \| History) |
>>>>>>> myfork/main

### 1. Install backend dependencies

<<<<<<< HEAD
If the project environment already exists:
=======
## 🏗️ Architecture

```text
G0 INGESTION (LangGraph)                  KNOWLEDGE BASE (LangChain)
 DoclingLoader (PDF/textbook)              Chroma (MiniLM-L6-v2) + keyword re-rank
 SlideLoader (1 slide = 1 doc)             + metadata [topic, difficulty, type]
 VideoLoader (transcript windows)          Concept graph (NetworkX)
  │ split (RecursiveCharacterTextSplitter) Citation payload: file + page | slide | t_start/t_end
  │ tag   (CitationUnit, LLM or heuristic)
  ▼ embed + upsert

G1 TUTOR GRAPH ──▶ G2 QUIZ GRAPH ──▶ G3 LEARNER LOOP
(checkpointed)      (verify+dedup)     (BKT + scheduler)
thread_id=student_id                   diagnostic / auto difficulty
```

**Graphs & states** (`src/graphs/`):

- `ingest_graph.py` — `IngestState{file, kind, raw_docs, units, errors}` · `load → split → tag → upsert → graph`
- `tutor_graph.py` — `TutorState{student_id, question, topic_filter, docs, context, citations, answer, verdict}` · `retrieve → grade → expand → generate → verify`
- `quiz_graph.py` — `QuizState{student_id, scope, difficulty_target, n_questions, questions, results, weak_topics}` · `scope → generate → verify` (+ `n_feedback` for grading/BKT)

**Key files:**

```text
src/config/settings.py    central Settings (models, TOP_K, paths) — secrets from .env
src/config/paths.py       UPLOAD_DIR helpers — creates the dir, sanitises filenames
src/stores/history.py     append-only per-student JSONL: chats, quizzes, grades, uploads
src/schemas/models.py     CitationUnit, QuizQuestion, TutorState/QuizState
src/chains/models.py      ONLY place that builds LLMs/embeddings (generator/verifier/embeddings)
src/chains/prompts.py     TAG / ANSWER / VERIFY / QUIZ ChatPromptTemplates
src/stores/vector.py      Chroma store + hybrid_search + keyword re-rank
src/stores/graph.py       NetworkX concept/prereq graph
src/stores/learner.py     BKT: P_INIT=0.30 LEARN=0.25 SLIP=0.10 GUESS=0.20 DECAY=0.995/day
src/eval/evaluate.py      ragas_eval() + simulate()
src/api/main.py           FastAPI thin wrappers over the graphs
src/ui/app.py             Streamlit UI
scripts/smoke.py          offline end-to-end smoke test (no keys needed)
workflow_walkthrough.ipynb  executable tour of the whole workflow
```

---

## 🚀 Quickstart

### 1. Environment

```bash
# Python 3.11 with the project env
/home/preritubuntu/miniconda3/envs/langchain_env/bin/python -m pip install -r requirements.txt
```

### 2. Configure (optional — works offline without keys)

```bash
cp .env.example .env   # if present, else create .env:
```

```env
GOOGLE_API_KEY=...        # generator (gemini-2.5-flash)
OPENAI_API_KEY=...        # verifier  (gpt-4o-mini)
NVIDIA_NIM=...            # alt verifier via NIM
GENERATOR_PROVIDER=google
VERIFIER_PROVIDER=openai
```

Without keys every LLM step falls back to offline heuristics (extractive answers, sentence-based quiz) — the full pipeline still runs.

> **No `PYTHONPATH` needed.** `src/api/main.py`, `src/ui/app.py`, and `scripts/smoke.py`
> each bootstrap `sys.path` to the project root on startup, so `streamlit run`,
> `uvicorn`, and `python scripts/smoke.py` work directly. Just run from the project root.

---

## ▶️ How to run everything

All commands assume `cd /home/preritubuntu/Multimodal_hack_proj`.
Use the project interpreter `PY=/home/preritubuntu/miniconda3/envs/langchain_env/bin/python`
(Python 3.11, has langchain/langgraph/chroma/streamlit/fastapi/jupyter).

```bash
export PY=/home/preritubuntu/miniconda3/envs/langchain_env/bin/python
cd /home/preritubuntu/Multimodal_hack_proj
```

### 0. Smoke test (fastest check — no keys needed)

Runs ingest → ask → refuse-test → quiz → feedback → BKT → simulator:

```bash
$PY scripts/smoke.py
# INGEST: {'kind': ..., 'units': N, 'errors': []}
# ASK: answer | ...   REFUSE-TEST: refuse
# QUIZ: N questions   FEEDBACK: ...   MASTERY: {...}   SIM: {...}
# SMOKE OK
```

### 1. Backend — FastAPI (port 8000)

On Windows, create a project-local Conda environment using Python 3.11
(the checked-in `.conda` folder in this workspace is an empty Python 3.14 environment):
>>>>>>> myfork/main

```powershell
.\.backend-env\python.exe -m pip install -r requirements.txt
```

<<<<<<< HEAD
Otherwise, create a virtual environment with Python 3.11 and install the requirements:
=======
Then confirm the backend at `http://localhost:8050/health` before submitting a query.
Keep this terminal running while using the UI.
>>>>>>> myfork/main

```powershell
py -3.11 -m venv .backend-env
.\.backend-env\Scripts\python.exe -m pip install --upgrade pip
.\.backend-env\Scripts\python.exe -m pip install -r requirements.txt
```

### 2. Configure a model API key

Create `.env` from the example:

```powershell
Copy-Item .env.example .env
```

Open `.env` and replace `your-openrouter-api-key` with your own key. Do not share or commit `.env`.

The defaults use the following OpenRouter models:

| Role | Model |
|---|---|
<<<<<<< HEAD
| Generator | `nvidia/nemotron-3.5-lightning:free` |
| Verifier | `cohere/north-mini-code:free` |
=======
| `POST /ingest` (one file → G0) | `curl -F "file=@data/uploads/sample.txt" http://localhost:8000/ingest` |
| `POST /ingest` (batch → G0) | `curl -F "files=@a.pdf" -F "files=@b.pptx" http://localhost:8000/ingest` |
| `POST /chat` (G1 tutor) | `curl -X POST localhost:8000/chat -H 'Content-Type: application/json' -d '{"question":"What is photosynthesis?","student_id":"demo"}'` |
| `POST /quiz` (G2 quiz) | `curl -X POST localhost:8000/quiz -H 'Content-Type: application/json' -d '{"scope":"photosynthesis","student_id":"demo","difficulty":"auto","n":3}'` |
| `GET /mastery/{student_id}` (G3) | `curl http://localhost:8000/mastery/demo` |
| `GET /history/{student_id}` | `curl http://localhost:8000/history/demo` |
| `POST /quiz/grade` | `{"student_id":"demo","scope":"attention","quiz_id":"…","questions":[…],"answers":{"<qhash>":"…"}}` |
| `DELETE /history/{student_id}` | wipes one student's saved history |

`/ingest` accepts both the singular `file` field and a repeated `files` field, and
returns a per-file summary. Files are processed independently, so one unreadable
document does not fail the batch — its error is reported in `errors`.
>>>>>>> myfork/main

Free model availability and rate limits are controlled by OpenRouter. If requests are rate-limited, wait and retry or choose another available model. The app also has offline fallbacks for several LLM steps, but model-backed answers and question generation require an available provider.

To use another supported provider, set the provider and model values in `.env`. For example:

```env
GENERATOR_PROVIDER=openai
GENERATOR_MODEL=gpt-4o-mini
VERIFIER_PROVIDER=openai
VERIFIER_MODEL=gpt-4.1-mini
OPENAI_API_KEY=your-openai-api-key
```

<<<<<<< HEAD
Supported provider names are `openrouter`, `openai`, `google`, `nim`, and `lmstudio`. LM Studio uses `LMSTUDIO_BASE_URL` and `LMSTUDIO_API_KEY`; NVIDIA NIM uses `NVIDIA_NIM_BASE_URL` and `NVIDIA_NIM_API_KEY`.
=======
### 2. Web UI — React (port 5173)

The primary interface. Run the API first, then the dev server:

```bash
# terminal 1 — backend
$PY -m uvicorn src.api.main:app --reload --port 8000

# terminal 2 — frontend
cd frontend && npm install && npm run dev
# open http://localhost:5173
```

Vite proxies `/api/*` to `http://localhost:8000`, so the browser stays same-origin in
dev. Point it elsewhere with `VITE_API_BASE_URL`. Production build: `npm run build`
→ `frontend/dist/`.

Tabs: **Upload** · **Tutor** · **Quiz** · **Dashboard** · **History**, with a student
selector in the header (LangGraph `thread_id` + BKT key) and a live API health dot.

- **Upload** — drag-and-drop, multi-file. Per-file results table; one unreadable file
  never aborts the batch. Images run Docling OCR, then a **VLM** description, then a
  filename stub.
- **Tutor** — streaming-style chat bubbles. Answers are clean prose: `p.N` citations
  are kept out of the sentence flow and the exact locations appear as a citation
  strip under each bubble. A **Full transcript** drawer shows every turn untruncated.
- **Quiz** — generate, answer, then **Verify answers** for per-question ✅/❌, the
  grading method, the expected answer when you miss, the source page, and weak
  topics. If fewer questions can be built than requested you get an explicit
  shortfall banner explaining why instead of a silently short quiz.
- **Dashboard** — BKT mastery as labelled bars (percentage scale), topic bands,
  activity counts and a recent-quiz table.
- **History** — every stored conversation and quiz attempt, with a
  *complete answers* toggle and a delete button.

### 3. Streamlit UI (port 8501) — optional

The same graphs behind a lighter UI; useful for evaluation runs and quick checks.
>>>>>>> myfork/main

### 3. Start the backend

In the first PowerShell terminal:

```powershell
.\.backend-env\python.exe -m uvicorn src.api.main:app --reload --reload-dir src --host 127.0.0.1 --port 8050
```

<<<<<<< HEAD
Check that it is ready:

- Health: <http://127.0.0.1:8050/health>
- Interactive API docs: <http://127.0.0.1:8050/docs>

### 4. Start the frontend

In a second PowerShell terminal:

```powershell
npm.cmd install
npm.cmd run dev -- --host 127.0.0.1
```

Open <http://localhost:5173/>. The frontend calls the API at `http://127.0.0.1:8050` by default. If you change the backend port, set `VITE_API_BASE_URL` before starting Vite:

```powershell
$env:VITE_API_BASE_URL = "http://127.0.0.1:8051"
npm.cmd run dev -- --host 127.0.0.1
```
=======
Same five tabs plus a **Full transcript** checkbox in Tutor Chat. Uploads are written
to `UPLOAD_DIR` (`data/uploads`), created on demand by `src/config/paths.py`.
>>>>>>> myfork/main

## Using the app

1. Upload a supported course file from the home page and wait for the indexed-unit confirmation.
2. Ask a question in the tutor section. Answers include citations to the indexed material.
3. Enter a topic in the assessment section and generate a quiz.
4. Submit answers to receive feedback and update the mastery dashboard.

The current React UI uses the fixed student ID `demo-student`. Uploaded documents, the Chroma index, and learner state are stored locally under `data/`.

## API reference

The backend is served at `http://127.0.0.1:8050` by default.

| Method | Endpoint | Purpose |
|---|---|---|
<<<<<<< HEAD
| `GET` | `/health` | Check service and storage status |
| `POST` | `/ingest` | Upload and index a document as multipart form data (`file`) |
| `POST` | `/chat` | Ask a grounded question |
| `POST` | `/quiz` | Generate quiz questions |
| `POST` | `/quiz/submit` | Grade answers and update BKT mastery |
| `GET` | `/mastery/{student_id}` | Read mastery scores for a student |
=======
| `GENERATOR_PROVIDER/MODEL` | `google / gemini-2.5-flash` | answering quiz-generation LLM |
| `VERIFIER_PROVIDER/MODEL` | `openai / gpt-4o-mini` | must differ from generator (cross-vendor check) |
| `EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` | Chroma embeddings (downloads on first run) |
| `VECTOR_BACKEND / CHROMA_DIR` | `chroma / data/chroma_db` | vector store location |
| `UPLOAD_DIR` | `data/uploads` | where Streamlit/FastAPI uploads land (auto-created) |
| `ENABLE_VLM / VISION_PROVIDER / VISION_MODEL` | `true / (generator) / (generator)` | image & diagram descriptions; blank reuses the generator model. The loaded model must be multimodal — a text-only model silently falls back to the filename stub |
| `TOP_K / CHUNK_SIZE / OVERLAP` | `6 / 900 / 135` | retrieval + chunking |
| `CHECKPOINT_DB / BKT_DB / QUESTION_BANK` | `data/checkpoints/...` | chat memory / mastery / dedup bank |
>>>>>>> myfork/main

Example chat request:

```powershell
$body = @{ question = "What does this chapter say about the topic?"; student_id = "demo" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8050/chat" -ContentType "application/json" -Body $body
```

<<<<<<< HEAD
Example quiz request:
=======
| Symptom | Fix |
|---|---|
| `ModuleNotFoundError: src` | run from project root, or `sys.path.insert(0, ROOT)` (notebook does this) |
| Wrong python (3.14 system) | always use `$PY` = `langchain_env/bin/python` (3.11) |
| First-run embedding download slow | `MiniLM-L6-v2` pulls once, then cached; offline fallback still works |
| Chroma locked / stale | stop other processes, or wipe `data/chroma_db/` to re-ingest fresh |
| `FileNotFoundError: data/uploads/...` | fixed — `src/config/paths.py` creates `UPLOAD_DIR` on demand; check `UPLOAD_DIR` isn't pointing somewhere unwritable |
| `ValueError: Expected metadata value to be a str/int/... got dict` | Docling nested metadata; `ingest_graph._clean_meta` strips it — re-ingest if you edited the loader |
| RAGAS returns `skipped` | expected offline — `pip install ragas datasets`, add keys + `eval/data/testset.jsonl` |
| Streamlit reuses mastery | change `student_id` in sidebar; mastery lives in `data/checkpoints/bkt.json` |
| Image ingested but reads `Image: x.png (no description available)` | no multimodal model loaded — set `VISION_MODEL` to a vision-capable model, or enable Docling OCR for that file |
| `no such table: collections` | corrupt Chroma file (interrupted run). `src/stores/vector.py` rebuilds it automatically on the next call; to force it, `rm -rf data/chroma_db` |
| React shows "API unreachable" | uvicorn isn't running on :8000, or `VITE_API_BASE_URL` points elsewhere |
| Progress bar shows `0%` for a mastered topic | fixed — the bar is 0–100 scaled; `ProgressColumn`'s `format` is printf on the raw value |
| Mastery splits across near-identical topics | fixed — topic keys are normalised (`"attention,"` and `"attention"` merge); existing keys migrate on load |
| Quiz returns fewer than requested | the corpus genuinely lacks enough distinct quiz-worthy sentences; ingest more material (the graph tops up automatically otherwise) |
| Off-topic question is answered instead of refused | the keyword gate still finds generic overlap (`won`, `world`) in your material; lower `GRADE_THRESHOLD` in `.env` to be stricter |
>>>>>>> myfork/main

```powershell
$body = @{ scope = "photosynthesis"; student_id = "demo"; difficulty = "auto"; n = 3 } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8050/quiz" -ContentType "application/json" -Body $body
```

See `/docs` for request and response schemas, including quiz submission.

## Development checks

Run the backend smoke test:

```powershell
.\.backend-env\python.exe scripts\smoke.py
```

Build and type-check the frontend:

```powershell
npm.cmd run build
```

## Project layout

```text
src/
  api/main.py                 FastAPI routes
  chains/models.py            Chat and embedding model factories
  chains/prompts.py           Tutor, verifier, quiz, and tagging prompts
  components/book/            React upload, tutor, quiz, and mastery views
  config/settings.py          Environment-backed configuration
  graphs/                     Ingestion, tutor, and quiz LangGraphs
  lib/api.ts                  Frontend API client
  stores/                     Chroma, NetworkX, and learner persistence
  ui/app.py                   Optional Streamlit interface
scripts/smoke.py              Backend pipeline smoke test
```

## Troubleshooting

- **Port 8050 is busy:** choose an unused backend port and set `VITE_API_BASE_URL` to the same port before launching Vite.
- **The frontend loads but API calls fail:** make sure FastAPI is running, check `/health`, and verify `VITE_API_BASE_URL` if you changed ports.
- **OpenRouter returns 401:** create an active OpenRouter key and set `OPENROUTER_API_KEY` in `.env`.
- **OpenRouter returns 429:** the free model is rate-limited or temporarily unavailable. Retry later or configure another supported provider/model.
- **First startup is slow:** the local embedding and reranking models may need to download before they can be used.
- **A topic filter returns no sources:** try a broader topic or leave the optional filter empty; indexed metadata may not match an exact phrase.
- **Never commit secrets or local data:** `.env` is ignored by Git. Keep API keys, uploaded documents, and local database files private.
