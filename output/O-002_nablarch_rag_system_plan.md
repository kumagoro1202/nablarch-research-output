# Nablarch RAGシステム構築計画書

> **作成日**: 2026-01-31
> **作成者**: AIリサーチエージェント（データエンジニア/MLエンジニア ペルソナ）
> **プロジェクト**: nablarch_strategy

---

## 目次

1. [現状調査結果](#1-現状調査結果)
   - [1.1 RAG技術動向](#11-rag技術動向)
   - [1.2 Nablarchドキュメント体系の分析](#12-nablarchドキュメント体系の分析)
2. [具体的な実装計画](#2-具体的な実装計画)
   - [2.1 RAGパイプラインアーキテクチャ](#21-ragパイプラインアーキテクチャ)
   - [2.2 技術スタック選定](#22-技術スタック選定)
   - [2.3 チャンキング戦略](#23-チャンキング戦略)
3. [UX設計](#3-ux設計)
4. [インフラ構成案](#4-インフラ構成案)
5. [段階的な構築ロードマップ](#5-段階的な構築ロードマップ)
6. [実現可能性の評価](#6-実現可能性の評価)
7. [リスクと対策](#7-リスクと対策)

---

## 1. 現状調査結果

### 1.1 RAG技術動向

#### 1.1.1 RAGの基本アーキテクチャ

RAG（Retrieval-Augmented Generation）は、大規模言語モデル（LLM）の生成能力に外部知識ベースからの検索を組み合わせるハイブリッドフレームワークである。2025〜2026年現在、以下の3コンポーネントで構成される：

| コンポーネント | 役割 | 技術例 |
|---|---|---|
| **Embedding Model** | クエリ・ドキュメントをベクトル化 | Jina v4, Voyage-code-3, Cohere embed-v4.0 |
| **Retriever** | 類似度メトリクスで関連文書を検索 | HNSW, IVF, ハイブリッド検索 |
| **Generator** | 検索結果を基に回答を生成 | Claude, GPT-4o, Gemini |

#### 1.1.2 2025-2026年の主要トレンド

1. **ハイブリッド検索**: BM25（キーワード）+ Dense Vector（意味的）検索の組み合わせが標準化。Perplexity.aiやWeaviateが実装済み
2. **Adaptive Retrieval**: クエリの複雑さに応じて検索戦略を動的に変更。AU-RAGがエージェント型の知識選択を実現
3. **Granularity-Aware Retrieval**: 文書全体ではなく、意味的にアラインされた細粒度セグメントで検索精度を向上
4. **Advanced Query Reformulation**: 多段階クエリの分解（RQ-RAG）、複数クエリのReciprocal Rank Fusion（RAG-Fusion）
5. **ドメイン特化Embedding**: 汎用モデルと比較して検索精度が20〜40%向上する事例あり
6. **Late Chunking / Contextual Chunking**: 文書全体のコンテキストを保持したチャンキング手法が登場。参照解決精度が10〜12%向上

#### 1.1.3 ベクトルDB比較

| DB | タイプ | 特徴 | レイテンシ | スケール | ライセンス |
|---|---|---|---|---|---|
| **pgvector** | PostgreSQL拡張 | SQL+ベクトル検索統合、ACID対応、コスト効率高い | <100ms | 〜10M vectors | OSS |
| **Weaviate** | 専用DB | ハイブリッド検索、GraphQL API、HNSW | <100ms | 大規模対応 | OSS |
| **Qdrant** | 専用DB | メタデータフィルタリング、スナップショット | <50ms p99 | 大規模対応 | OSS |
| **Milvus** | 専用DB | 最高スループット（100K+ QPS）、CNCF | <20ms（チューニング時） | 10億+vectors | OSS |
| **Pinecone** | マネージド | サーバーレス、48%検索性能向上、簡単セットアップ | <50ms p99 | 自動スケール | 商用 |
| **ChromaDB** | 軽量DB | 開発者フレンドリー、RAG特化、高速 | 7.9s平均 | 中小規模 | OSS |

**Nablarchシステムへの推奨**: **pgvector**（PostgreSQL拡張）

- 理由: Nablarch自体がJava + RDBMSベースのフレームワークであり、PostgreSQLとの親和性が高い
- pgvectorscale使用時、50M vectorsで471 QPS（99%リコール）を達成
- pgvector 0.8.0（Aurora PostgreSQL）では検索速度9倍、関連性100倍向上
- 1M vectors以下ではコスト効率で専用DBを大幅に上回る
- Instacartの事例: Elasticsearch→pgvector移行で80%コスト削減

#### 1.1.4 Embeddingモデル比較

| モデル | パラメータ | 日本語 | コード | コンテキスト長 | OSS | CoIRスコア |
|---|---|---|---|---|---|---|
| **Jina embeddings-v4** | 3.8B | ✅ 89言語 | ✅（71.59） | 32K tokens | ✅ | 高 |
| **Jina code-embeddings-1.5b** | 1.54B | △ | ✅（特化） | - | ✅ | 高（コード特化） |
| **Voyage-code-3** | 非公開 | ✅ | ✅（77.33） | - | ❌ | 最高（コード特化） |
| **Cohere embed-v4.0** | 非公開 | ✅ 100+言語 | △ | - | ❌ | 高 |
| **CodeXEmbed (Salesforce)** | 7B | △ | ✅（SOTA） | - | ✅ | 最高 |
| **OpenAI text-embedding-3-large** | 非公開 | ✅ | △ | 8K tokens | ❌ | 中高 |

**Nablarchシステムへの推奨**: **デュアルモデル方式**

1. **ドキュメント用**: Jina embeddings-v4（日本語89言語対応、32Kコンテキスト、OSS）
   - Nablarchの日本語ドキュメント、開発標準、Fintanコンテンツに最適
   - OpenAI text-embedding-3-largeより多言語検索で12%優位
2. **コード用**: Voyage-code-3 または Jina code-embeddings-1.5b
   - Java/XMLの設定ファイル、サンプルコードの検索に特化
   - コード検索ベンチマーク（CoIR）で最高水準

---

### 1.2 Nablarchドキュメント体系の分析

#### 1.2.1 ドキュメントソース一覧

| ソース | URL | 内容 | 推定ボリューム |
|---|---|---|---|
| **公式ドキュメント** | nablarch.github.io | フレームワーク仕様、API、ハンドラ、ライブラリ | 大（6u3版） |
| **GitHub** | github.com/nablarch | 114リポジトリ（ソースコード、サンプル、ツール） | 非常に大 |
| **Fintan** | fintan.jp | 開発標準、ガイド、テスト戦略、設計テンプレート | 中〜大 |
| **API Javadoc** | （公式サイト内） | 全クラスのJavadoc | 大 |
| **開発標準** | nablarch-development-standards | プロセス・コーディング標準、設計書テンプレート | 中 |

#### 1.2.2 公式ドキュメント構造（nablarch.github.io）

```
Nablarch 6u3 Documentation
├── About Nablarch
│   ├── コンセプト（堅牢性、テスタビリティ、Ready-to-Use）
│   ├── モジュール一覧
│   └── ライセンス情報
├── Application Framework
│   ├── Webアプリケーション
│   ├── Webサービス（RESTful/SOAP）
│   ├── バッチアプリケーション
│   ├── メッセージング
│   ├── 標準ハンドラ・ライブラリ
│   ├── ブランクプロジェクトテンプレート
│   ├── 設定ガイダンス
│   └── クラウドネイティブ対応
├── Adapters
│   ├── ログ・ルーティング
│   ├── IBM MQ
│   ├── Jakarta RESTful Web Services
│   ├── DB (Doma)
│   ├── 日時処理
│   ├── メールテンプレート（FreeMarker/Thymeleaf/Velocity）
│   ├── キャッシュ（Lettuce）
│   └── メトリクス（Micrometer/SLF4J）
├── Development Tools
│   ├── 静的コード分析
│   ├── テスティングフレームワーク
│   └── 生産性ツール（JSP分析、SQL実行、OpenAPI生成）
├── Examples & Samples
│   ├── Web/サービス/バッチ/メッセージングサンプル
│   └── 業務ユースケース（パスワード暗号化、検索ページング、ファイル管理等）
└── Migration & Versioning
    ├── Nablarch 5→6移行ガイド
    ├── バージョンアップポリシー
    └── Jakarta EE互換性情報
```

#### 1.2.3 Fintanコンテンツ構造

```
Fintan - Nablarch関連
├── Application Framework
│   ├── マニュアル（フレームワーク仕様）
│   ├── サンプルアプリケーション
│   └── 研修コンテンツ（自習用）
├── Development Guides
│   ├── システム開発ガイド
│   ├── サービス開発エンジニアリングガイド
│   └── サービス開発リファレンス（SPA + REST API）
├── Development Standards
│   ├── 要件定義フレームワーク
│   ├── テストタイプ・観点カタログ
│   ├── 全体テスト計画ガイド
│   ├── プロセス・アプリケーション標準
│   ├── 設計書フォーマット
│   └── スタイルガイド（Java）
└── Development Tools
    ├── Collaborage（チーム開発環境テンプレート）
    ├── ブランクプロジェクト
    ├── テスティングフレームワーク（Excel連携JUnit）
    ├── DBAサポートツール
    └── プロセスサポートツール
```

#### 1.2.4 GitHub組織構造（114リポジトリ）

主要カテゴリ：
- **コアフレームワーク**: nablarch, nablarch-parent, nablarch-core-*
- **ドキュメント**: nablarch-document（HTML, Apache-2.0）
- **アダプタ**: nablarch-doma-adaptor 等
- **サンプル**: nablarch-biz-sample-all, nablarch-example-workflow
- **ツール**: nablarch-tools-for-ai（AI開発支援、初期段階）, nablarch-unpublished-api-checker
- **テンプレート**: nablarch-single-module-archetype
- **設定**: nablarch-profiles
- **開発標準**: nablarch-development-standards（別組織）

#### 1.2.5 重要な発見: nablarch-tools-for-ai

GitHubに `nablarch-tools-for-ai` リポジトリが存在（Apache-2.0ライセンス）。説明文：

> 「このリポジトリは、Nablarchを使用した開発において、生成AIを活用して生産性を向上させることを目的としたツールを格納する場所です。」

現在はREADMEとライセンスファイルのみで、実装は未着手。**TIS自身がAI活用によるNablarch開発支援を計画していることを示しており、RAGシステム構築の方向性と一致する。**

---

## 2. 具体的な実装計画

### 2.1 RAGパイプラインアーキテクチャ

#### 2.1.1 全体アーキテクチャ

```
┌─────────────────────────────────────────────────────────┐
│                   Data Ingestion Layer                   │
├─────────────┬──────────────┬──────────────┬─────────────┤
│  Nablarch   │   GitHub     │   Fintan     │  API        │
│  Docs       │   Repos      │   Contents   │  Javadoc    │
│  (HTML/RST) │   (Java/XML) │   (HTML)     │  (HTML)     │
└──────┬──────┴──────┬───────┴──────┬───────┴──────┬──────┘
       │             │              │              │
       ▼             ▼              ▼              ▼
┌─────────────────────────────────────────────────────────┐
│               Document Processing Layer                  │
│  ┌──────────┐ ┌───────────┐ ┌───────────┐ ┌──────────┐ │
│  │ HTML     │ │ Code      │ │ Javadoc   │ │ Config   │ │
│  │ Parser   │ │ Parser    │ │ Parser    │ │ Parser   │ │
│  └────┬─────┘ └────┬──────┘ └────┬──────┘ └────┬─────┘ │
│       └─────┬──────┴──────┬──────┴──────┬───────┘       │
│             ▼             ▼             ▼                │
│  ┌──────────────────────────────────────────────────┐   │
│  │        Chunking Engine（コンテンツ種別別戦略）      │   │
│  └──────────────────────┬───────────────────────────┘   │
└─────────────────────────┼───────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────┐
│                  Embedding Layer                         │
│  ┌────────────────────┐  ┌────────────────────┐         │
│  │ Doc Embedder       │  │ Code Embedder      │         │
│  │ (Jina v4)          │  │ (Voyage-code-3)    │         │
│  └─────────┬──────────┘  └─────────┬──────────┘         │
└────────────┼────────────────────────┼───────────────────┘
             ▼                        ▼
┌─────────────────────────────────────────────────────────┐
│               Vector Storage Layer                       │
│         PostgreSQL + pgvector / pgvectorscale            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ docs     │ │ code     │ │ javadoc  │ │ config   │   │
│  │ index    │ │ index    │ │ index    │ │ index    │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
└────────────────────────┬────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  Retrieval Layer                          │
│  ┌──────────────────────────────────────────────┐       │
│  │   Hybrid Search (BM25 + Vector Similarity)    │       │
│  ├──────────────────────────────────────────────┤       │
│  │   Query Reformulation & Multi-hop Reasoning   │       │
│  ├──────────────────────────────────────────────┤       │
│  │   Re-ranking (Cross-Encoder)                  │       │
│  └──────────────────────┬───────────────────────┘       │
└─────────────────────────┼───────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────┐
│                  Generation Layer                        │
│  ┌──────────────────────────────────────────────┐       │
│  │   LLM (Claude / GPT-4o) + Prompt Template    │       │
│  │   + Citation & Source Attribution             │       │
│  └──────────────────────┬───────────────────────┘       │
└─────────────────────────┼───────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────┐
│                  Delivery Layer                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ VS Code  │ │ Chat UI  │ │ CLI Tool │ │ API      │   │
│  │ 拡張     │ │          │ │          │ │ Endpoint │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
└─────────────────────────────────────────────────────────┘
```

#### 2.1.2 データフロー詳細

**Step 1: データ取込み（Ingestion）**
```
1. GitHub Repos クローン → Java/XML/設定ファイル抽出
2. nablarch.github.io → HTML/RSTドキュメントクロール
3. Fintan → 開発標準・ガイドHTMLスクレイピング
4. API Javadoc → HTMLパース → クラス/メソッド/パラメータ構造化
```

**Step 2: ドキュメント処理（Processing）**
```
1. ファイルタイプ判定（Java/XML/HTML/RST/Markdown）
2. メタデータ抽出（ファイルパス、パッケージ、クラス名、バージョン）
3. コンテンツ種別別パーサー実行
4. チャンキング戦略適用
```

**Step 3: ベクトル化（Embedding）**
```
1. ドキュメントチャンク → Jina v4でベクトル化
2. コードチャンク → Voyage-code-3 / Jina code-embeddings でベクトル化
3. メタデータとともにpgvectorへ格納
```

**Step 4: 検索（Retrieval）**
```
1. ユーザークエリ受信
2. クエリ解析（コード質問 vs ドキュメント質問 vs 設定質問）
3. 適切なインデックスに対してハイブリッド検索
4. Cross-Encoderによるリランキング
5. 上位k件を返却
```

**Step 5: 生成（Generation）**
```
1. 検索結果 + クエリをプロンプトテンプレートに組み込み
2. LLMで回答生成
3. ソース引用の付与（ドキュメントURL、コードパス）
4. フォーマットして返却
```

### 2.2 技術スタック選定

#### 2.2.1 推奨技術スタック

| レイヤ | 技術 | 選定理由 |
|---|---|---|
| **Embedding（ドキュメント）** | Jina embeddings-v4 | OSS、日本語89言語対応、32Kコンテキスト、多言語検索でOpenAI比12%優位 |
| **Embedding（コード）** | Voyage-code-3（主） / Jina code-embeddings-1.5b（代替OSS） | CoIRベンチマーク最高水準（77.33）、Java対応 |
| **ベクトルDB** | PostgreSQL + pgvector + pgvectorscale | Nablarch（RDBMS中心）との親和性、SQL+ベクトル統合検索、コスト効率 |
| **フレームワーク** | LlamaIndex | データインジェスト・インデキシング特化、柔軟なパイプライン構築 |
| **LLM** | Claude（Anthropic） / GPT-4o（OpenAI） | 日本語品質、コード理解力 |
| **リランカー** | Cohere Rerank v3 / Cross-Encoder | 検索結果の精度向上 |
| **全文検索（BM25）** | PostgreSQL FTS / Elasticsearch | ハイブリッド検索のキーワードマッチング部分 |
| **バックエンド** | Python (FastAPI) | LlamaIndex/RAGエコシステムとの親和性 |
| **フロントエンド** | React (Next.js) | Chat UI用 |
| **IDE拡張** | VS Code Extension API + Copilot Extensions | 開発者のIDE内でのシームレス利用 |

#### 2.2.2 代替候補

| レイヤ | 代替 | 検討ケース |
|---|---|---|
| ベクトルDB | Weaviate | ハイブリッド検索をDB側で完結させたい場合 |
| ベクトルDB | Milvus | 10M+ vectorsに成長した場合 |
| フレームワーク | Haystack (deepset) | エンドツーエンドのRAGパイプラインが必要な場合 |
| Embedding | Cohere embed-v4.0 | マネージドサービスで運用負荷を下げたい場合 |

### 2.3 チャンキング戦略

Nablarchのコンテンツは多種多様なため、コンテンツ種別ごとに最適なチャンキング戦略を採用する。

#### 2.3.1 コンテンツ種別別チャンキング

| コンテンツ種別 | チャンキング戦略 | チャンクサイズ | オーバーラップ | 理由 |
|---|---|---|---|---|
| **公式ドキュメント（HTML/RST）** | Structure-aware（見出しベース） | 512 tokens | 20% | 見出し構造が明確、セクション単位で意味がまとまる |
| **Javaソースコード** | AST-based（クラス/メソッド単位） | 256-512 tokens | コンテキスト付加 | メソッド境界が自然な分割点 |
| **XML設定ファイル** | Tag-based（ハンドラ/コンポーネント単位） | 256 tokens | 親タグコンテキスト付加 | XML構造に沿った分割 |
| **API Javadoc** | クラス/メソッド単位 | 256 tokens | パッケージ情報付加 | 1メソッド=1チャンクが理想 |
| **開発標準（テキスト）** | Semantic chunking | 512 tokens | 20% | 章立てが緩い場合のセマンティック分割 |
| **サンプルコード** | ファイル単位 + メソッド分割 | 512 tokens | ファイルメタデータ付加 | サンプルは全体文脈が重要 |

#### 2.3.2 メタデータ付与戦略

各チャンクに以下のメタデータを付与し、フィルタリング・コンテキスト強化に活用：

```json
{
  "source": "nablarch-document",
  "source_type": "documentation | code | javadoc | config | standard",
  "nablarch_version": "6u3",
  "module": "nablarch-core-repository",
  "category": "application_framework/libraries/repository",
  "language": "ja | en",
  "file_path": "docs/LATEST/doc/en/application_framework/...",
  "section_hierarchy": ["Application Framework", "Libraries", "System Repository"],
  "url": "https://nablarch.github.io/docs/LATEST/doc/en/..."
}
```

#### 2.3.3 Contextual Chunking の適用

各チャンクの先頭に、文書レベルのコンテキスト（章タイトル、モジュール名、概要）をLLMで生成して付加する。これにより、チャンク単体での意味理解が向上する。

```
[Context] Nablarchアプリケーションフレームワーク > ライブラリ > システムリポジトリ
[Context] コンポーネントの設定とDIコンテナの管理を行う機能
---
[Chunk] SystemRepositoryはXMLファイルで定義されたコンポーネントを管理する。
component-configuration.xmlに以下の設定を記述する...
```

---

## 3. UX設計

### 3.1 ターゲットユーザーと利用シーン

| ユーザー | 利用シーン | 主要ニーズ |
|---|---|---|
| **新規Nablarchエンジニア** | フレームワーク学習 | 「Nablarchでバッチ処理を書くにはどうすればいい？」 |
| **現役Nablarchエンジニア** | API検索・設定確認 | 「SystemRepositoryの設定XMLの書き方は？」 |
| **アーキテクト** | 設計判断 | 「メッセージングにはどのハンドラ構成が適切？」 |
| **QAエンジニア** | テスト手法 | 「NablarchのExcelテスティングフレームワークの使い方は？」 |

### 3.2 提供インターフェース

#### 3.2.1 VS Code拡張（最優先）

開発者が最も時間を過ごすIDEでシームレスにRAGを利用可能にする。

**実装方式**: GitHub Copilot Extensions（VS Code Chat Participant）

```
┌─────────────────────────────────────────────┐
│  VS Code                                     │
│  ┌─────────────────────────────────────────┐ │
│  │ Copilot Chat                            │ │
│  │                                          │ │
│  │ @nablarch Nablarchでバッチ処理を         │ │
│  │ 作成するには？                           │ │
│  │                                          │ │
│  │ ──────────────────────────────────       │ │
│  │ Nablarchバッチ処理の作成手順:             │ │
│  │                                          │ │
│  │ 1. nablarch-fw-batch を依存関係に追加    │ │
│  │ 2. BatchAction クラスを実装              │ │
│  │ 3. 設定XML (batch-component.xml) を作成  │ │
│  │                                          │ │
│  │ 📄 Sources:                              │ │
│  │ - Batch Application (docs/6u3)          │ │
│  │ - nablarch-example-batch (GitHub)       │ │
│  └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

**機能一覧**:
- `@nablarch` メンションでNablarch固有の質問に回答
- コードハイライトからのコンテキスト質問
- 設定XMLの自動補完・検証
- エラーメッセージからの原因特定・解決策提示
- サンプルコード生成（Nablarchパターンに準拠）

#### 3.2.2 チャットUI（Web）

```
┌─────────────────────────────────────────────┐
│  Nablarch Assistant                          │
│  ─────────────────────────────────────────── │
│                                              │
│  [User] NablarchでREST APIを作りたい。       │
│  認証付きのエンドポイントはどう実装する？      │
│                                              │
│  [Assistant]                                 │
│  NablarchでのREST API + 認証実装手順:        │
│                                              │
│  ■ 基本構成                                  │
│  JAX-RSアダプタを使用します。                 │
│  依存関係: nablarch-jaxrs-adaptor             │
│                                              │
│  ■ 認証方式                                  │
│  OIDC認証の場合、以下のサンプルを参照:        │
│  → nablarch-biz-sample-all (OIDC example)    │
│                                              │
│  [📎 ソース一覧] [📋 コピー] [👍 👎]         │
└─────────────────────────────────────────────┘
```

**機能一覧**:
- 会話履歴の保持（セッション管理）
- ソースドキュメントへの直接リンク
- コードブロックのコピー機能
- フィードバック収集（回答品質改善用）
- 日本語/英語切り替え

#### 3.2.3 CLIツール

```bash
# 質問
$ nbl-ask "SystemRepositoryの設定方法は？"

# コード検索
$ nbl-search --type code "DatabaseTransaction"

# ドキュメント検索
$ nbl-search --type doc "バッチアクション ハンドラ構成"

# エラー解説
$ nbl-explain-error "nablarch.fw.ExecutionContext: handler queue is empty"
```

#### 3.2.4 APIエンドポイント

```
POST /api/v1/query
{
  "question": "Nablarchでバッチ処理を作成するには？",
  "context": {
    "project_type": "batch",
    "nablarch_version": "6u3"
  },
  "options": {
    "include_code_samples": true,
    "language": "ja",
    "max_sources": 5
  }
}
```

### 3.3 UXフロー

```
ユーザー質問
    │
    ▼
クエリ解析（質問タイプ判定）
    │
    ├─ ドキュメント質問 → ドキュメントインデックス検索
    ├─ コード質問 → コードインデックス検索
    ├─ API質問 → Javadocインデックス検索
    └─ 設定質問 → 設定インデックス検索
    │
    ▼
ハイブリッド検索 + リランキング
    │
    ▼
コンテキスト構成（検索結果 + メタデータ）
    │
    ▼
LLM生成（回答 + ソース引用）
    │
    ▼
ユーザーへ回答表示
```

---

## 4. インフラ構成案

### 4.1 Option A: AWS構成（推奨）

```
┌───────────────────────────────────────────────────────────┐
│                        AWS Cloud                           │
│                                                            │
│  ┌──────────────┐     ┌──────────────┐                    │
│  │ CloudFront   │────▶│ API Gateway  │                    │
│  │ (CDN)        │     │              │                    │
│  └──────────────┘     └──────┬───────┘                    │
│                              │                             │
│                  ┌───────────┼───────────┐                 │
│                  ▼           ▼           ▼                 │
│           ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│           │ Lambda   │ │ ECS      │ │ Lambda   │         │
│           │ (API)    │ │ (Ingest) │ │ (Embed)  │         │
│           └────┬─────┘ └────┬─────┘ └────┬─────┘         │
│                │            │            │                 │
│                ▼            ▼            ▼                 │
│  ┌──────────────────────────────────────────────┐         │
│  │    Aurora PostgreSQL + pgvector               │         │
│  │    (ベクトル検索 + メタデータ + 全文検索)      │         │
│  └──────────────────────────────────────────────┘         │
│                                                            │
│  ┌──────────────┐     ┌──────────────┐                    │
│  │ S3           │     │ Amazon       │                    │
│  │ (Raw Docs)   │     │ Bedrock      │                    │
│  │              │     │ (Claude LLM) │                    │
│  └──────────────┘     └──────────────┘                    │
│                                                            │
│  ┌──────────────┐     ┌──────────────┐                    │
│  │ CloudWatch   │     │ Secrets      │                    │
│  │ (監視)       │     │ Manager      │                    │
│  └──────────────┘     └──────────────┘                    │
└───────────────────────────────────────────────────────────┘
```

**月額コスト概算（小〜中規模）**:
| リソース | 仕様 | 月額概算 |
|---|---|---|
| Aurora PostgreSQL (pgvector) | db.r6g.large | $200-400 |
| ECS (Ingestion) | 0.5 vCPU, 1GB | $30-50 |
| Lambda (API + Embed) | 100K requests/月 | $50-100 |
| Amazon Bedrock (Claude) | 1M tokens/月 | $100-300 |
| S3 + CloudFront | 50GB | $10-20 |
| **合計** | | **$390-870/月** |

### 4.2 Option B: Azure構成

```
┌───────────────────────────────────────────────────────────┐
│                       Azure Cloud                          │
│                                                            │
│  ┌──────────────┐     ┌──────────────┐                    │
│  │ Front Door   │────▶│ API          │                    │
│  │ (CDN)        │     │ Management   │                    │
│  └──────────────┘     └──────┬───────┘                    │
│                              │                             │
│                  ┌───────────┼───────────┐                 │
│                  ▼           ▼           ▼                 │
│           ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│           │ Functions│ │ Container│ │ Functions│          │
│           │ (API)    │ │ Apps     │ │ (Embed)  │         │
│           └────┬─────┘ └────┬─────┘ └────┬─────┘         │
│                │            │            │                 │
│                ▼            ▼            ▼                 │
│  ┌──────────────────────────────────────────────┐         │
│  │  Azure Database for PostgreSQL + pgvector     │         │
│  │  + Azure AI Search (ハイブリッド検索)          │         │
│  └──────────────────────────────────────────────┘         │
│                                                            │
│  ┌──────────────┐     ┌──────────────┐                    │
│  │ Blob Storage │     │ Azure OpenAI │                    │
│  │ (Raw Docs)   │     │ (GPT-4o)     │                    │
│  └──────────────┘     └──────────────┘                    │
└───────────────────────────────────────────────────────────┘
```

### 4.3 Option C: オンプレミス / ハイブリッド構成

セキュリティ要件が厳しい企業向け。

```
┌───────────────────────────────────────────────────────────┐
│                   オンプレミス環境                          │
│                                                            │
│  ┌──────────────┐     ┌──────────────┐                    │
│  │ Nginx        │────▶│ FastAPI      │                    │
│  │ (Reverse     │     │ Server       │                    │
│  │  Proxy)      │     │              │                    │
│  └──────────────┘     └──────┬───────┘                    │
│                              │                             │
│                  ┌───────────┼───────────┐                 │
│                  ▼           ▼           ▼                 │
│  ┌──────────────────────────────────────────────┐         │
│  │    PostgreSQL + pgvector (Self-hosted)         │         │
│  └──────────────────────────────────────────────┘         │
│                                                            │
│  ┌──────────────┐     ┌──────────────┐                    │
│  │ Jina v4      │     │ Ollama       │                    │
│  │ (Self-hosted │     │ (Local LLM)  │                    │
│  │  Embedding)  │     │              │                    │
│  └──────────────┘     └──────────────┘                    │
└───────────────────────────────────────────────────────────┘
```

- Embeddingモデル: Jina v4（OSSのためセルフホスト可能）
- LLM: Ollama（ローカルLLM）またはVPN経由でクラウドLLM API
- DB: PostgreSQL + pgvector（セルフホスト）

### 4.4 構成比較

| 項目 | AWS（推奨） | Azure | オンプレ |
|---|---|---|---|
| 初期コスト | 低 | 低 | 高（GPU必要） |
| 月額運用コスト | $390-870 | $400-900 | 電力+保守 |
| スケーラビリティ | 自動 | 自動 | 手動 |
| セキュリティ | IAM + VPC | AD + VNet | 完全制御 |
| LLM品質 | Claude (Bedrock) | GPT-4o | ローカルLLM（劣る） |
| 運用負荷 | 低 | 低 | 高 |
| データ主権 | リージョン選択可 | リージョン選択可 | 完全 |

---

## 5. 段階的な構築ロードマップ

### Phase 1: PoC（概念実証）

**目標**: 最小限のパイプラインで価値を実証

**スコープ**:
- 公式ドキュメント（nablarch.github.io）のみをベクトル化
- pgvector + Jina v4 での基本検索
- CLI ツールでの対話インターフェース
- 評価メトリクスの確立（Recall@K, Precision@K, MRR）

**成果物**:
- 動作するRAGパイプライン（CLI）
- ベンチマーク結果（検索精度・レイテンシ）
- 評価用テストセット（50問以上）

### Phase 2: コアシステム構築

**目標**: プロダクション品質のバックエンドを構築

**スコープ**:
- GitHub 114リポジトリのコードインジェスション
- Javadoc パーサーの開発
- デュアルEmbeddingモデル（ドキュメント用 + コード用）の統合
- ハイブリッド検索（BM25 + Vector）の実装
- リランキング導入
- FastAPI バックエンド + REST API
- 基本的なChat UI（Web）

**成果物**:
- 全データソースを統合したRAGバックエンド
- REST API仕様書
- Web Chat UI
- 運用マニュアル

### Phase 3: UX強化

**目標**: 開発者体験の最大化

**スコープ**:
- VS Code拡張の開発（Copilot Extensions）
- CLIツールの充実化
- フィードバックループの構築（回答品質改善）
- 多言語対応（日本語/英語切り替え）

**成果物**:
- VS Code拡張（Marketplace公開可能品質）
- 改善されたCLIツール
- フィードバック収集・分析基盤

### Phase 4: 高度化・拡張

**目標**: Nablarchエコシステム全体への浸透

**スコープ**:
- Fintanコンテンツの統合
- 開発標準遵守チェック機能
- コードレビュー支援（Nablarchパターンとの適合度）
- 自動更新パイプライン（新バージョンリリース追従）
- nablarch-tools-for-ai への成果物統合
- エンタープライズ向けセキュリティ強化

**成果物**:
- 全Nablarchリソースを統合した完全版RAGシステム
- nablarch-tools-for-ai への統合PR
- エンタープライズデプロイガイド

---

## 6. 実現可能性の評価

### 6.1 技術的実現可能性: **高**

| 評価項目 | 判定 | 根拠 |
|---|---|---|
| ドキュメントのベクトル化 | ✅ 実現可能 | HTML/RST/Java/XMLのパーサーは成熟技術 |
| 日本語対応Embedding | ✅ 実現可能 | Jina v4が89言語対応（日本語含む） |
| コードEmbedding | ✅ 実現可能 | Voyage-code-3, CodeXEmbedがJava対応 |
| ベクトルDB (pgvector) | ✅ 実現可能 | 成熟技術、AWSマネージド利用可能 |
| ハイブリッド検索 | ✅ 実現可能 | PostgreSQL FTS + pgvector で実装可能 |
| VS Code拡張 | ✅ 実現可能 | Copilot Extensions APIが公式提供 |
| LLM統合 | ✅ 実現可能 | Amazon Bedrock / Azure OpenAI で即利用可能 |

### 6.2 データ面の実現可能性: **高**

| 評価項目 | 判定 | 根拠 |
|---|---|---|
| 公式ドキュメント取得 | ✅ 可能 | 公開HTML、Apache-2.0ライセンス |
| GitHubソースコード | ✅ 可能 | 114リポジトリ、Apache-2.0ライセンス |
| Fintanコンテンツ | ⚠️ 要確認 | 公開サイトだが利用規約の確認が必要 |
| API Javadoc | ✅ 可能 | 公式サイトで公開 |
| 開発標準 | ✅ 可能 | GitHub公開、Apache-2.0 |

### 6.3 ビジネス面の実現可能性: **中〜高**

| 評価項目 | 判定 | 根拠 |
|---|---|---|
| 市場ニーズ | ✅ 高い | レガシーモダナイゼーション需要の増加 |
| 競合状況 | ✅ 有利 | Nablarch専用RAGは未存在 |
| TISとの関係 | ⚠️ 要確認 | nablarch-tools-for-aiとの連携可能性 |
| コスト | ✅ 許容範囲 | $390-870/月（AWS小〜中規模） |
| ROI | ✅ 見込みあり | 開発者の学習コスト・調査時間の削減 |

### 6.4 総合評価

**実現可能性: 高（Go判定）**

技術的にはすべて成熟した技術の組み合わせで実現可能。特に `nablarch-tools-for-ai` リポジトリの存在はTIS自身がAI支援ツールの必要性を認識している証拠であり、将来的な連携・統合の可能性がある。

---

## 7. リスクと対策

### 7.1 技術リスク

| リスク | 影響度 | 発生確率 | 対策 |
|---|---|---|---|
| 日本語チャンキングの精度不足 | 中 | 中 | 日本語専用トークナイザー（MeCab/SudachiPy）の導入、句読点（。）ベースの分割ルール実装 |
| Embeddingモデルの日本語性能不足 | 高 | 低 | Jina v4は日本語検証済み、ベンチマークで事前評価 |
| pgvectorのスケール限界 | 中 | 低 | 1M vectors以下なら問題なし。超過時はMilvusへ移行パスを用意 |
| LLMのハルシネーション | 高 | 中 | Faithfulnessスコアによる評価、ソース引用の強制、事実チェック機構 |
| 検索精度の低さ | 高 | 中 | PoC段階で評価テストセットを作成し、Recall@10 > 80%を目標に調整 |

### 7.2 データリスク

| リスク | 影響度 | 発生確率 | 対策 |
|---|---|---|---|
| Fintanコンテンツの利用制限 | 中 | 中 | 利用規約の事前確認、TISへの問い合わせ |
| ドキュメントの古い情報混入 | 中 | 高 | バージョン管理メタデータの付与、最新版の優先表示 |
| ドキュメント更新への追従遅延 | 低 | 中 | GitHub Webhookによる自動インジェストパイプライン |
| 機密情報の混入 | 高 | 低 | インジェスト時のフィルタリング、公開リポジトリのみ対象 |

### 7.3 運用リスク

| リスク | 影響度 | 発生確率 | 対策 |
|---|---|---|---|
| インフラコストの超過 | 中 | 中 | コストアラート設定、使用量モニタリング |
| Embeddingモデルの更新対応 | 低 | 高 | 再ベクトル化パイプラインの自動化、バージョン管理 |
| LLM APIの価格変動 | 低 | 中 | 複数LLMプロバイダの抽象化レイヤー |
| 運用チームのスキル不足 | 中 | 中 | 運用マニュアル整備、MLOps自動化 |

### 7.4 ビジネスリスク

| リスク | 影響度 | 発生確率 | 対策 |
|---|---|---|---|
| TISのnablarch-tools-for-aiとの競合 | 中 | 低 | 補完関係として位置づけ、TISへの連携提案 |
| Nablarch自体の市場シェア縮小 | 中 | 低 | Nablarchのミッションクリティカル領域での実績、開発支援としての独立した価値提供 |
| ユーザー採用率の低さ | 高 | 中 | PoC段階でのユーザーテスト、VS Code拡張による利便性最大化 |

---

## 参考資料

### RAG技術
- [The 2025 Guide to Retrieval-Augmented Generation (RAG)](https://www.edenai.co/post/the-2025-guide-to-retrieval-augmented-generation-rag)
- [Best Vector Databases for RAG: Complete 2025 Comparison Guide](https://latenode.com/blog/best-vector-databases-for-rag-complete-2025-comparison-guide)
- [Best RAG Tools, Frameworks, and Libraries in 2026](https://research.aimultiple.com/retrieval-augmented-generation/)
- [Best Chunking Strategies for RAG in 2025](https://www.firecrawl.dev/blog/best-chunking-strategies-rag-2025)
- [RAG Implementation Guide: Embedding Models, Chunking Strategies, and Reranking](https://www.mayhemcode.com/2025/12/rag-implementation-guide-embedding.html)

### ベクトルDB
- [PostgreSQL vs Vector Database: Why PostgreSQL Wins (2025)](https://dbadataverse.com/poetry/2025/12/postgresql-beat-vector-databases-dba-perspective)
- [pgvector: Key Features, Tutorial, and Pros and Cons (2026 Guide)](https://www.instaclustr.com/education/vector-database/pgvector-key-features-tutorial-and-pros-and-cons-2026-guide/)
- [Supercharging Vector Search Performance with pgvector 0.8.0 on Aurora PostgreSQL](https://aws.amazon.com/blogs/database/supercharging-vector-search-performance-and-relevance-with-pgvector-0-8-0-on-amazon-aurora-postgresql/)

### Embeddingモデル
- [6 Best Code Embedding Models Compared: A Complete Guide](https://modal.com/blog/6-best-code-embedding-models-compared)
- [Jina Embeddings v4: Universal Embeddings for Multimodal Multilingual Retrieval](https://jina.ai/news/jina-embeddings-v4-universal-embeddings-for-multimodal-multilingual-retrieval/)
- [CodeXEmbed (Salesforce): Code Retrieval Model Family](https://www.marktechpost.com/2025/01/18/salesforce-ai-research-introduced-codexembed-sfr-embedding-code-a-code-retrieval-model-family-achieving-1-rank-on-coir-benchmark-and-supporting-12-programming-languages/)

### Nablarch
- [Nablarch 公式ドキュメント (6u3)](https://nablarch.github.io/docs/LATEST/doc/en/)
- [Nablarch GitHub Organization](https://github.com/nablarch)
- [Nablarch on Fintan](https://fintan.jp/en/page/1954/)
- [Nablarch Development Standard](https://fintan.jp/en/page/1658/)
- [nablarch-tools-for-ai (GitHub)](https://github.com/nablarch/nablarch-tools-for-ai)

### IDE統合
- [Enhance GitHub Copilot with RAG in VS Code](https://moimhossain.com/2025/03/19/enhance-github-copilot-with-rag-in-vs-code/)
- [RAG Extension Lab - GitHub Copilot Hands-on Labs](https://efesenerr.github.io/github-copilot-hands-on-labs/rag-extension-lab/)
- [About Building GitHub Copilot Extensions](https://docs.github.com/en/copilot/building-copilot-extensions/about-building-copilot-extensions)

### インフラ
- [RAG-based Architecture of Three Major Public Clouds: AWS, Azure, and GCP](https://medium.com/@cloudherowithai/rag-based-architecture-of-three-major-public-clouds-aws-azure-and-gcp-e2cf362fd1e0)
- [Comprehensive RAG Solution Architecture Guide for AWS](https://asmed.com/comprehensive-rag-solution-architecture-guide-for-aws-implementations/)
- [Azure AI Search RAG Tutorial 2025](https://www.pondhouse-data.com/blog/rag-with-azure-ai-search)
