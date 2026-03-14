# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

A Python/Jupyter Notebook repository for learning and demonstrating Anthropic Claude API integration. All notebooks are educational and self-contained.

## Environment Setup

```bash
pip install jupyter anthropic python-dotenv
pip install pandas numpy seaborn matplotlib  # for visualization notebooks
```

Store your API key in `Claude_Demo_API_Practice/.env`:
```
ANTHROPIC_API_KEY=your_key_here
```

## Running Notebooks

```bash
jupyter notebook                                        # launch in browser
jupyter notebook Claude_Demo_API_Practice/<folder>/<notebook>.ipynb
```

Cells must be executed sequentially — each notebook sets up its own client in the first cell.

## Folder Structure

All notebooks live under `Claude_Demo_API_Practice/`, organized by topic:

```
Claude_Demo_API_Practice/
├── Python_Notebook_Demo.ipynb        # Intro: basic Claude API usage
├── Prompting/
│   ├── 001_prompting.ipynb           # Prompt engineering exercises
│   └── 002_prompting_completed.ipynb # Completed reference solutions
├── Evaluation/
│   ├── 001_prompt_evals_complete.ipynb       # Full eval pipeline
│   ├── 001_prompt_evals_grader.ipynb         # Grader logic (Claude-as-judge)
│   ├── Python_Prompt_Evaluation_notebook.ipynb  # Visual evaluation framework
│   ├── dataset.json                  # Sample evaluation dataset
│   ├── output.json / output.html     # Eval results
│   └── report.md                     # Eval report
├── Tools/
│   ├── 001_tools.ipynb               # Tool/function calling basics
│   ├── 001_tools_007.ipynb           # Extended tool usage patterns
│   ├── Multiple_tools.ipynb          # Orchestrating multiple tools
│   ├── 003_tool_streaming_completed.ipynb  # Streaming with tools
│   └── 005_text_editor_tool.ipynb    # Text editor tool demo
├── RAG_Search/
│   ├── 001_chunking.ipynb            # Document chunking strategies
│   ├── 002_embeddings.ipynb          # Embedding generation
│   ├── 003_vectordb.ipynb            # Vector database integration
│   ├── 004_bm25.ipynb                # BM25 keyword search
│   ├── 005_hybrid.ipynb              # Hybrid search (dense + sparse)
│   ├── 006_reranking.ipynb           # Reranking results
│   ├── 007_contextual.ipynb          # Contextual retrieval
│   └── 006_web_search_complete.ipynb # Web search integration
└── Claude_Features/
    ├── 001_thinking.ipynb            # Extended thinking / reasoning
    ├── 001_thinking_complete.ipynb
    ├── 002_images.ipynb              # Image input
    ├── 003_imagesread.ipynb          # Reading/analyzing images
    ├── 002_citations_complete.ipynb  # Citations feature
    ├── 003_caching.ipynb             # Prompt caching
    ├── 005_code_execution.ipynb      # Code execution tool
    ├── 006_pdf_read.ipynb            # PDF document reading
    ├── images/                       # Sample images for demos
    ├── earth.pdf                     # Sample PDF for demos
    └── streaming.csv                 # Sample data for streaming demo
```

## Standard Patterns

### Client initialization (first cell of every notebook)
```python
from dotenv import load_dotenv
from anthropic import Anthropic

load_dotenv()
client = Anthropic()
model = "claude-haiku-4-5"  # or "claude-sonnet-4-6" for harder tasks
```

### Chat helper
```python
def chat(messages, system=None, temperature=1.0, stop_sequences=[], tools=None):
    params = {"model": model, "max_tokens": 1000, "messages": messages,
              "temperature": temperature, "stop_sequences": stop_sequences}
    if tools: params["tools"] = tools
    if system: params["system"] = system
    return client.messages.create(**params).content[0].text
```

### Prefilled response (structured JSON output)
```python
add_assistant_message(messages, "```json")
text = chat(messages, stop_sequences=["```"])
return json.loads(text)
```

### Tool schema
```python
{"name": "tool_name", "description": "...", "input_schema": {"type": "object", "properties": {...}, "required": [...]}}
```

## Models

| Model | Use |
|-------|-----|
| `claude-haiku-4-5` | Default — faster and cheaper |
| `claude-sonnet-4-6` | Higher capability tasks |
