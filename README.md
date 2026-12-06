# aws-certification-AIB
AWS認定 AI Business Strategist（AIB-C01）の勉強用リポジトリ

## 試験概要

| 項目 | 内容 |
| --- | --- |
| 試験コード | AIB-C01 |
| カテゴリ | Business（ビジネス認定） |
| 試験時間 | 130分 |
| 出題形式 | 多肢選択（4択で正解1つ）、複数選択（5つ以上の選択肢から正解2つ以上） |
| 採点 | 100〜1,000のスケールスコア、合格ライン700（補償型採点） |
| 対象者 | AI施策を評価・推進・拡大するビジネス職（PdM、PM、営業、事業部門マネージャー、コンサルタント、マーケター、ビジネスアナリストなど） |
| 推奨経験 | AIを導入するチームとの協業経験6か月程度（コーディングやAWSの実装経験は不要） |

公式試験ガイド: https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html

## 目次

| 章 | タイトル | 試験ドメイン | 配点 |
| --- | --- | --- | --- |
| 0章 | はじめに | - | - |
| 1章 | AIの基礎とリテラシー | Domain 1: AI Fundamentals and Literacy | 24% |
| 2章 | AI戦略とビジネス価値の創出 | Domain 2: AI Strategy and Business Value Creation | 28% |
| 3章 | AIガバナンスと責任あるAIのリーダーシップ | Domain 3: AI Governance and Responsible AI Leadership | 24% |
| 4章 | ビジネスレディネス、リーダーシップ、AIトランスフォーメーション | Domain 4: Business Readiness, Leadership, and AI Transformation | 24% |
| 5章 | 押さえておくべきAWSサービスとフレームワーク | 横断 | - |
| 6章 | 練習問題 | 全ドメイン | - |

## スケジュール

1週目　0章・1章（AIの基礎）  
2〜3週目　2章（AI戦略とビジネス価値）※配点最大  
4週目　3章（ガバナンスと責任あるAI）  
5週目　4章（組織変革とスケール）  
6週目　5章（AWSサービス）・6章（練習問題）、公式練習問題  
7週目　弱点復習 → 受験  

## 構成

* 1節あたり「ポイント → 解説 → 試験対策のツボ」の順で記載
* 節見出し（`#`）
* 大見出し（`##`）
* 小見出し（`###`）
* 図は手書きでもO.K.

## ペルソナ

　AIを使う側・推進する側のビジネスパーソン。AI/MLの数式やコードは書かないが、技術チームと会話し、投資判断・ガバナンス・組織変革をリードする立場の人。

## 原稿管理について
　GitHubで管理します。学習トピックごとにブランチを作成し、まとまった単位でmainにマージしてください。ファイルの管理体系は、以下のとおりです。  

```
.
├── contents
|   └── chapter01
|       ├── 01-00-00-AIFundamentalsAndLiteracy.md
|       ├── 01-01-00-CoreAIConceptsAndTerminology.md
|       ├── images
|       ├── sources
|       └── origine_files
|   └── chapter02
|       ├── images
|       ├── sources
|       └── origine_files
```

* contentsディレクトリ以下に原稿を格納
* 章ごとにディレクトリを作成
* 目次の節ごとにMarkDown形式でファイル作成。
* MarkDownのファイル名は、章番号-節番号-項番号-タイトル英字.md (ex 01-01-00-CoreAIConceptsAndTerminology.md)
* 挿入する図がある場合は、imagesディレクトリに格納
* サンプル（ROI計算シートなど）がある場合は、sourcesに格納
* 図の作成元のパワポ・Keynote等がある場合は、origine_filesに格納

## 学習メモ・質問について

　GitHubのIssueを利用します。わからない用語や、試験ガイドとの差分に気づいたらトピックごとに気軽に課題として上げてください。解決した場合は、クローズしてください。
