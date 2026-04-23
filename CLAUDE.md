# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MerchAI is an AI-powered merchandising agent that analyzes retail product data (views, sales, inventory) and generates actionable decisions (PROMOTE, DISCOUNT, BUNDLE). See `MerchAI_PRD.md` for full requirements.

## Tech Stack

- **Backend:** FastAPI (Python)
- **Frontend:** React + Tailwind CSS
- **AI:** Groq API (llama3-70b or mixtral models)
- **Data:** Static JSON dataset (MVP)

## Architecture

```
React Frontend (Tailwind CSS) → Fetch API → FastAPI backend → Groq LLM API → JSON decisions → Frontend rendering
```

Single API endpoint: `POST /run-agent` — accepts product array, returns structured decisions.

## Build & Run Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run backend server
uvicorn main:app --reload

# Run frontend dev server
cd frontend && npm install && npm run dev
```

## Key Design Decisions

- The LLM prompt must instruct Groq to return **valid JSON only** — structured as an array of `{action, product, reason}` objects.
- Actions are one of: `PROMOTE`, `DISCOUNT`, `BUNDLE`.
- The Groq API key should be stored in environment variables (e.g., `GROQ_API_KEY`), never hardcoded.
