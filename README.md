# Awesome Dashboards & Visualization

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of open-source dashboard and data-visualization tools **like Grafana** — observability and monitoring, BI and data exploration, dashboards as code, charting libraries, and no-code databases.

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Observability & monitoring dashboards](#observability--monitoring-dashboards)
- [BI & data exploration](#bi--data-exploration)
- [Dashboards as code & data apps](#dashboards-as-code--data-apps)
- [Charting libraries](#charting-libraries)
- [No-code databases & spreadsheet UIs](#no-code-databases--spreadsheet-uis)
- [Archived / inactive](#archived--inactive)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## Observability & monitoring dashboards

Grafana-style dashboards for metrics, logs, and traces.

- [Grafana](https://grafana.com/) ![](https://shvyac.github.io/b/grafana/grafana.svg) - The reference point: composable dashboards over Prometheus, Loki, Elasticsearch, InfluxDB, Postgres, and many more data sources. ([GitHub](https://github.com/grafana/grafana))
- [Perses](https://perses.dev/) ![](https://shvyac.github.io/b/perses/perses.svg) - CNCF sandbox dashboard tool with dashboards-as-code (Prometheus, Tempo, Loki, Pyroscope). ([GitHub](https://github.com/perses/perses))
- [Netdata](https://www.netdata.cloud/) ![](https://shvyac.github.io/b/netdata/netdata.svg) - Zero-config, per-second real-time monitoring with built-in dashboards and ML anomaly detection. ([GitHub](https://github.com/netdata/netdata))
- [SigNoz](https://signoz.io/) ![](https://shvyac.github.io/b/SigNoz/signoz.svg) - OpenTelemetry-native platform for logs, metrics, and traces in one UI (APM, dashboards, alerts), plus a SigNoz MCP server for AI agents. ([GitHub](https://github.com/SigNoz/signoz))
- [OpenObserve](https://openobserve.ai/) ![](https://shvyac.github.io/b/openobserve/openobserve.svg) - Single-binary observability platform (logs, metrics, traces, RUM) with built-in dashboards; Datadog / Splunk / Elastic alternative. ([GitHub](https://github.com/openobserve/openobserve))
- [Kibana](https://www.elastic.co/kibana) ![](https://shvyac.github.io/b/elastic/kibana.svg) - Visualization and dashboards for Elasticsearch data. ([GitHub](https://github.com/elastic/kibana))
- [OpenSearch Dashboards](https://docs.opensearch.org/latest/dashboards/) ![](https://shvyac.github.io/b/opensearch-project/OpenSearch-Dashboards.svg) - Open-source visualization UI for OpenSearch (Apache 2.0 fork of Kibana). ([GitHub](https://github.com/opensearch-project/OpenSearch-Dashboards))
- [HyperDX / ClickStack](https://clickhouse.com/clickstack) ![](https://shvyac.github.io/b/ClickHouse/ClickStack.svg) - ClickHouse + OpenTelemetry observability: logs, metrics, traces, session replay, and dashboards. HyperDX is now the UI of ClickHouse's ClickStack; the repository moved from hyperdxio/hyperdx to ClickHouse/ClickStack. ([GitHub](https://github.com/ClickHouse/ClickStack))
- [Uptrace](https://uptrace.dev/) ![](https://shvyac.github.io/b/uptrace/uptrace.svg) - OpenTelemetry-native APM on ClickHouse: traces, metrics, and logs with dashboards and alerts; self-hosted or cloud. ([GitHub](https://github.com/uptrace/uptrace))
- [Coroot](https://coroot.com/) ![](https://shvyac.github.io/b/coroot/coroot.svg) - eBPF-based APM with predefined dashboards, SLO alerting, and AI root-cause analysis. ([GitHub](https://github.com/coroot/coroot))
- [Apache SkyWalking](https://skywalking.apache.org/) ![](https://shvyac.github.io/b/apache/skywalking.svg) - APM and distributed tracing with topology maps and dashboards. ([GitHub](https://github.com/apache/skywalking))
- [Apache HertzBeat](https://hertzbeat.apache.org/) ![](https://shvyac.github.io/b/apache/hertzbeat.svg) - Agentless real-time monitoring with dashboards, alerting, and status pages. ([GitHub](https://github.com/apache/hertzbeat))
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) ![](https://shvyac.github.io/b/louislam/uptime-kuma.svg) - Self-hosted uptime monitoring with a clean dashboard and public status pages.
- [SiteWatcher](https://github.com/NikKurkov/sitewatcher) ![](https://shvyac.github.io/b/NikKurkov/sitewatcher.svg) - Self-hosted website monitoring dashboard with response-time history, TLS and domain expiry checks, and public status pages.
- [Gatus](https://github.com/TwiN/gatus) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/TwiN/gatus.svg) - Developer-oriented, self-hosted health dashboard and status page; endpoints and conditions are defined in YAML, with alerting.
- [Grafana Dashboards for Kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/dotdc/grafana-dashboards-kubernetes.svg) - A set of modern, ready-to-import Grafana dashboards for Kubernetes (kube-state-metrics, node-exporter).

---

## BI & data exploration

Connect a database, write SQL or point-and-click, and share dashboards.

- [Apache Superset](https://superset.apache.org/) ![](https://shvyac.github.io/b/apache/superset.svg) - Full-featured open-source BI: SQL Lab, 40+ chart types, and dashboards over most SQL databases. ([GitHub](https://github.com/apache/superset))
- [Metabase](https://www.metabase.com/) ![](https://shvyac.github.io/b/metabase/metabase.svg) - Easy-to-use BI and embedded analytics; question builder for non-SQL users. ([GitHub](https://github.com/metabase/metabase))
- [Redash](https://redash.io/) ![](https://shvyac.github.io/b/getredash/redash.svg) - Write SQL queries, visualize results, and assemble shareable dashboards. ([GitHub](https://github.com/getredash/redash))
- [DataEase](https://dataease.io/) ![](https://shvyac.github.io/b/dataease/dataease.svg) - Open-source BI positioned as a Tableau alternative (ECharts-based, popular in China). ([GitHub](https://github.com/dataease/dataease))
- [Lightdash](https://www.lightdash.com/) ![](https://shvyac.github.io/b/lightdash/lightdash.svg) - Agentic BI on top of your dbt project; metrics defined in code, with AI agents for self-serve analytics. ([GitHub](https://github.com/lightdash/lightdash))
- [Rill](https://www.rilldata.com/) ![](https://shvyac.github.io/b/rilldata/rill.svg) - Fast DuckDB / ClickHouse-powered BI dashboards defined as code, built for both humans and AI agents. ([GitHub](https://github.com/rilldata/rill))
- [Wren AI](https://getwren.ai/) ![](https://shvyac.github.io/b/Canner/WrenAI.svg) - GenBI agent: natural-language questions to governed SQL, charts, and dashboards over 20+ data sources via a semantic/context layer, with MCP access. ([GitHub](https://github.com/Canner/WrenAI))
- [Chartbrew](https://chartbrew.com/) ![](https://shvyac.github.io/b/chartbrew/chartbrew.svg) - Live dashboards and client reports from APIs, SQL, and NoSQL databases. ([GitHub](https://github.com/chartbrew/chartbrew))
- [DataGear](https://github.com/datageartech/datagear) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/datageartech/datagear.svg) - Data visualization and analytics platform for freely building data dashboards (Java; ECharts-based charts).
- [D-Tale](https://github.com/man-group/dtale) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/man-group/dtale.svg) - Web UI for viewing and analyzing pandas DataFrames from Jupyter or a Python session (Flask + React), by Man Group.

---

## Dashboards as code & data apps

Build dashboards with Python, SQL, or Markdown instead of a GUI.

- [Streamlit](https://streamlit.io/) ![](https://shvyac.github.io/b/streamlit/streamlit.svg) - Turn Python scripts into shareable data apps in minutes (part of Snowflake). ([GitHub](https://github.com/streamlit/streamlit))
- [Dash](https://dash.plotly.com/) ![](https://shvyac.github.io/b/plotly/dash.svg) - Python framework for analytical dashboards built on Plotly.js and React. ([GitHub](https://github.com/plotly/dash))
- [Panel](https://panel.holoviz.org/) ![](https://shvyac.github.io/b/holoviz/panel.svg) - HoloViz data-exploration and web-app framework for Python; dashboards from Bokeh, Plotly, Matplotlib, and Jupyter notebooks. ([GitHub](https://github.com/holoviz/panel))
- [marimo](https://marimo.io/) ![](https://shvyac.github.io/b/marimo-team/marimo.svg) - Reactive Python notebook stored as pure Python, with SQL cells and UI widgets; run any notebook as an interactive app or dashboard, or export it to WebAssembly. ([GitHub](https://github.com/marimo-team/marimo))
- [Vizro](https://vizro.readthedocs.io/) ![](https://shvyac.github.io/b/mckinsey/vizro.svg) - Low-code toolkit (by McKinsey) for Dash-based dashboards via config; reached v1.0 in 2026. ([GitHub](https://github.com/mckinsey/vizro))
- [H2O Wave](https://wave.h2o.ai/) ![](https://shvyac.github.io/b/h2oai/wave.svg) - Realtime web apps and dashboards in pure Python or R. ([GitHub](https://github.com/h2oai/wave))
- [Evidence](https://evidence.dev/) ![](https://shvyac.github.io/b/evidence-dev/evidence.svg) - BI as code: reports and dashboards from SQL + Markdown. ([GitHub](https://github.com/evidence-dev/evidence))
- [SQLPage](https://sql-page.com/) ![](https://shvyac.github.io/b/sqlpage/SQLPage.svg) - SQL-only data app builder: write SQL queries and get a web UI with charts, tables, cards, forms, and uptime trackers (PostgreSQL, MySQL, SQLite, SQL Server). ([GitHub](https://github.com/sqlpage/SQLPage))
- [Observable Framework](https://observablehq.github.io/framework/) ![](https://shvyac.github.io/b/observablehq/framework.svg) - Static-site generator for data apps and dashboards (JavaScript front end, any-language data loaders). ([GitHub](https://github.com/observablehq/framework))
- [Briefer](https://briefer.cloud/) ![](https://shvyac.github.io/b/briefercloud/briefer.svg) - Notion-like notebooks and dashboards in one place (SQL + Python); no commits since August 2025. ([GitHub](https://github.com/briefercloud/briefer))

---

## Charting libraries

Building blocks for custom visualizations.

- [D3.js](https://d3js.org/) ![](https://shvyac.github.io/b/d3/d3.svg) - The low-level foundation for bespoke data visualization with SVG, Canvas, and HTML. ([GitHub](https://github.com/d3/d3))
- [Apache ECharts](https://echarts.apache.org/) ![](https://shvyac.github.io/b/apache/echarts.svg) - Powerful interactive charting library with a huge chart catalog. ([GitHub](https://github.com/apache/echarts))
- [Chart.js](https://www.chartjs.org/) ![](https://shvyac.github.io/b/chartjs/Chart.js.svg) - Simple, lightweight HTML5 canvas charts. ([GitHub](https://github.com/chartjs/Chart.js))
- [uPlot](https://github.com/leeoniya/uPlot) ![](https://shvyac.github.io/b/leeoniya/uPlot.svg) - Small, very fast Canvas chart for time series, lines, areas, OHLC, and bars; handles large datasets with a tiny footprint.
- [Plotly.js](https://plotly.com/javascript/) ![](https://shvyac.github.io/b/plotly/plotly.js.svg) - Interactive charting library behind Plotly and Dash; WebGL for large data. ([GitHub](https://github.com/plotly/plotly.js))
- [Plotly.py](https://plotly.com/python/) ![](https://shvyac.github.io/b/plotly/plotly.py.svg) - Interactive graphing library for Python and Jupyter. ([GitHub](https://github.com/plotly/plotly.py))
- [Recharts](https://recharts.github.io/) ![](https://shvyac.github.io/b/recharts/recharts.svg) - Composable chart components for React, built on D3. ([GitHub](https://github.com/recharts/recharts))
- [Vega-Lite](https://vega.github.io/vega-lite/) ![](https://shvyac.github.io/b/vega/vega-lite.svg) - Concise JSON grammar of interactive graphics. ([GitHub](https://github.com/vega/vega-lite))
- [Perspective](https://perspective-dev.github.io/) ![](https://shvyac.github.io/b/perspective-dev/perspective.svg) - WebAssembly data-visualization and pivot-table component for large and streaming datasets (Rust / C++ engine, Apache Arrow, DuckDB); JavaScript, Python, and Jupyter. ([GitHub](https://github.com/perspective-dev/perspective))

---

## No-code databases & spreadsheet UIs

Browse and edit database tables in a spreadsheet-like UI, with views, forms, auto-generated APIs, and increasingly an MCP server so AI assistants can query and update the data.

- [NocoDB](https://nocodb.com/) ![](https://shvyac.github.io/b/nocodb/nocodb.svg) - Spreadsheet UI over new or existing PostgreSQL / MySQL / SQL Server databases; grid, form, kanban, calendar and Gantt views, dashboards, REST APIs, and a built-in MCP server (record tools in the Community Edition). ([GitHub](https://github.com/nocodb/nocodb))
- [Baserow](https://baserow.io/) ![](https://shvyac.github.io/b/baserow/baserow.svg) - Open-source Airtable alternative on PostgreSQL with an application builder, automations, dashboards, and a built-in MCP server. ([GitHub](https://github.com/baserow/baserow))
- [Teable](https://teable.ai/) ![](https://shvyac.github.io/b/teableio/teable.svg) - PostgreSQL-native "AI spreadsheet" built for large tables, with an AI agent and app builder. ([GitHub](https://github.com/teableio/teable))
- [NocoBase](https://www.nocobase.com/) ![](https://shvyac.github.io/b/nocobase/nocobase.svg) - Plugin-based AI + no-code platform for building business systems (CRM, ERP, internal tools) on your data. ([GitHub](https://github.com/nocobase/nocobase))
- [Directus](https://directus.io/) ![](https://shvyac.github.io/b/directus/directus.svg) - Turns any SQL database into instant REST/GraphQL APIs plus an admin app with insights dashboards. ([GitHub](https://github.com/directus/directus))
- [Grist](https://www.getgrist.com/) ![](https://shvyac.github.io/b/gristlabs/grist-core.svg) - Relational spreadsheet with Python formulas, linked widgets, and charts; self-hostable grist-core. ([GitHub](https://github.com/gristlabs/grist-core))
- [APITable](https://apitable.com/) ![](https://shvyac.github.io/b/apitable/apitable.svg) - API-oriented collaborative database with embeddable views (AITable.ai is the hosted service). ([GitHub](https://github.com/apitable/apitable))

---

## Archived / inactive

Kept for reference; no longer maintained.

- [Hygieia](https://github.com/hygieia/hygieia) ![](https://shvyac.github.io/b/hygieia/hygieia.svg) - Capital One's DevOps pipeline dashboard (archived).

---

## Related lists

- [hal9ai/awesome-dataviz](https://github.com/hal9ai/awesome-dataviz) ![](https://shvyac.github.io/b/hal9ai/awesome-dataviz.svg) - Data visualization libraries and resources.
- [thenaturalist/awesome-business-intelligence](https://github.com/thenaturalist/awesome-business-intelligence) ![](https://shvyac.github.io/b/thenaturalist/awesome-business-intelligence.svg) - BI tools.
- [adriannovegil/awesome-observability](https://github.com/adriannovegil/awesome-observability) ![](https://shvyac.github.io/b/adriannovegil/awesome-observability.svg) - Observability tools and resources.
- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - Self-hosted software in general.
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - The Awesome meta-list.

---

## Contributing

Contributions welcome — open a pull request to add a tool, fix a broken link, or suggest a category.

Prefer **durable official / project URLs**, short blurbs, and actively maintained open-source projects. Add a ⭐ star badge for GitHub projects and note when a project is archived. Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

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
