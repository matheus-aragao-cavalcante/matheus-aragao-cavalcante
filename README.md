<!-- ===================================================== -->
<!--  PROFILE README · matheus-aragao-cavalcante           -->
<!--  Positioning: Senior Analytics Engineer               -->
<!--  Needs (already in the profile repo):                 -->
<!--   - assets/bi-dashboard.svg                           -->
<!--   - .github/workflows/snake.yml (writes the "output"  -->
<!--     branch used by the snake animation)               -->
<!-- ===================================================== -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:1B2838,100:F2C811&height=220&section=header&text=Matheus%20Arag%C3%A3o%20Cavalcante&fontSize=42&fontColor=FFFFFF&fontAlignY=36&animation=fadeIn&desc=Senior%20Analytics%20Engineer%20%E2%80%A2%20dbt%20%C2%B7%20Snowflake%20%C2%B7%20Databricks%20%C2%B7%20Microsoft%20Fabric&descSize=18&descAlignY=56" width="100%" alt="Matheus Aragão Cavalcante, Senior Analytics Engineer" />

<a href="https://github.com/DenverCoder1/readme-typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=F2C811&center=true&vCenter=true&width=720&lines=Senior+Analytics+Engineer;Raw+data+%E2%86%92+tested+dbt+models+%E2%86%92+trusted+metrics;dbt+%E2%80%A2+Snowflake+%E2%80%A2+Databricks+%E2%80%A2+Fabric+%E2%80%A2+SQL+%E2%80%A2+Python;Bronze+%E2%86%92+Silver+%E2%86%92+Gold+%E2%86%92+Business+Impact" alt="Typing SVG" />
</a>

<br/>

<a href="https://linkedin.com/in/matheusaragaocavalcante"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
<a href="https://portfolio-matheuss.netlify.app"><img src="https://img.shields.io/badge/Portfolio-F2C811?style=for-the-badge&logo=netlify&logoColor=black" alt="Portfolio"/></a>
<a href="mailto:matheus2002ac@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://komarev.com/ghpvc/?username=matheus-aragao-cavalcante&color=F2C811&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile views"/>

</div>

---

## ⚡ About Me

I build the layer between **raw operational data** and **decisions people can trust**: data models that are tested, documented, and version-controlled.

Across **5+ years** in data and BI roles, I have turned fragmented sources and manual workflows into governed analytical products. In my **current role** I consolidated **10+ operational sources** into a **Microsoft Fabric lakehouse** (Bronze → Silver → Gold with PySpark and SQL), defined reusable integration patterns, and modeled the KPIs behind **5 departments, 23 monitored initiatives, and 14 stakeholder groups**, reducing monthly manual reporting effort from approximately **20 hours to 1 hour**. Before that, I built ETL, BI, and automation for Finance, HR, and Sales on top of ERP (TOTVS, SAP, Conta Azul) and CRM data.

My open-source work brings software-engineering discipline to analytics: **dbt** models with data tests, unit tests, and contracts; metrics defined once in a **semantic layer**; CI on every push; and models that build on **DuckDB** or **PostgreSQL** at zero cost, with **Snowflake** and **Databricks** (Unity Catalog, Delta Lake) as cloud targets.

```sql
-- models/marts/whoami.sql  ·  grain: one row (me)
{{
    config(
        materialized = 'table',
        tags         = ['profile', 'open_to_work']
    )
}}

with experience as (
    select * from {{ ref('fct_career_experience') }}
),

skills as (
    select * from {{ ref('bridge_experience_skills') }}
)

select
    'Matheus Aragão Cavalcante'                            as full_name,
    'Senior Analytics Engineer'                            as role,
    'dbt · Snowflake · Databricks · Fabric · SQL · Python' as core_stack,
    'Raw sources → tested models → trusted metrics'        as focus,
    'Postgraduate in Data Engineering & AI (Xperiun)'      as currently_learning,
    'English (C2) · Portuguese (native)'                   as languages,
    'Remote & international roles'                         as open_to,
    count(distinct skills.skill_id)                        as skills_applied
from experience
inner join skills
    on experience.experience_id = skills.experience_id
where experience.business_impact > 0
  and experience.manual_work = 0
```

```yaml
# models/marts/_marts__models.yml
models:
  - name: whoami
    description: "One row. Tested on every push."
    columns:
      - name: role
        data_tests:
          - not_null
          - accepted_values:
              arguments:
                values: ['Senior Analytics Engineer']
```

---

## 📊 Impact at a Glance

