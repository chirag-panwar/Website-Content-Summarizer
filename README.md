# LangGraph Website Content Summarizer Agent

Simple pipeline that fetches a URL, extracts main text, splits into chunks and summarizes using an LLM.

## Quick start

1. Create a virtualenv and install requirements:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Option A: Use OpenAI
- Set `OPENAI_API_KEY` environment variable.

2. Option B: Use local HuggingFace summarization (slower, requires model download)

3. Run the app

```bash
uvicorn src.main:app --reload
```

4. POST to `/summarize` with JSON `{ "url": "https://example.com/article" }`
