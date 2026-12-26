# LangGraph Session 3 — Streaming, ReAct Agents & Agentic RAG

A set of hands-on notebooks building agents with [LangGraph](https://langchain-ai.github.io/langgraph/),
plus a small standalone graph for LangGraph Studio. Every notebook runs on the
**OpenAI API** (`gpt-4o` for chat, `text-embedding-ada-002` via `OpenAIEmbeddings` for retrieval).

## Contents

| File | What it covers |
| --- | --- |
| [`1-streaming.ipynb`](1-streaming.ipynb) | A minimal chatbot graph with `MemorySaver` checkpointing, then streaming it three ways: `.stream()` with `stream_mode="values"` vs `"updates"`, and token-level streaming with `.astream_events(version="v2")`. |
| [`7-ReActAgents.ipynb`](7-ReActAgents.ipynb) | The ReAct loop (act → observe → repeat) with `ToolNode` and `tools_condition`. Tools: Arxiv, Wikipedia, Tavily web search, and custom `add` / `multiply` / `divide`. Second half adds conversational memory via a checkpointer. |
| [`1-AgenticRAG.ipynb`](1-AgenticRAG.ipynb) | Agentic RAG over two FAISS vector stores (LangGraph docs and LangChain docs) exposed as retriever tools. The graph grades retrieved documents for relevance and either generates an answer or rewrites the question and retries. |
| [`streaming_app.py`](streaming_app.py) | **Streamlit teaching demo** built from `1-streaming.ipynb`: runs the same graph with `.invoke()` and with `.astream_events()` side by side and measures time-to-first-word against total time, so the difference is visible rather than described. |
| [`3-Debugging/`](3-Debugging/) | `openai_agent.py` — a tool-calling graph packaged for **LangGraph Studio** / `langgraph dev`, wired up by `langgraph.json`. |

## Setup

Requires Python 3.11+ (developed on 3.13).

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install \
  langgraph langchain langchain-core langchain-community langchain-openai \
  langchain-text-splitters faiss-cpu python-dotenv \
  arxiv wikipedia tavily-python \
  jupyter ipython grandalf
```

### API keys

Copy the template and fill in your own values:

```bash
cp .env.example .env
```

| Variable | Needed for |
| --- | --- |
| `OPENAI_API_KEY` | All notebooks — chat models and embeddings. |
| `TAVILY_API_KEY` | `7-ReActAgents.ipynb` only (the web search tool). |
| `LANGCHAIN_API_KEY` | Optional — LangSmith tracing in `7-ReActAgents.ipynb` and `3-Debugging/`. |

`.env` is gitignored. Do not commit it.

## Running

**Notebooks** — open in Jupyter or VS Code and run top to bottom. Each notebook calls
`load_dotenv()` in an early cell, so `.env` must sit in this directory.

Two notes on first run:

- `1-AgenticRAG.ipynb` scrapes six documentation pages and builds FAISS indexes in memory.
  Expect it to take a minute, and expect embedding cost on your OpenAI account.
- The `display(Image(...draw_mermaid_png()))` cells render graph diagrams through a remote
  Mermaid service, so they need network access. They are illustrative only — comment them
  out if the service is unreachable.

**The Streamlit demo** —

```bash
streamlit run streaming_app.py
```

Ask it something long ("explain backpropagation in 200 words") — the gap only shows
on answers big enough to take a few seconds. Note that "Run both" makes two API calls
per question, one per side.

**The Studio agent** —

```bash
cd 3-Debugging
langgraph dev
```

`langgraph.json` loads `../.env`, so keep your `.env` in the project root rather than inside
`3-Debugging/`.

## Notes

- Stored notebook outputs for the model-calling cells were cleared when these notebooks were
  moved from Groq to OpenAI, so the recorded responses match the code that produces them.
  Re-run the cells to populate them.
- `3-Debugging/.langgraph_api/` holds local checkpoint and vector state written by
  `langgraph dev`. It is gitignored and safe to delete.
