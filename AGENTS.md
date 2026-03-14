# AGENTS.md

This file provides guidance for AI coding agents working in this repository.

## Repository Overview

A Python/Jupyter Notebook repository for demonstrating Anthropic Claude API integration, prompt engineering, prompt evaluation frameworks, and tool/function calling patterns. All code is educational/demonstrative.

## Project Structure

```
Claude_Anthropic_API_Practice/
└── Claude_Demo_API_Practice/
    ├── .env                                # API keys (gitignored)
    ├── Python_Notebook_Demo.ipynb          # Basic Claude API introduction
    ├── 001_prompting.ipynb                 # Prompt engineering exercises
    ├── 001_prompt_evals_complete.ipynb     # Prompt evaluation with grading
    ├── 001_tools.ipynb                     # Tool/function calling basics
    ├── 001_tools_007.ipynb                 # Extended tool usage patterns
    ├── Python_Prompt_Evaluation_notebook.ipynb  # Visual evaluation framework
    ├── dataset.json                        # Sample evaluation dataset
    └── output.json                         # Evaluation output data
```

## Build/Run Commands

### Environment Setup
```bash
pip install jupyter anthropic python-dotenv
pip install pandas numpy seaborn matplotlib  # For visualization notebooks
```

### Running Notebooks
```bash
jupyter notebook                    # Launch Jupyter in browser
jupyter notebook <notebook>.ipynb   # Open specific notebook
```

### Running Individual Cells
- Execute cells sequentially in Jupyter interface
- No formal test runner - notebooks are executed interactively
- Each notebook is self-contained with its own setup cell

## Dependencies

| Package | Purpose |
|---------|---------|
| `anthropic` | Claude API client |
| `python-dotenv` | Environment variable loading |
| `pandas`, `numpy` | Data manipulation |
| `seaborn`, `matplotlib` | Visualization |

## Code Style Guidelines

### Import Order
```python
# 1. Standard library imports
import json
import re
import ast
from datetime import datetime, timedelta
from statistics import mean
from typing import Dict, List, Any, Optional, Union

# 2. Third-party imports
from dotenv import load_dotenv
from anthropic import Anthropic
from anthropic.types import Message, ToolParam
import pandas as pd
import numpy as np
```

### Naming Conventions
- **Functions**: `snake_case` - `add_user_message`, `run_test_case`, `generate_dataset`
- **Classes**: `PascalCase` - `PromptEvaluator`, `Anthropic`
- **Variables**: `snake_case` - `model`, `client`, `test_case`
- **Constants**: `snake_case` (not UPPER_CASE in this codebase)

### Client Initialization Pattern
Always use this pattern at the start of notebooks:
```python
from dotenv import load_dotenv
from anthropic import Anthropic

load_dotenv()

client = Anthropic()
model = "claude-haiku-4-5"  # or "claude-sonnet-4-0"
```

### Message Helper Functions
Standard pattern used across all notebooks:
```python
def add_user_message(messages, text):
    user_message = {"role": "user", "content": text}
    messages.append(user_message)

def add_assistant_message(messages, text):
    assistant_message = {"role": "assistant", "content": text}
    messages.append(assistant_message)

def chat(messages, system=None, temperature=1.0, stop_sequences=[], tools=None):
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": messages,
        "temperature": temperature,
        "stop_sequences": stop_sequences,
    }
    if tools:
        params["tools"] = tools
    if system:
        params["system"] = system
    message = client.messages.create(**params)
    return message.content[0].text
```

### Type Hints
Use typing module for function signatures:
```python
from typing import Dict, List, Any, Optional, Union

def parse_cloudwatch_log(log_entry: str) -> Optional[Dict[str, str]]:
    """Parse a log entry and return extracted components."""
    ...
```

### Docstrings
Use triple-quoted docstrings with Args/Returns sections:
```python
def evaluate_prompt(self, prompt: str, expected_output: str, actual_output: str) -> Dict[str, float]:
    """
    Evaluate a single prompt based on various metrics.
    
    Args:
        prompt: The input prompt
        expected_output: Expected response
        actual_output: Actual model response
        
    Returns:
        Dictionary containing evaluation metrics
    """
```

### Error Handling
- Use `try/except` for JSON parsing and validation
- Raise `ValueError` for invalid inputs
- Use `isinstance()` for type validation
```python
def validate_json(text):
    try:
        json.loads(text.strip())
        return 10
    except json.JSONDecodeError:
        return 0

if not date_format:
    raise ValueError("date_format cannot be empty")
```

### Prefilled Response Pattern
For structured output extraction:
```python
messages = []
add_user_message(messages, prompt)
add_assistant_message(messages, "```json")
text = chat(messages, stop_sequences=["```"])
return json.loads(text)
```

### Tool Schema Definition
Define tools as dictionaries with name, description, and input_schema:
```python
tool_schema = {
    "name": "tool_name",
    "description": "Detailed description of what the tool does",
    "input_schema": {
        "type": "object",
        "properties": {
            "param1": {
                "type": "string",
                "description": "Parameter description"
            }
        },
        "required": ["param1"]
    }
}
```

For type-safe schemas, use `ToolParam`:
```python
from anthropic.types import ToolParam

schema = ToolParam({
    "name": "get_current_datetime",
    "description": "Returns current datetime",
    "input_schema": {...}
})
```

## Models

| Model | Use Case |
|-------|----------|
| `claude-haiku-4-5` | Primary model for most notebooks (faster, cheaper) |
| `claude-sonnet-4-0` | Higher capability tasks |

## Environment Configuration

- Store API key in `.env` file as `ANTHROPIC_API_KEY`
- Never commit `.env` to version control
- Load with `load_dotenv()` before creating client

## Notebook Best Practices

1. **First cell**: Always load environment and initialize client
2. **Helper functions**: Define message helpers early in notebook
3. **Markdown cells**: Use for documentation between code cells
4. **Sequential execution**: Cells depend on previous cells running first
5. **Self-contained**: Each notebook should work independently

## Common Patterns

### Evaluation Framework
```python
def run_test_case(test_case):
    """Execute prompt and grade output"""
    output = run_prompt(test_case)
    score = grade_output(test_case, output)
    return {"output": output, "test_case": test_case, "score": score}

def run_eval(dataset):
    """Run evaluation on full dataset"""
    results = [run_test_case(tc) for tc in dataset]
    average_score = mean([r["score"] for r in results])
    return results
```

### Dataset Generation
```python
def generate_dataset():
    """Use Claude to generate test cases"""
    prompt = "Generate evaluation dataset..."
    messages = []
    add_user_message(messages, prompt)
    add_assistant_message(messages, "```json")
    text = chat(messages, stop_sequences=["```"])
    return json.loads(text)
```
