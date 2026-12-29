<p align="center">
  <img src="./docs/images/readme-cover.webp" alt="WeeklyAI: a telescope made from a rolled newspaper" width="100%">
</p>

# WeeklyAI

**Five minutes a week to catch up on new AI products worldwide.**

[Live site](https://weekly-ai-hub.vercel.app) · [Deployment guide](DEPLOY.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md)

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)](frontend-next/)
[![Flask](https://img.shields.io/badge/Flask-3.0-333?style=flat-square&logo=flask)](backend/)
[![License: Noncommercial](https://img.shields.io/badge/License-Noncommercial-orange?style=flat-square)](LICENSE)

![WeeklyAI list of high-scoring products](docs/images/dark-horses.png)

WeeklyAI searches six areas for new AI products, scores each one, and writes down why it matters. Perplexity Sonar handles the global search; Zhipu GLM covers China in Chinese.

> The public site shows a snapshot last updated in February 2026. Search there is currently unavailable; run the project locally to use it.

## How It Works

```mermaid
flowchart LR
    P[Perplexity Sonar<br/>global] --> X[Extract products]
    G[Zhipu GLM<br/>China] --> X
    X --> S[Score 1 to 5<br/>and explain why]
    S --> V[Validate and deduplicate]
    V --> D[(MongoDB or JSON)]
    D --> A[Flask API]
    A --> W[Next.js site<br/>and AI chat]
```

**Coverage.** United States, China, Europe, Japan and Korea, Southeast Asia, plus a separate track for AI hardware.

**Scoring.** The model follows a written rubric based on funding, founders, category and traction:

| Score | Meaning | Example signal |
|---:|---|---|
| 5 | Breakout | More than $100M raised, or created a category |
| 4 | Dark horse | More than $30M raised, or ARR above $10M |
| 3 | Rising | Early funding, or strong local traction |
| 2 | Watch | A new idea with little data so far |

The full rubric, including separate rules for hardware, is in [`analysis_prompts.py`](crawler/prompts/analysis_prompts.py).

**Reading.** Browse the weekly list, swipe through cards, search, open articles in the app, or ask the chat assistant. The interface is in Chinese and English.

## Quick Start

```bash
git clone https://github.com/MavCui/weekly.ai.git
cd weekly.ai

# API on port 5000
cd backend && pip install -r requirements.txt && python run.py

# Site on port 3001, in a second terminal
cd frontend-next && npm install && npm run dev

# Discovery without saving results, in a third terminal
cd crawler && pip install -r requirements.txt
python3 tools/auto_discover.py --region all --dry-run
```

Copy `env.example` to `.env` first. The main settings are:

| Variable | Needed for |
|---|---|
| `PERPLEXITY_API_KEY` | Global discovery |
| `ZHIPU_API_KEY` | China discovery and chat |
| `MONGO_URI` | Optional; JSON files are used without it |
| `NEXT_PUBLIC_API_BASE_URL` | Pointing a deployed site at its API |

## Repository Map

| Path | Contents |
|---|---|
| [`crawler/`](crawler/) | Discovery, scoring and data maintenance |
| [`backend/`](backend/) | Products, search, chat and RSS API |
| [`frontend-next/`](frontend-next/) | Current web app |
| [`ops/scheduling/`](ops/scheduling/) | Scheduled runs |
| [`tests/`](tests/) | Python tests |

## License

Source-available under [PolyForm Noncommercial 1.0.0](LICENSE). Personal, research and educational use is allowed; **commercial use is not**.
