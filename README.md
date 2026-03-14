# Claude Anthropic API Practice

A hands-on learning repository for exploring the Anthropic Claude API through Jupyter Notebooks. Covers prompt engineering, evaluation frameworks, tool/function calling, retrieval-augmented generation (RAG), and advanced Claude features — each topic organized into its own folder for easy navigation.

---

## Prerequisites

- Python 3.8+
- An [Anthropic API key](https://console.anthropic.com/)

---

## Setup

**1. Install dependencies**

```bash
pip install jupyter anthropic python-dotenv
pip install pandas numpy seaborn matplotlib
```

**2. Configure your API key**

Create a `.env` file inside `Claude_Demo_API_Practice/`:

```
ANTHROPIC_API_KEY=your_api_key_here
```

> The `.env` file is gitignored and will never be committed.

**3. Launch Jupyter**

```bash
jupyter notebook
```

Then navigate to `Claude_Demo_API_Practice/` and open any folder to get started.

---

## Project Structure

```
Claude_Demo_API_Practice/
├── Python_Notebook_Demo.ipynb        # Start here — basic Claude API intro
│
├── Prompting/                        # Prompt engineering
│   ├── 001_prompting.ipynb
│   └── 002_prompting_completed.ipynb
│
├── Evaluation/                       # Prompt evaluation & grading
│   ├── 001_prompt_evals_complete.ipynb
│   ├── 001_prompt_evals_grader.ipynb
│   ├── Python_Prompt_Evaluation_notebook.ipynb
│   ├── dataset.json
│   └── output.json / output.html / report.md
│
├── Tools/                            # Tool/function calling
│   ├── 001_tools.ipynb
│   ├── 001_tools_007.ipynb
│   ├── Multiple_tools.ipynb
│   ├── 003_tool_streaming_completed.ipynb
│   └── 005_text_editor_tool.ipynb
│
├── RAG_Search/                       # Retrieval-Augmented Generation
│   ├── 001_chunking.ipynb
│   ├── 002_embeddings.ipynb
│   ├── 003_vectordb.ipynb
│   ├── 004_bm25.ipynb
│   ├── 005_hybrid.ipynb
│   ├── 006_reranking.ipynb
│   ├── 007_contextual.ipynb
│   └── 006_web_search_complete.ipynb
│
└── Claude_Features/                  # Advanced Claude capabilities
    ├── 001_thinking.ipynb            # Extended reasoning
    ├── 002_images.ipynb              # Image input
    ├── 003_imagesread.ipynb          # Image analysis
    ├── 002_citations_complete.ipynb  # Citations
    ├── 003_caching.ipynb             # Prompt caching
    ├── 005_code_execution.ipynb      # Code execution tool
    └── 006_pdf_read.ipynb            # PDF reading
```

---

## What Each Section Covers

### Prompting
Foundational prompt engineering techniques — structuring prompts, using system messages, controlling tone and format, and applying patterns like few-shot and chain-of-thought.

### Evaluation
Building automated evaluation pipelines using Claude as a judge. Covers grading rubrics, dataset generation, scoring logic, and visualizing results with HTML/Markdown reports.

### Tools
Function/tool calling with the Claude API. Learn how to define tool schemas, handle tool use responses, stream tool calls, and orchestrate multiple tools in a single conversation.

### RAG / Search
End-to-end retrieval pipeline — from chunking documents and generating embeddings, to storing them in a vector database, running BM25 keyword search, combining both in a hybrid search, reranking results, and contextual retrieval. Includes a web search integration notebook.

### Claude Features
Demonstrations of built-in Claude capabilities: extended thinking/reasoning, image and PDF input, citations, prompt caching, and the code execution tool.

---

## Models Used

| Model | Purpose |
|-------|---------|
| `claude-haiku-4-5` | Default for most notebooks — fast and cost-efficient |
| `claude-sonnet-4-6` | Higher capability tasks |

---

## Key Patterns

Every notebook follows the same initialization pattern:

```python
from dotenv import load_dotenv
from anthropic import Anthropic

load_dotenv()
client = Anthropic()
model = "claude-haiku-4-5"
```

Notebooks are self-contained and cells must be run sequentially from top to bottom.