<div align="center">

<img src="./assets/bi-dashboard.svg" width="100%" alt="Impact overview: monthly manual reporting effort from 20 hours to 1 hour, about 2 hours of manual timekeeping work eliminated per day, 10+ data sources, 14 stakeholder groups, 23 operational initiatives" />

| | | | |
|:---:|:---:|:---:|:---:|
| <img src="https://img.shields.io/badge/20h%20%E2%86%92%201h-Monthly%20Reporting%20Effort-3FB950?style=for-the-badge&labelColor=0D1117" alt="Monthly manual reporting effort reduced from approximately 20 hours to 1 hour" /> | <img src="https://img.shields.io/badge/10%2B-Sources%20Unified-3FB950?style=for-the-badge&labelColor=0D1117" alt="10+ operational sources unified in one lakehouse" /> | <img src="https://img.shields.io/badge/~2h%2Fday-Manual%20Processing%20Eliminated-3FB950?style=for-the-badge&labelColor=0D1117" alt="Approximately 2 hours of manual processing per day eliminated (API-based pipeline at Unichristus)" /> | <img src="https://img.shields.io/badge/40%2B-Reporting%20Cycles-3FB950?style=for-the-badge&labelColor=0D1117" alt="TOTVS commercial analyses across 40+ reporting cycles at Unichristus" /> |

</div>

---

## 🔄 What Runs on Every Push

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=15&duration=1800&pause=600&color=3FB950&background=0D1117&multiline=true&repeat=true&width=760&height=230&lines=%24+git+push+origin+main;%5BLINT%5D+++ruff+%2B+pytest+on+the+Python+extractors+%E2%9C%93;%5BDATA%5D+++deterministic+synthetic+sources+%E2%9C%93;%5BBRONZE%5D+dbt+run-operation+stage_landing+%E2%9C%93;%5BBUILD%5D++dbt+build+--target+ci+%28DuckDB%29+%E2%9C%93;%5BCOMPAT%5D+compile+for+Databricks+%2B+sqlglot+parse+%E2%9C%93;%3E%3E+All+checks+passed+%7C+dbt+docs+artifact+uploaded" alt="Terminal animation of the CI pipeline: lint, synthetic data, dbt build on DuckDB, Databricks compile check" />

<sub>The GitHub Actions pipeline behind the three projects detailed below.</sub>

</div>

---

## 🚀 Featured Projects

