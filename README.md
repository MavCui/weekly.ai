<p align="center">
  <img src="./docs/images/readme-cover.webp" alt="WeeklyAI: a telescope made from a rolled newspaper" width="100%">
</p>

# WeeklyAI

**An AI product desk that reads the world every week and says why each launch matters.**

[Read it live](https://weekly-ai-hub.vercel.app) · [Deployment guide](DEPLOY.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md)

Most launch lists tell you what shipped. WeeklyAI works more like a newsroom: it searches six beats, extracts products, scores each one against a written rubric, and files the reason next to the score.

<p align="center">
  <img src="docs/images/figure-front-page.svg" alt="A newspaper front page. Lead story: Temporal raises a $300M Series D. A chart shows 463 products by score: 79 fives, 153 fours, 167 threes, 59 twos and 5 ones." width="100%">
</p>

<sub>Everything on this page comes from the repository's own data files. Stories as recorded there: Temporal ([SiliconANGLE](https://siliconangle.com/2026/02/17/ai-agent-reliability-startup-temporal-raises-300m-funding/)), Fundamental ([TechCrunch](https://techcrunch.com/2026/02/17/here-are-the-17-us-based-ai-companies-that-have-raised-100m-or-more-in-2026/)), Harmattan AI ([TechCrunch](https://techcrunch.com/2026/01/31/meet-the-new-european-unicorns-of-2026/)), Apptronik ([machinelearn.com](http://www.machinelearn.com/2026/02/machinelearncom-apptronik-raises-520m.html)).</sub>

> The live site shows the February 2026 snapshot, and its search is currently unavailable. Run the project locally to search.

## How a story gets in

1. **Assign.** Perplexity Sonar covers the world. Zhipu GLM searches China in Chinese, because English queries miss much of that market.
2. **Extract.** Search results become structured product records with a source link.
3. **Score.** The model applies the rubric and must write down why the product matters.
4. **Check.** Records are validated and deduplicated before they are saved to MongoDB or plain JSON.
5. **Publish.** A Flask API serves the weekly list to a Next.js site, with product pages, search and a chat assistant.

![The WeeklyAI high-score list](docs/images/dark-horses.png)

## The rubric

Funding, founders, category and traction all count. A score is a reading priority, not investment advice.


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
