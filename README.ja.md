# Awesome Dashboards & Visualization（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

**Grafana のような**オープンソースのダッシュボード・可視化ツールを集めたキュレーションリスト。監視・オブザーバビリティ、BI・データ探索、コードで作るダッシュボード、チャートライブラリ、ノーコードデータベースに分けて紹介します。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [オブザーバビリティ・監視ダッシュボード](#オブザーバビリティ監視ダッシュボード)
- [BI・データ探索](#biデータ探索)
- [コードで作るダッシュボード・データアプリ](#コードで作るダッシュボードデータアプリ)
- [チャートライブラリ](#チャートライブラリ)
- [ノーコードデータベース・スプレッドシート UI](#ノーコードデータベーススプレッドシート-ui)
- [アーカイブ・非アクティブ](#アーカイブ非アクティブ)
- [関連リスト](#関連リスト)
- [コントリビュート](#コントリビュート)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## オブザーバビリティ・監視ダッシュボード

メトリクス・ログ・トレース向けの Grafana 型ダッシュボード。

- [Grafana](https://grafana.com/) ![](https://shvyac.github.io/b/grafana/grafana.svg) - 比較の基準。Prometheus、Loki、Elasticsearch、InfluxDB、Postgres など多数のデータソースを組み合わせて可視化できるダッシュボード。 ([GitHub](https://github.com/grafana/grafana))
- [Perses](https://perses.dev/) ![](https://shvyac.github.io/b/perses/perses.svg) - CNCF Sandbox のダッシュボードツール。Dashboard-as-Code に対応（Prometheus、Tempo、Loki、Pyroscope）。 ([GitHub](https://github.com/perses/perses))
- [Netdata](https://www.netdata.cloud/) ![](https://shvyac.github.io/b/netdata/netdata.svg) - 設定不要で毎秒更新のリアルタイム監視。ダッシュボードと機械学習による異常検知を内蔵。 ([GitHub](https://github.com/netdata/netdata))
- [SigNoz](https://signoz.io/) ![](https://shvyac.github.io/b/SigNoz/signoz.svg) - OpenTelemetry ネイティブ。ログ・メトリクス・トレースを1つの UI で扱える（APM、ダッシュボード、アラート）。AI エージェント向けの SigNoz MCP サーバーも提供。 ([GitHub](https://github.com/SigNoz/signoz))
- [OpenObserve](https://openobserve.ai/) ![](https://shvyac.github.io/b/openobserve/openobserve.svg) - シングルバイナリのオブザーバビリティ基盤（ログ・メトリクス・トレース・RUM）。ダッシュボード内蔵で Datadog／Splunk／Elastic の代替。 ([GitHub](https://github.com/openobserve/openobserve))
- [Kibana](https://www.elastic.co/kibana) ![](https://shvyac.github.io/b/elastic/kibana.svg) - Elasticsearch のデータ向け可視化・ダッシュボード。 ([GitHub](https://github.com/elastic/kibana))
- [OpenSearch Dashboards](https://docs.opensearch.org/latest/dashboards/) ![](https://shvyac.github.io/b/opensearch-project/OpenSearch-Dashboards.svg) - OpenSearch 用のオープンソース可視化 UI（Kibana から派生した Apache 2.0 版）。 ([GitHub](https://github.com/opensearch-project/OpenSearch-Dashboards))
- [HyperDX / ClickStack](https://clickhouse.com/clickstack) ![](https://shvyac.github.io/b/ClickHouse/ClickStack.svg) - ClickHouse + OpenTelemetry のオブザーバビリティ。ログ・メトリクス・トレース・セッションリプレイ・ダッシュボード。HyperDX は現在 ClickHouse の ClickStack の UI となり、リポジトリは hyperdxio/hyperdx から ClickHouse/ClickStack に移転。 ([GitHub](https://github.com/ClickHouse/ClickStack))
- [Uptrace](https://uptrace.dev/) ![](https://shvyac.github.io/b/uptrace/uptrace.svg) - ClickHouse ベースの OpenTelemetry ネイティブ APM。トレース・メトリクス・ログをダッシュボードとアラートで扱える。セルフホストまたはクラウド。 ([GitHub](https://github.com/uptrace/uptrace))
- [Coroot](https://coroot.com/) ![](https://shvyac.github.io/b/coroot/coroot.svg) - eBPF ベースの APM。定義済みダッシュボード、SLO アラート、AI による根本原因分析。 ([GitHub](https://github.com/coroot/coroot))
- [Apache SkyWalking](https://skywalking.apache.org/) ![](https://shvyac.github.io/b/apache/skywalking.svg) - トポロジーマップとダッシュボードを備えた APM・分散トレーシング。 ([GitHub](https://github.com/apache/skywalking))
- [Apache HertzBeat](https://hertzbeat.apache.org/) ![](https://shvyac.github.io/b/apache/hertzbeat.svg) - エージェント不要のリアルタイム監視。ダッシュボード、アラート、ステータスページ付き。 ([GitHub](https://github.com/apache/hertzbeat))
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) ![](https://shvyac.github.io/b/louislam/uptime-kuma.svg) - セルフホストの死活監視。見やすいダッシュボードと公開ステータスページ。
- [SiteWatcher](https://github.com/NikKurkov/sitewatcher) ![](https://shvyac.github.io/b/NikKurkov/sitewatcher.svg) - セルフホスト型のウェブサイト監視ダッシュボード。応答時間の履歴、TLS 証明書とドメイン登録の有効期限チェック、公開ステータスページに対応。
- [Gatus](https://github.com/TwiN/gatus) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/TwiN/gatus.svg) - 開発者向けのセルフホスト型ヘルスダッシュボード兼ステータスページ。エンドポイントと条件を YAML で定義し、アラートにも対応。
- [Grafana Dashboards for Kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/dotdc/grafana-dashboards-kubernetes.svg) - Kubernetes 向けの、そのままインポートできるモダンな Grafana ダッシュボード集（kube-state-metrics、node-exporter）。

---

## BI・データ探索

DB に接続し、SQL かクリック操作でグラフを作ってダッシュボードを共有するツール。

- [Apache Superset](https://superset.apache.org/) ![](https://shvyac.github.io/b/apache/superset.svg) - 本格的なオープンソース BI。SQL Lab、40 種類以上のチャート、主要 SQL DB 向けダッシュボード。 ([GitHub](https://github.com/apache/superset))
- [Metabase](https://www.metabase.com/) ![](https://shvyac.github.io/b/metabase/metabase.svg) - 使いやすさ重視の BI と埋め込み分析。SQL を書かない人向けのクエリビルダー付き。 ([GitHub](https://github.com/metabase/metabase))
- [Redash](https://redash.io/) ![](https://shvyac.github.io/b/getredash/redash.svg) - SQL を書いて結果を可視化し、共有ダッシュボードにまとめる。 ([GitHub](https://github.com/getredash/redash))
- [DataEase](https://dataease.io/) ![](https://shvyac.github.io/b/dataease/dataease.svg) - Tableau の代替を目指すオープンソース BI（ECharts ベース、中国で普及）。 ([GitHub](https://github.com/dataease/dataease))
- [Lightdash](https://www.lightdash.com/) ![](https://shvyac.github.io/b/lightdash/lightdash.svg) - dbt プロジェクトの上に構築するエージェント型 BI。メトリクスをコードで定義し、AI エージェントでセルフサービス分析。 ([GitHub](https://github.com/lightdash/lightdash))
- [Rill](https://www.rilldata.com/) ![](https://shvyac.github.io/b/rilldata/rill.svg) - DuckDB／ClickHouse で動く高速 BI。ダッシュボードをコードで定義し、人間と AI エージェントの両方に対応。 ([GitHub](https://github.com/rilldata/rill))
- [Wren AI](https://getwren.ai/) ![](https://shvyac.github.io/b/Canner/WrenAI.svg) - GenBI エージェント。自然言語の質問を、セマンティック／コンテキスト層を介して 20 種以上のデータソース上の SQL・チャート・ダッシュボードに変換。MCP 対応。 ([GitHub](https://github.com/Canner/WrenAI))
- [Chartbrew](https://chartbrew.com/) ![](https://shvyac.github.io/b/chartbrew/chartbrew.svg) - API、SQL、NoSQL DB からライブダッシュボードやレポートを作成。 ([GitHub](https://github.com/chartbrew/chartbrew))
- [DataGear](https://github.com/datageartech/datagear) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/datageartech/datagear.svg) - データ可視化分析プラットフォーム。ECharts ベースのチャートで自由にデータダッシュボードを作成（Java 製）。
- [D-Tale](https://github.com/man-group/dtale) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/man-group/dtale.svg) - pandas の DataFrame を Jupyter や Python セッションからブラウザ上で閲覧・分析できるツール（Flask + React）。Man Group 製。

---

## コードで作るダッシュボード・データアプリ

GUI ではなく Python・SQL・Markdown でダッシュボードを作るフレームワーク。

- [Streamlit](https://streamlit.io/) ![](https://shvyac.github.io/b/streamlit/streamlit.svg) - Python スクリプトを数分で共有可能なデータアプリにする（Snowflake 傘下）。 ([GitHub](https://github.com/streamlit/streamlit))
- [Dash](https://dash.plotly.com/) ![](https://shvyac.github.io/b/plotly/dash.svg) - Plotly.js と React ベースの Python 分析ダッシュボードフレームワーク。 ([GitHub](https://github.com/plotly/dash))
- [Panel](https://panel.holoviz.org/) ![](https://shvyac.github.io/b/holoviz/panel.svg) - HoloViz の Python 向けデータ探索・Web アプリフレームワーク。Bokeh、Plotly、Matplotlib、Jupyter ノートブックからダッシュボードを作成。 ([GitHub](https://github.com/holoviz/panel))
- [marimo](https://marimo.io/) ![](https://shvyac.github.io/b/marimo-team/marimo.svg) - 純粋な Python ファイルとして保存されるリアクティブ Python ノートブック。SQL セルや UI ウィジェットを備え、ノートブックをそのまま対話型アプリ・ダッシュボードとして実行したり WebAssembly に書き出したりできる。 ([GitHub](https://github.com/marimo-team/marimo))
- [Vizro](https://vizro.readthedocs.io/) ![](https://shvyac.github.io/b/mckinsey/vizro.svg) - McKinsey 製のローコードツールキット。設定ファイルで Dash ベースのダッシュボードを作成。2026 年に v1.0 に到達。 ([GitHub](https://github.com/mckinsey/vizro))
- [H2O Wave](https://wave.h2o.ai/) ![](https://shvyac.github.io/b/h2oai/wave.svg) - Python または R だけでリアルタイム Web アプリとダッシュボードを作成。 ([GitHub](https://github.com/h2oai/wave))
- [Evidence](https://evidence.dev/) ![](https://shvyac.github.io/b/evidence-dev/evidence.svg) - BI-as-code。SQL と Markdown でレポートやダッシュボードを作る。 ([GitHub](https://github.com/evidence-dev/evidence))
- [SQLPage](https://sql-page.com/) ![](https://shvyac.github.io/b/sqlpage/SQLPage.svg) - SQL だけで書けるデータアプリビルダー。SQL クエリからチャート・表・カード・フォーム・稼働状況トラッカーを持つ Web UI を生成（PostgreSQL、MySQL、SQLite、SQL Server）。 ([GitHub](https://github.com/sqlpage/SQLPage))
- [Observable Framework](https://observablehq.github.io/framework/) ![](https://shvyac.github.io/b/observablehq/framework.svg) - データアプリ・ダッシュボード向けの静的サイトジェネレーター（フロントは JavaScript、データ取得は任意の言語）。 ([GitHub](https://github.com/observablehq/framework))
- [Briefer](https://briefer.cloud/) ![](https://shvyac.github.io/b/briefercloud/briefer.svg) - Notion 風のノートブックとダッシュボードを一体化（SQL＋Python）。2025 年 8 月以降コミットなし。 ([GitHub](https://github.com/briefercloud/briefer))

---

## チャートライブラリ

独自の可視化を作るための部品。

- [D3.js](https://d3js.org/) ![](https://shvyac.github.io/b/d3/d3.svg) - SVG、Canvas、HTML で自由な可視化を作るための低レベルな基盤。 ([GitHub](https://github.com/d3/d3))
- [Apache ECharts](https://echarts.apache.org/) ![](https://shvyac.github.io/b/apache/echarts.svg) - 豊富なチャート種類を持つ高機能なインタラクティブチャートライブラリ。 ([GitHub](https://github.com/apache/echarts))
- [Chart.js](https://www.chartjs.org/) ![](https://shvyac.github.io/b/chartjs/Chart.js.svg) - シンプルで軽量な HTML5 Canvas チャート。 ([GitHub](https://github.com/chartjs/Chart.js))
- [uPlot](https://github.com/leeoniya/uPlot) ![](https://shvyac.github.io/b/leeoniya/uPlot.svg) - 時系列・折れ線・面・OHLC・棒グラフ向けの小型で非常に高速な Canvas チャート。大量データも軽量に描画。
- [Plotly.js](https://plotly.com/javascript/) ![](https://shvyac.github.io/b/plotly/plotly.js.svg) - Plotly と Dash の中核となるチャートライブラリ。大量データには WebGL を使用。 ([GitHub](https://github.com/plotly/plotly.js))
- [Plotly.py](https://plotly.com/python/) ![](https://shvyac.github.io/b/plotly/plotly.py.svg) - Python・Jupyter 向けインタラクティブグラフライブラリ。 ([GitHub](https://github.com/plotly/plotly.py))
- [Recharts](https://recharts.github.io/) ![](https://shvyac.github.io/b/recharts/recharts.svg) - D3 ベースの React 用チャートコンポーネント。 ([GitHub](https://github.com/recharts/recharts))
- [Vega-Lite](https://vega.github.io/vega-lite/) ![](https://shvyac.github.io/b/vega/vega-lite.svg) - インタラクティブなグラフを簡潔な JSON 文法で記述。 ([GitHub](https://github.com/vega/vega-lite))
- [Perspective](https://perspective-dev.github.io/) ![](https://shvyac.github.io/b/perspective-dev/perspective.svg) - 大規模・ストリーミングデータ向けの WebAssembly 製可視化・ピボットテーブルコンポーネント（Rust / C++ エンジン、Apache Arrow、DuckDB）。JavaScript・Python・Jupyter に対応。 ([GitHub](https://github.com/perspective-dev/perspective))

---

## ノーコードデータベース・スプレッドシート UI

データベースのテーブルをスプレッドシート感覚で閲覧・編集できるツール。ビュー、フォーム、自動生成 API に加え、AI アシスタントからデータを検索・更新できる MCP サーバーを備えるものが増えている。

- [NocoDB](https://nocodb.com/) ![](https://shvyac.github.io/b/nocodb/nocodb.svg) - 新規または既存の PostgreSQL / MySQL / SQL Server をスプレッドシート UI で扱える。グリッド・フォーム・カンバン・カレンダー・ガントのビュー、ダッシュボード、REST API、MCP サーバーを内蔵（Community Edition はレコード操作ツールのみ）。 ([GitHub](https://github.com/nocodb/nocodb))
- [Baserow](https://baserow.io/) ![](https://shvyac.github.io/b/baserow/baserow.svg) - PostgreSQL ベースのオープンソース Airtable 代替。アプリビルダー、オートメーション、ダッシュボード、MCP サーバーを内蔵。 ([GitHub](https://github.com/baserow/baserow))
- [Teable](https://teable.ai/) ![](https://shvyac.github.io/b/teableio/teable.svg) - 大規模テーブルに強い PostgreSQL ネイティブの「AI スプレッドシート」。AI エージェントとアプリビルダー付き。 ([GitHub](https://github.com/teableio/teable))
- [NocoBase](https://www.nocobase.com/) ![](https://shvyac.github.io/b/nocobase/nocobase.svg) - 手元のデータ上に業務システム（CRM・ERP・社内ツール）を組み立てる、プラグイン型の AI + ノーコード基盤。 ([GitHub](https://github.com/nocobase/nocobase))
- [Directus](https://directus.io/) ![](https://shvyac.github.io/b/directus/directus.svg) - 任意の SQL データベースから REST / GraphQL API と管理画面（Insights ダッシュボード付き）を即座に生成。 ([GitHub](https://github.com/directus/directus))
- [Grist](https://www.getgrist.com/) ![](https://shvyac.github.io/b/gristlabs/grist-core.svg) - Python 数式、連動ウィジェット、チャートを備えたリレーショナル・スプレッドシート。grist-core でセルフホスト可能。 ([GitHub](https://github.com/gristlabs/grist-core))
- [APITable](https://apitable.com/) ![](https://shvyac.github.io/b/apitable/apitable.svg) - API 指向のコラボレーション型データベース。ビューを埋め込み可能（ホスト版は AITable.ai）。 ([GitHub](https://github.com/apitable/apitable))

---

## アーカイブ・非アクティブ

参考として残しているが、メンテナンスは終了。

- [Hygieia](https://github.com/hygieia/hygieia) ![](https://shvyac.github.io/b/hygieia/hygieia.svg) - Capital One 製の DevOps パイプラインダッシュボード（アーカイブ済み）。

---

## 関連リスト

- [hal9ai/awesome-dataviz](https://github.com/hal9ai/awesome-dataviz) ![](https://shvyac.github.io/b/hal9ai/awesome-dataviz.svg) - データ可視化ライブラリとリソース。
- [thenaturalist/awesome-business-intelligence](https://github.com/thenaturalist/awesome-business-intelligence) ![](https://shvyac.github.io/b/thenaturalist/awesome-business-intelligence.svg) - BI ツール。
- [adriannovegil/awesome-observability](https://github.com/adriannovegil/awesome-observability) ![](https://shvyac.github.io/b/adriannovegil/awesome-observability.svg) - オブザーバビリティのツールとリソース。
- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - セルフホスト可能なソフトウェア全般。
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - Awesome リストのメタリスト。

---

## コントリビュート

追加・リンク切れ修正・カテゴリ提案などのプルリクエストを歓迎します。

**公式／プロジェクトの恒久的な URL**、短い説明、活発にメンテナンスされているオープンソースプロジェクトを優先してください。GitHub プロジェクトには ⭐ バッジを付け、アーカイブ済みのものは注記してください。可能なら `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