> **Ten open-source dbt repos.** The first three share one architecture and rebuild, with dbt on Databricks, the kinds of source I work with in real jobs: an **application database**, an **ERP**, and a **CRM**. The [other seven](#-more-open-source-dbt-projects) each solve one specific problem on Snowflake, Databricks, PostgreSQL, or Power BI. Every company and record in them is fictional and generated synthetically.

### 📱 Product Analytics · PostgreSQL → dbt → Databricks

Product teams ask the same questions every week: are new users activating, who comes back, and is revenue growing or leaking? This project answers them from the PostgreSQL database of a fictional freemium fitness app. A Python extractor lands incremental changes as Parquet, dbt models them through Bronze, Silver, and Gold, and the marts deliver **activation, DAU/WAU/MAU and stickiness, retention cohorts, trial-to-paid conversion, MRR movements, and churn**, with the headline metrics defined once in the semantic layer on top of tested marts.

```mermaid
flowchart LR
    SRC[("PostgreSQL<br/>app database")] -->|"Python · incremental"| LND["Parquet<br/>landing zone"]
    LND -->|"dbt"| STG["Bronze → Silver<br/>staging + tests"]
    STG --> GLD["Gold marts<br/>activation<br/>retention · MRR"]
    GLD --> USE["Consumers<br/>product analytics"]

    classDef src fill:#0D1117,stroke:#F2C811,color:#FFFFFF
    classDef gold fill:#F2C811,stroke:#B8960C,color:#000000
    class SRC src
    class GLD gold
```

<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square" alt="dbt" /> <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks" /> <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />

<a href="https://github.com/matheus-aragao-cavalcante/product-analytics-postgres-dbt-databricks"><img src="https://img.shields.io/badge/View%20repo-%E2%86%92-F2C811?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="View repository: product-analytics-postgres-dbt-databricks" /></a>

---

### 🏭 ERP Analytics · Odoo → dbt → Databricks

Finance and operations need one version of the truth for cash and stock. This project extracts a fictional wholesale distributor from **Odoo Community ERP** through its external API and models the full order-to-cash cycle: **AR aging, gross margin at cost of sale, inventory days of supply and stockouts, ABC (Pareto) classification, and working capital (DSO, DIO, DPO, cash conversion cycle)**. It is the open-source version of the ERP data work I did in production with TOTVS and Conta Azul.

```mermaid
flowchart LR
    SRC[("Odoo ERP<br/>external API")] -->|"Python · incremental"| LND["Parquet<br/>landing zone"]
    LND -->|"dbt"| STG["Bronze → Silver<br/>staging + tests"]
    STG --> GLD["Gold marts<br/>order-to-cash<br/>AR · inventory"]
    GLD --> USE["Consumers<br/>finance + ops<br/>DSO · DIO · DPO"]

    classDef src fill:#0D1117,stroke:#F2C811,color:#FFFFFF
    classDef gold fill:#F2C811,stroke:#B8960C,color:#000000
    class SRC src
    class GLD gold
```

<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square" alt="dbt" /> <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks" /> <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" /> <img src="https://img.shields.io/badge/Odoo-714B67?style=flat-square&logo=odoo&logoColor=white" alt="Odoo" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />

<a href="https://github.com/matheus-aragao-cavalcante/erp-analytics-odoo-dbt-databricks"><img src="https://img.shields.io/badge/View%20repo-%E2%86%92-F2C811?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="View repository: erp-analytics-odoo-dbt-databricks" /></a>

---

### 💼 Revenue Analytics · HubSpot → dbt → Databricks

Sales leaders need to know whether the pipeline will hit the number before the quarter ends. This project pulls a fictional B2B SaaS company from the **HubSpot free CRM** API and models the lifecycle funnel (lead → MQL → sales-qualified lead → opportunity → customer): **stage conversion and time-in-stage, win rate, sales cycle, pipeline coverage against quota, weighted forecast, and sales velocity**. It is the modern take on the CRM financial reporting I built early in my career.

```mermaid
flowchart LR
    SRC[("HubSpot CRM<br/>API")] -->|"Python · incremental"| LND["Parquet<br/>landing zone"]
    LND -->|"dbt"| STG["Bronze → Silver<br/>+ snapshots"]
    STG --> GLD["Gold marts<br/>funnel · pipeline<br/>win rate"]
    GLD --> USE["Consumers<br/>sales + RevOps<br/>forecast"]

    classDef src fill:#0D1117,stroke:#F2C811,color:#FFFFFF
    classDef gold fill:#F2C811,stroke:#B8960C,color:#000000
    class SRC src
    class GLD gold
```

<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square" alt="dbt" /> <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks" /> <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" /> <img src="https://img.shields.io/badge/HubSpot-FF7A59?style=flat-square&logo=hubspot&logoColor=white" alt="HubSpot" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />

<a href="https://github.com/matheus-aragao-cavalcante/revenue-analytics-hubspot-dbt-databricks"><img src="https://img.shields.io/badge/View%20repo-%E2%86%92-F2C811?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="View repository: revenue-analytics-hubspot-dbt-databricks" /></a>

---

### 🧰 What these three repos ship with

| Layer | What it shows |
|:---|:---|
| 📥 **Ingestion** | Python extractors with incremental watermarks, retries, and typed Parquet schemas as the landing contract |
| 🧱 **Modeling** | Staging → intermediate → marts (dimensions and facts), incremental models (merge on Databricks, delete+insert on DuckDB), snapshots, adapter-portable SQL |
| 🧪 **Quality** | Key and relationship tests, reconciliation tests, dbt unit tests, enforced contracts on the core marts |
| 📏 **Metrics** | MetricFlow semantic models and metrics, plus a metric catalog in plain business language |
| ⚙️ **Runtime** | DuckDB for local development and CI at zero cost · Databricks Free Edition (Unity Catalog, Delta Lake) as the cloud target |
| 🚀 **CI/CD** | GitHub Actions on every push · Databricks Asset Bundle job for orchestration |

---

### 📚 More open-source dbt projects

| Project | What it solves | Stack |
|:---|:---|:---|
| [**Hotel Revenue Analytics**](https://github.com/matheus-aragao-cavalcante/hotel-revenue-analytics-dbt) | One `metrics.yml` generates the semantic layers for MetricFlow, Snowflake, Databricks, and Power BI, so RevPAR has one definition everywhere | dbt · PostgreSQL · DuckDB |
| [**Semantic Model as Code**](https://github.com/matheus-aragao-cavalcante/semantic-model-as-code-powerbi-dbt) | A Power BI model in PBIP/TMDL, reviewed in pull requests and checked in CI by a linter with 27 rules | dbt · Power BI · DAX |
| [**Usage Billing Reconciliation**](https://github.com/matheus-aragao-cavalcante/usage-billing-postgres-dbt) | Prices 346K usage events with temporal price keys and matches them to invoices; finds $28.7K of net leakage | dbt · PostgreSQL 18 |
| [**Manufacturing OEE**](https://github.com/matheus-aragao-cavalcante/manufacturing-oee-dbt-databricks) | Assigns every lost production hour to a cause, with OEE defined as a Unity Catalog metric view | dbt · Databricks · Lakeflow |
| [**Marketplace Analytics**](https://github.com/matheus-aragao-cavalcante/marketplace-analytics-dbt-snowflake) | Applies the fee and seller tier valid on each order date; surfaces a 36.6% refund rate hidden behind a 5% total | dbt · Snowflake |
| [**Warehouse FinOps**](https://github.com/matheus-aragao-cavalcante/warehouse-finops-dbt-snowflake) | Turns hourly metering into a daily review queue of idle compute, ranked by idle credits | dbt · Snowflake |
| [**Payments Reconciliation**](https://github.com/matheus-aragao-cavalcante/payments-reconciliation-dbt-snowflake) | Matches payouts to bank entries through late corrections and voids; replaying a batch gives the same answer | dbt · Snowflake |

<sub>All figures come from synthetic datasets. Snowflake and Databricks are deployment targets; CI builds on DuckDB or PostgreSQL.</sub>

---

### 🏗️ Microsoft Fabric Lakehouse Platform · current role (production)

The production platform behind my current role: an end-to-end **Microsoft Fabric** lakehouse that integrates **10+ heterogeneous sources** (REST APIs, Apps Script endpoints, Azure APIs, and spreadsheets) and processes them with **PySpark** and **SQL** across a **Medallion Architecture**, delivering governed, analysis-ready datasets.

- 📉 Monthly manual reporting effort reduced from approximately **20 hours to 1 hour**
- 🧱 Standardized, reusable ingestion and modeling patterns from Bronze to Gold
- 🗺️ Serves Power BI semantic models, APIs, and GeoJSON geospatial apps for 14 stakeholder groups

```mermaid
flowchart LR
    SRC["10+ sources<br/>REST · Azure<br/>Apps Script<br/>Sheets"] -->|"Pipelines · Notebooks"| B[("🥉 Bronze<br/>raw ingestion")]
    B -->|"PySpark"| S[("🥈 Silver<br/>cleansed +<br/>conformed")]
    S -->|"SQL · modeling"| G[("🥇 Gold<br/>business-ready")]
    G --> P["Power BI<br/>semantic models"]
    G --> W["React / Next.js<br/>apps + APIs"]
    G --> GEO["GeoJSON<br/>geospatial apps"]

    classDef bronze fill:#CD7F32,stroke:#8B5A2B,color:#FFFFFF
    classDef silver fill:#C0C0C0,stroke:#808080,color:#000000
    classDef gold fill:#F2C811,stroke:#B8960C,color:#000000
    classDef serve fill:#0D1117,stroke:#F2C811,color:#FFFFFF
    class B bronze
    class S silver
    class G gold
    class SRC,P,W,GEO serve
```

<img src="https://img.shields.io/badge/Microsoft%20Fabric-117865?style=flat-square" alt="Microsoft Fabric" /> <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="PySpark" /> <img src="https://img.shields.io/badge/SQL-336791?style=flat-square" alt="SQL" /> <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square" alt="Delta Lake" /> <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square" alt="Power BI" /> <img src="https://img.shields.io/badge/REST%20APIs-0D1117?style=flat-square" alt="REST APIs" />

<sub>🔒 Built as employer work, so the source code is private.</sub>

---

### 💳 AuroraStore · Payment Gateway Routing (Power BI)

Most Brazilian online stores push every payment through one gateway, yet each gateway prices Pix, credit, and debit differently. Using **25,728 orders** from a fictional e-commerce (Jan 2025 to Sep 2026), I compared four no-monthly-fee gateways (Asaas, Mercado Pago, Inter PJ, and InfinitePay) at their standard public fees and simulated a routing rule that sends each order to the cheapest gateway for its payment method and ticket size. The repo ships the Power BI report, the DAX measures, and the dataset.

<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square" alt="Power BI" /> <img src="https://img.shields.io/badge/DAX-0D1117?style=flat-square" alt="DAX" /> <img src="https://img.shields.io/badge/Financial%20Analysis-3FB950?style=flat-square" alt="Financial Analysis" /> <img src="https://img.shields.io/badge/Scenario%20Simulation-1B2838?style=flat-square" alt="Scenario Simulation" />

<a href="https://github.com/matheus-aragao-cavalcante/AuroraStore"><img src="https://img.shields.io/badge/View%20repo-%E2%86%92-F2C811?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="View repository: AuroraStore" /></a>

---

**Also built**

- 🤖 **BI reporting automation** with n8n, APIs, webhooks, and GitLab CI/CD: 60% fewer refresh, validation, and communication steps.
- 🖥️ **Analytical web platform** in TypeScript (React / Next.js) with REST API data, embedded dashboards, KPI cards, and interactive analytical pages.

<p align="left">
  <a href="https://portfolio-matheuss.netlify.app"><img src="https://img.shields.io/badge/See%20all%20case%20studies-%E2%86%92%20Portfolio-F2C811?style=for-the-badge&labelColor=0D1117" alt="See all case studies in my portfolio" /></a>
</p>

---

## 🛠️ Tech Stack

**🧱 Analytics Engineering**

<img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge" alt="dbt" /> <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge" alt="SQL" /> <img src="https://img.shields.io/badge/Data%20Modeling-0D1117?style=for-the-badge" alt="Data Modeling" /> <img src="https://img.shields.io/badge/Semantic%20Layer-1B2838?style=for-the-badge" alt="Semantic Layer" /> <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB" />

**⚙️ Lakehouse & Cloud**

<img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" alt="Snowflake" /> <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks" /> <img src="https://img.shields.io/badge/Unity%20Catalog-1B3139?style=for-the-badge&logo=databricks&logoColor=FF3621" alt="Unity Catalog" /> <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=for-the-badge" alt="Delta Lake" /> <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="PySpark" /> <img src="https://img.shields.io/badge/Microsoft%20Fabric-117865?style=for-the-badge" alt="Microsoft Fabric" /> <img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud" />

**📊 BI & Semantic Models**

<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge" alt="Power BI" /> <img src="https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&labelColor=0D1117" alt="DAX" /> <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge" alt="Power Query" /> <img src="https://img.shields.io/badge/Looker%20Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white" alt="Looker Studio" />

**🐍 Languages & Databases**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />

**🔁 CI/CD, Orchestration & Automation**

<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" /> <img src="https://img.shields.io/badge/GitLab%20CI%2FCD-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab CI/CD" /> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" /> <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" /> <img src="https://img.shields.io/badge/REST%20APIs-0D1117?style=for-the-badge" alt="REST APIs" /> <img src="https://img.shields.io/badge/Apps%20Script-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Apps Script" />

**💻 Analytical Apps**

<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" /> <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/GeoJSON-0D1117?style=for-the-badge" alt="GeoJSON" />

---

## 💼 Experience

### Senior Analytics Engineer

**City Hall of Fortaleza** · 08/2025 – Present<br/>
<sub>official title: Senior IT Analyst</sub>

- Designed and evolved an end-to-end data and geospatial analytics platform on Microsoft Fabric, integrating 10+ heterogeneous data sources across operational systems, REST APIs, spreadsheets, and cloud sources into governed medallion lakehouse datasets serving 14 stakeholder groups.
- Engineered reusable ETL/ELT pipelines using SQL, Python, PySpark, Azure Data Factory, and PostgreSQL, reducing monthly manual reporting effort from approximately 20 hours to 1 hour.
- Built reusable analytical datasets and Power BI semantic models, translating business and software development requirements into standardized KPIs across 23 operational initiatives.
- Modularized data transformations using dbt, Databricks, and Snowflake, improving model maintainability and traceability between source systems, transformation logic, and business KPIs.

**Skills:** SQL · Python · PySpark · Microsoft Fabric · Data Modeling · Semantic Models · Power BI · DAX · Power Query · ETL/ELT · PostgreSQL · REST APIs · Git · GeoJSON · dbt · Databricks · Snowflake · React · Next.js · Azure Data Factory

### Business Intelligence Analyst

**Unichristus** · 12/2024 – 08/2025

- Developed ETL pipelines integrating fragmented data across 6 business areas into standardized analytical datasets, reusable data models, and consistent KPI definitions.
- Designed analytical models for revenue, cost, payback, and workforce metrics, delivering financial analytics for 20+ stakeholders, HR dashboards supporting 100+ hires, and TOTVS commercial analyses across 40+ reporting cycles.
- Engineered an API-based data ingestion pipeline using Python, Google Sheets, and Apps Script, replacing manual timekeeping transcription and eliminating approximately 2 hours of manual processing per day.
- Integrated TOTVS ERP with operational systems and redesigned BPMN workflows across enrollment, customer reception, and telephone sales, translating business processes into integrated digital solutions.

**Skills:** SQL · Python · Data Modeling · ETL · Looker Studio · TOTVS ERP · REST APIs · Apps Script · Google Sheets · BPMN

### Data Analyst

**ALECE** · 05/2024 – 11/2024

- Built analytical models and operational dashboards using Power BI, Excel, and Google Sheets, enabling leadership to monitor 20+ weekly agendas, operational priorities, and demand backlogs.
- Implemented standardized data collection, transformation, and validation workflows, replacing manual sequential processing with near-real-time visibility into incoming requests and delivery status.
- Structured fragmented operational records into standardized analytical datasets, establishing data quality rules for filtering, categorization, validation, and recurring management reporting.
- Redesigned manual information management workflows into repeatable data processing and reporting routines, reducing operational dependencies on manual consolidation and improving information availability for decision-makers.

**Skills:** Power BI · DAX · Data Modeling · Data Quality · ETL · Excel · KPI Reporting · Operational Analytics

### Earlier roles

| Role | Organization | Period | Focus |
|:---|:---|:---:|:---|
| **Data Analyst** | Javé Yirê Serviços | 04/2023 – 05/2024 | Conta Azul ERP data (payables, inventory, purchasing) modeled in Power BI · ~40% less manual data entry |
| **Data Analyst — BI & Data Integration** | Confidential Company (NDA) | 08/2022 – 04/2023 | ETL across TOTVS, SAP, and other ERPs into standardized datasets · ~70% less manual consolidation · 80% less data preparation time |
| **BI Analyst** | Radiology Technicians' Union of Ceará | 11/2021 – 08/2022 | Financial reporting from CRM and spreadsheet data · ~70% less manual processing |

---

## 🎓 Education & Certifications

- 🎓 **Postgraduate Program in Data Engineering and AI** — Xperiun *(2026 – Present)*
- 🎓 **Technologist Degree in Systems Analysis and Development** — Descomplica *(2024 – 2026)*
- 🎓 **Residency Program in Full Stack Development** — State University of Ceará *(2024 – 2025)*
- 🎓 **Bachelor's Degree in Business Administration** — Federal University of Ceará *(2021 – 2025)*

**Certifications:** Databricks with Spark (Xperiun, 2026) · Lakehouse with Microsoft Fabric (Microsoft, 2026) · Cloud Data Engineering (Xperiun, 2026) · Data Engineering on Google Cloud Platform (Coursera, 2026) · Google Data Analytics Specialization (Google, 2024)

**Languages:** English, full professional proficiency (EF SET 85/100, C2) · Portuguese, native

---

## 📈 GitHub Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=matheus-aragao-cavalcante&starting_year=2021&hide_border=true&background=0D1117&ring=F2C811&fire=F2C811&currStreakLabel=F2C811&sideLabels=C9D1D9&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E&stroke=30363D" alt="GitHub streak" />

<br/><br/>

<!-- Requires the snake GitHub Action (.github/workflows/snake.yml) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/matheus-aragao-cavalcante/matheus-aragao-cavalcante/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/matheus-aragao-cavalcante/matheus-aragao-cavalcante/output/github-snake.svg" />
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/matheus-aragao-cavalcante/matheus-aragao-cavalcante/output/github-snake-dark.svg" />
</picture>

</div>

---

## 🤝 Let's Connect

I'm open to **remote and international Analytics Engineering roles**. If your team needs someone who owns the path **from raw source to trusted metric**, with tests, documentation, and CI along the way, let's talk.

<div align="center">

<a href="https://linkedin.com/in/matheusaragaocavalcante"><img src="https://img.shields.io/badge/Connect%20on-LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
<a href="https://portfolio-matheuss.netlify.app"><img src="https://img.shields.io/badge/Explore%20my-Portfolio-F2C811?style=for-the-badge&logo=netlify&logoColor=black&labelColor=0D1117" alt="Portfolio"/></a>
<a href="mailto:matheus2002ac@gmail.com"><img src="https://img.shields.io/badge/Send%20an-Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:F2C811,45:1B2838,100:0D1117&height=120&section=footer" width="100%" alt="Footer" />

</div>
