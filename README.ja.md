<p align="center">
  <img src="./docs/images/readme-cover.webp" alt="WeeklyAI: a telescope made from a rolled newspaper" width="100%">
</p>

# WeeklyAI

**世界の新しい AI 製品を毎週読み込み、注目すべき理由まで書く。**

[サイトを読む](https://weekly-ai-hub.vercel.app) · [デプロイガイド](DEPLOY.md) · [English](README.md) · [中文](README.zh-CN.md)

多くのリストは「何が出たか」で終わります。WeeklyAI は編集部のように動きます。6 つの領域で情報を探し、製品を記録にまとめ、文書化した基準で採点し、その理由を点数の横に残します。

<p align="center">
  <img src="docs/images/figure-front-page-ja.svg" alt="新聞の一面。トップ記事は Temporal の 3 億ドルのシリーズ D。グラフは 463 製品の点数別内訳で、5 点が 79、4 点が 153、3 点が 167、2 点が 59、1 点が 5。" width="100%">
</p>

<sub>紙面の内容はすべてリポジトリ内のデータによるものです。各記事の出典はデータの記録どおり：Temporal（[SiliconANGLE](https://siliconangle.com/2026/02/17/ai-agent-reliability-startup-temporal-raises-300m-funding/)）、Fundamental（[TechCrunch](https://techcrunch.com/2026/02/17/here-are-the-17-us-based-ai-companies-that-have-raised-100m-or-more-in-2026/)）、Harmattan AI（[TechCrunch](https://techcrunch.com/2026/01/31/meet-the-new-european-unicorns-of-2026/)）、Apptronik（[machinelearn.com](http://www.machinelearn.com/2026/02/machinelearncom-apptronik-raises-520m.html)）。</sub>

> 公開サイトは 2026 年 2 月時点のデータで、検索は現在利用できません。検索はローカル環境でお試しください。

## 掲載までの流れ

1. **取材。** 世界全体は Perplexity Sonar、中国市場は Zhipu GLM が中国語で検索します。
2. **整理。** 検索結果を、出典リンクつきの製品データにまとめます。
3. **採点。** 基準に沿って点数を付け、重要な理由も必ず書きます。
4. **確認。** 検証と重複除去のあと、MongoDB または JSON に保存します。
5. **掲載。** Flask API から Next.js のサイトへ渡し、製品ページ、検索、チャットで読めるようにします。

![WeeklyAI の高得点製品リスト](docs/images/dark-horses.png)

## 採点基準

資金調達、創業者、カテゴリ、成長をもとに採点します。点数は読む優先順位であり、投資助言ではありません。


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
