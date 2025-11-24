<!-- baee4c3f-33ab-4f99-a276-db0b903161ae abdc425c-199f-44c7-ad12-486956a81d7e -->
# Math Tutor Chatbot (Python 3.12 + Gradio + Ollama + MCP) — Version_3

## Goals

- Math-tutor-focused chatbot with Socratic guidance, step-by-step reasoning, and LaTeX output.
- Runs locally with Ollama (no external API keys). No RAG components.
- Reliable math tool-use (SymPy) for exact computation, plus numeric fallback.
- Streaming UI, conversation memory, session export, and lightweight evals.
- Integrate a local MCP server that exposes read/search over local markdown files, with an allowlist.

## Architecture

- UI: Gradio app (`Version_3/main.py`) with chat interface: text input, controls for tone/difficulty, and LaTeX-rendered transcript.
- Backend orchestration: `Version_3/chatbot.py` manages:
- Prompt templates (system + socratic style + LaTeX formatting) and safety guidelines.
- Ollama inference via HTTP (`http://localhost:11434/api/chat`), streaming.
- Tools: SymPy evaluator; numeric evaluator; MCP client for local markdown (no RAG).
- Memory: per-session message list (short-term), optional nameable presets.
- MCP:
- Local MCP server process `Version_3/mcp_local_fs_server.py` (Python) exposing two tools: `md_read(file_path)` and `md_search(query, top_k)` within an allowlisted root (from env).
- MCP client in `Version_3/mcp_client.py` that connects to the server over stdio (spawn) and exposes async `read_markdown` and `search_markdown` to the chatbot.
- Security: allowlist root directory, deny traversal outside; file-size limits; markdown-only filter.
- Config: `.env` for knobs (model name, temperature, ctx, enable_mcp, MCP root path).

## Models (Ollama)

- Default: `qwen2.5-math:latest` or `deepseek-math:latest`.
- General alternative: `llama3.1:latest` if math models unavailable.

## Prompting (Essential Snippet)

- System prompt (math-tutor persona):
"You are a patient math tutor. Use Socratic questioning, show concise step-by-step reasoning. Prefer exact forms; render math with LaTeX. Avoid hallucinations; use the SymPy tool for exact computations when appropriate. Do not reveal chain-of-thought; provide structured steps instead."
- Tool routing instructions include: when a user asks for course notes/definitions/examples, prefer MCP read/search to retrieve local markdown snippets with citations.

## Tooling

- SymPy evaluator: safe parser for expressions; supports solve, simplify, factor, diff, integrate, limits, series, matrices.
- Numeric evaluator: `mpmath` for high-precision numerics.
- MCP client/server:
- Server tools:
- `md_read(path: string)` → returns markdown content if within root and extension in {md, markdown, mdx}.
- `md_search(query: string, top_k: int)` → fuzzy/full-text search (rapidfuzz) returning file, score, line excerpts.
- Client: spawn server with env-configured root; JSON-RPC over stdio per MCP; retry/backoff, request timeouts, and graceful degradation.

## UI/UX

- Chat stream with LaTeX (MathJax) and badges for tool usage (SymPy/MCP).
- Controls: difficulty, hints-only, enable_MCP.
- Buttons: Reset, Export conversation (.json/.md).
- Status: model name, latency, token counts (approx), MCP status.

## Files to Create/Update (Version_3)

- `Version_3/requirements.txt`: gradio, sympy, mpmath, httpx, python-dotenv, orjson, rapidfuzz, modelcontextprotocol (if available), watchdog (optional).
- `Version_3/.env.example`: MODEL_NAME, OLLAMA_BASE_URL, TEMPERATURE, MAX_TOKENS, ENABLE_MCP, MCP_ROOT, MCP_SERVER_LOG_LEVEL.
- `Version_3/chatbot.py`: Orchestration (Ollama client, prompts, memory, tool routing, MCP client hooks).
- `Version_3/mcp_client.py`: MCP client wrapper (spawn/connect, call tools, error handling).
- `Version_3/mcp_local_fs_server.py`: Simple MCP server exposing md_read/md_search within allowlist root.
- `Version_3/main.py`: Gradio Blocks app with chat, controls, streaming, and export.
- `Version_3/eval_math.py`: minimal eval harness.
- `Version_3/README.md`: run instructions (Ollama pull, start MCP server, launch UI), MCP security notes.
- `Dockerfile` (optional): app-only; MCP server runs in same container or sidecar.

## Key Implementation Notes (Concise)

- Ollama streaming: HTTP chunked; append tokens to stream.
- Math formatting: ensure `$... and `$...$` for LaTeX; concise steps.
- Tool routing: detect expressions; prefer SymPy; use MCP when referencing local notes/definitions/exercises.
- MCP server security: enforce `MCP_ROOT`, block symlinks out of root, max file size, markdown-only, rate limits.
- Graceful degradation: if MCP unavailable, show non-blocking warning and continue.

## Evaluation

- `eval_math.py`: small GSM8K/ASDiv subset, numeric/canonical checks, latency report.

## Deployment

- Local: `pip install -r Version_3/requirements.txt`; `ollama pull qwen2.5-math`; start MCP server: `python Version_3/mcp_local_fs_server.py --root /path/to/notes`; start app: `python Version_3/main.py`.
- Docker (optional): run MCP server and app together; mount `MCP_ROOT` volume.

### To-dos

- [ ] Define .env variables and defaults for Ollama + app
- [ ] Update requirements with gradio, sympy, langchain, chroma, httpx, dotenv
- [ ] Implement Ollama streaming client and error handling
- [ ] Implement math-tutor system prompt and message assembly
- [ ] Add safe SymPy evaluator and numeric fallback
- [ ] Add optional RAG with ingest and retrieval
- [ ] Build Gradio Blocks app with chat, LaTeX, controls, export
- [ ] Create minimal math eval harness and sample set
- [ ] Write README with setup, run, RAG, and eval instructions
- [ ] Optional Dockerfile and compose notes