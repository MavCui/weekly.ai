<p align="center">
  <img src="./docs/images/readme-cover-zh.webp" alt="WeeklyAI：报纸卷成的望远镜" width="100%">
</p>

# WeeklyAI

**每周五分钟，看完全球值得关注的 AI 新产品。**

[在线访问](https://weekly-ai-hub.vercel.app) · [部署指南](DEPLOY.md) · [English](README.md) · [日本語](README.ja.md)

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)](frontend-next/)
[![Flask](https://img.shields.io/badge/Flask-3.0-333?style=flat-square&logo=flask)](backend/)
[![License: Noncommercial](https://img.shields.io/badge/License-Noncommercial-orange?style=flat-square)](LICENSE)

![WeeklyAI 高分产品列表](docs/images/dark-horses.png)

WeeklyAI 在六个方向上搜索 AI 新产品，逐个打分，并写明它为什么重要。全球搜索由 Perplexity Sonar 完成，中国市场由智谱 GLM 用中文搜索。

> 线上站点展示的是数据快照，最后更新于 2026 年 2 月。线上搜索暂不可用，可在本地运行后使用。

## 工作方式

```mermaid
flowchart LR
    P[Perplexity Sonar<br/>全球] --> X[提取产品]
    G[智谱 GLM<br/>中国] --> X
    X --> S[1 到 5 分评分<br/>并写明理由]
    S --> V[校验与去重]
    V --> D[(MongoDB 或 JSON)]
    D --> A[Flask API]
    A --> W[Next.js 网站<br/>与 AI 对话]
```

**覆盖范围。** 美国、中国、欧洲、日韩、东南亚，另设 AI 硬件专项。

**评分。** 模型依据书面标准打分，参考融资、创始人、品类和增长：

| 分数 | 含义 | 典型信号 |
|---:|---|---|
| 5 | 现象级 | 融资超过 1 亿美元，或开创新品类 |
| 4 | 黑马 | 融资超过 3000 万美元，或 ARR 超过 1000 万美元 |
| 3 | 潜力股 | 早期融资，或在本地市场热度高 |
| 2 | 观察 | 有新意，但数据还不多 |

完整标准（含硬件单独规则）见 [`analysis_prompts.py`](crawler/prompts/analysis_prompts.py)。

**阅读。** 可以看周榜、滑动卡片、搜索、在站内读文章，也可以直接问 AI 助手。界面支持中文和英文。

## 快速开始

```bash
git clone https://github.com/MavCui/weekly.ai.git
cd weekly.ai

# API，端口 5000
cd backend && pip install -r requirements.txt && python run.py

# 网站，端口 3001，另开一个终端
cd frontend-next && npm install && npm run dev

# 试运行产品发现，不保存结果，再开一个终端
cd crawler && pip install -r requirements.txt
python3 tools/auto_discover.py --region all --dry-run
```

启动前先把 `env.example` 复制为 `.env`。主要配置如下：

| 变量 | 用途 |
|---|---|
| `PERPLEXITY_API_KEY` | 全球产品发现 |
| `ZHIPU_API_KEY` | 中国产品发现与 AI 对话 |
| `MONGO_URI` | 可选；不设置时使用 JSON 文件 |
| `NEXT_PUBLIC_API_BASE_URL` | 部署后网站访问的 API 地址 |

## 目录

| 路径 | 内容 |
|---|---|
| [`crawler/`](crawler/) | 产品发现、评分和数据维护 |
| [`backend/`](backend/) | 产品、搜索、对话和 RSS 接口 |
| [`frontend-next/`](frontend-next/) | 当前网站 |
| [`ops/scheduling/`](ops/scheduling/) | 定时任务 |
| [`tests/`](tests/) | Python 测试 |

## 许可证

采用 [PolyForm Noncommercial 1.0.0](LICENSE) 许可：可用于个人、研究和教育等非商业用途，**禁止商用**。
