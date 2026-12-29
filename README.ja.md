<p align="center">
  <img src="./docs/images/readme-cover.webp" alt="WeeklyAI: a telescope made from a rolled newspaper" width="100%">
</p>

# WeeklyAI

**週 5 分で、世界の注目 AI 新製品をチェック。**

[サイトを見る](https://weekly-ai-hub.vercel.app) · [デプロイ手順（中国語）](DEPLOY.md) · [English](README.md) · [中文](README.zh-CN.md)

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)](frontend-next/)
[![Flask](https://img.shields.io/badge/Flask-3.0-333?style=flat-square&logo=flask)](backend/)
[![License: Noncommercial](https://img.shields.io/badge/License-Noncommercial-orange?style=flat-square)](LICENSE)

![WeeklyAI の高得点製品リスト](docs/images/dark-horses.png)

WeeklyAI は 6 つの領域で新しい AI 製品を探し、点数を付け、注目すべき理由を書き添えます。世界全体の検索は Perplexity Sonar、中国市場は Zhipu GLM が中国語で担当します。

> 公開サイトのデータは 2026 年 2 月時点のものです。検索は現在利用できないため、ローカル環境でお試しください。

## 対象と採点

対象は米国、中国、欧州、日本と韓国、東南アジア、そして AI ハードウェアです。資金調達、創業者、カテゴリ、成長をもとに採点します。

| 点数 | 意味 | 目安 |
|---:|---|---|
| 5 | ブレイク | 1 億ドル超の資金調達、または新カテゴリの創出 |
| 4 | ダークホース | 3,000 万ドル超の資金調達、または ARR 1,000 万ドル超 |
| 3 | 成長株 | 初期の資金調達、または現地市場での高い注目度 |
| 2 | 要観察 | 新規性はあるが、データがまだ少ない |

## クイックスタート

```bash
git clone https://github.com/MavCui/weekly.ai.git
cd weekly.ai

# API（ポート 5000）
cd backend && pip install -r requirements.txt && python run.py

# サイト（ポート 3001、別のターミナルで）
cd frontend-next && npm install && npm run dev

# 保存せずに製品検索を試す（別のターミナルで）
cd crawler && pip install -r requirements.txt
python3 tools/auto_discover.py --region all --dry-run
```

先に `env.example` を `.env` にコピーし、`PERPLEXITY_API_KEY` と `ZHIPU_API_KEY` を設定してください。

## ライセンス

[PolyForm Noncommercial 1.0.0](LICENSE) ライセンスです。個人、研究、教育などの非商用目的で利用できます。**商用利用は禁止です。**
