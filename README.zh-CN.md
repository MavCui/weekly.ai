<p align="center">
  <img src="./docs/images/readme-cover-zh.webp" alt="WeeklyAI：报纸卷成的望远镜" width="100%">
</p>

# WeeklyAI

**每周读遍全球 AI 新品，并写清楚每一个为什么值得看。**

[在线阅读](https://weekly-ai-hub.vercel.app) · [部署指南](DEPLOY.md) · [English](README.md) · [日本語](README.ja.md)

多数榜单只告诉你发布了什么。WeeklyAI 更像一间编辑部：分六个方向找线索，把产品整理成档案，按书面标准打分，再把理由写在分数旁边。

<p align="center">
  <img src="docs/images/figure-front-page-zh.svg" alt="报纸头版。头条是 Temporal 完成 3 亿美元 D 轮融资；右侧图表按分数列出 463 个产品：5 分 79 个，4 分 153 个，3 分 167 个，2 分 59 个，1 分 5 个。" width="100%">
</p>

<sub>版面内容全部来自仓库自带的数据文件。各条报道的来源以数据记录为准：Temporal（[SiliconANGLE](https://siliconangle.com/2026/02/17/ai-agent-reliability-startup-temporal-raises-300m-funding/)）、Fundamental（[TechCrunch](https://techcrunch.com/2026/02/17/here-are-the-17-us-based-ai-companies-that-have-raised-100m-or-more-in-2026/)）、Harmattan AI（[TechCrunch](https://techcrunch.com/2026/01/31/meet-the-new-european-unicorns-of-2026/)）、Apptronik（[machinelearn.com](http://www.machinelearn.com/2026/02/machinelearncom-apptronik-raises-520m.html)）。</sub>

> 线上站点展示的是 2026 年 2 月的数据快照，搜索暂不可用。需要搜索时，请在本地运行。

## 一条线索怎样见报

1. **派题。** Perplexity Sonar 负责全球；智谱 GLM 用中文搜索中国市场，补上英文检索看不到的部分。
2. **整理。** 搜索结果变成结构化的产品档案，并保留来源链接。
3. **打分。** 模型按书面标准评分，同时必须写明这个产品为什么重要。
4. **核对。** 记录先校验、去重，再存入 MongoDB 或 JSON 文件。
5. **见报。** Flask API 把每周榜单交给 Next.js 网站，另有产品详情、搜索和对话助手。

![WeeklyAI 高分产品列表](docs/images/dark-horses.png)

## 评分标准

融资、创始人、品类和增长都会计入。分数代表阅读优先级，不是投资建议。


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
