![Awesome Unified Data Schema & Modeling Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗂️ Awesome Unified Data Schema & Modeling

## Top Unified Data Schema, Semantic Layer & Metadata Management Ecosystem

**Curated List of SaaS Data Platforms & Open-Source GitHub Projects**  
*Focused on Open Data Standards, Semantic Layers, Data Contracts & Self-Hosted Metadata Catalogs*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Unified Data Schema & Modeling**. These tools define how data is structured, named, and governed across modern data stacks—using open specifications like Elastic Common Schema (ECS), OpenTelemetry Semantic Conventions, CloudEvents, OpenLineage, and Open Data Contract Standard (ODCS) to create interoperability without vendor lock-in.

**Examples** include Elastic Common Schema, dbt Cloud, Snowflake, Databricks, Segment, RudderStack, Amundsen, DataHub, Atlan, Monte Carlo, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the specification and metadata layers**. **Elastic Common Schema (ECS)** is an open specification for field naming—and in April 2023, Elastic and OpenTelemetry announced their intention to converge ECS and OTel Semantic Conventions into a single standard maintained by OpenTelemetry . **CloudEvents** is a CNCF-graduated specification for describing event data in common formats across services and platforms . **OpenLineage** provides an open lineage specification with a JSON Schema and OpenAPI spec [citation:6]. **ODCS** is an Apache 2.0 data contract standard under the Linux Foundation AI & Data [citation:5]. The gap versus SaaS is **managed semantic layers and automated schema enforcement**—dbt Cloud and Snowflake provide governed metric definitions and schema evolution tooling, while open-source specifications provide the standards that tools implement.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 🌐 Sector Overview & Market Dynamics

The global data modeling, metadata management, and semantic layer market is estimated at **$12B–$18B+ annually** and growing rapidly as enterprises adopt AI-ready data architectures. The sector is **moderately fragmented**: cloud data platforms (Databricks, Snowflake) anchor storage and governance, while specialized tools (dbt Cloud, Atlan, Monte Carlo) and open-source specifications (OTel, OpenLineage, ODCS) compete across transformation, cataloging, and observability.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Databricks](https://www.databricks.com/)** | Lakehouse platform with Unity Catalog for unified metadata, lineage, and access control. | Starts at $0.22/DBU (SQL Classic) | 14-day free trial (full platform) + Community Edition (15GB cluster) | $62B valuation ($3B+ ARR) | Teams wanting open formats (Delta Lake, Iceberg) with unified governance |
| **[Snowflake](https://www.snowflake.com/)** | Cloud data warehouse with schema evolution, time travel, and centralized governance. | Starts at $2.00/credit (Standard, US East) | 30-day free trial with $400 in credits, no CC required | $55B+ market cap ($3.6B+ ARR) | Enterprises wanting a mature warehouse with strong schema governance |
| **[dbt Cloud](https://www.getdbt.com/)** | Data transformation and semantic layer platform—defines models, metrics, and schema transformations in code. | Starts at $100/user/mo (Starter) | Developer Free: 1 seat, 3,000 models/mo | $4.2B valuation | Data teams wanting version-controlled SQL transformations and a governed semantic layer |
| **[Segment](https://segment.com/)** | Customer data platform with Tracking Plans for automated event schema enforcement. | Starts at $120/mo (Team, up to 10,000 MTUs) | Free forever: up to 1,000 MTUs/mo, 2 sources | $3.2B acquisition (Twilio) | Product teams wanting schema governance for event data |
| **[Monte Carlo](https://www.montecarlodata.com/)** | Data observability platform with automated schema change detection and table/query monitors. | Starts at ~$50,000/yr (est. entry annual contract) | 14-day guided POC trial (sales-assisted) | $1.6B valuation | Enterprises wanting automated data quality and schema monitoring |
| **[Atlan](https://atlan.com/)** | Active metadata platform for data discovery, business glossary, lineage, and governance workflows. | Starts at ~$36,000/yr (est. entry annual contract) | 14-day guided demo / POC trial (sales-assisted) | $750M valuation | Enterprises wanting metadata discovery and governance across multiple catalogs |
| **[RudderStack](https://www.rudderstack.com/)** | Warehouse-native customer data platform with tracking plans and JavaScript/Python transformations. | Starts at $265/mo (Growth, 1M events) | Free forever: 250K events/mo, 1 tracking plan, 5 transformations | $200M+ valuation | Teams wanting warehouse-native CDP with schema governance |

## 🧩 Open-Source GitHub Projects

- **[Cube](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  **Universal semantic layer for building data applications** (Apache 2.0)—centralizes data modeling, access control, and caching across BI tools, AI agents, and embedded analytics. **Best for**: teams wanting a headless semantic layer with GraphQL, SQL, and REST APIs.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  **Open context layer for data and AI** (Apache 2.0)—unified metadata store for discovery, collaboration, and governance. **Capabilities**: centralized metadata store, data quality rules, lineage, and **AI-agent access** via MCP server. **Best for**: teams wanting a modern metadata platform with AI-agent integration.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  **Open-source data transformation framework** (Apache 2.0)—enables analytics engineers to transform data in warehouses using modular SQL, version control, and schema tests. **Best for**: teams wanting code-first SQL modeling and automated schema testing.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  **Open-source AI data catalog** (Apache 2.0)—originally built at LinkedIn, powers data discovery at thousands of organizations. **Capabilities**: unified metadata graph, real-time streaming or batch ingestion, GraphQL/OpenAPI APIs, Python/Java SDKs, CLI tools, and business glossary linked to technical lineage. **Best for**: teams wanting a developer-first metadata platform with rich APIs and active community.

- **[CloudEvents](https://github.com/cloudevents/spec)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudevents/spec?style=social&color=white)](https://github.com/cloudevents/spec/stargazers)  
  **CNCF-graduated specification for describing event data**—common formats for interoperability across services, platforms, and systems. **Bindings**: AMQP, AVRO, HTTP, JSON, Kafka, MQTT, NATS, Protobuf, Webhook—all v1.0.2. **Best for**: teams building event-driven architectures wanting a standard event envelope.

- **[Amundsen](https://github.com/amundsen-io/amundsen)** [![GitHub_Stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  **Data discovery and metadata engine**—"Google search for data" using page-rank style search based on usage patterns. **Connectors**: Amazon Athena, Redshift, BigQuery, Hive, PostgreSQL, Snowflake, dbt, Kafka Schema Registry, and more. **Best for**: teams wanting usage-based data discovery with broad table connectors.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  **Open lineage specification with JSON Schema and OpenAPI**—captures Run Events, Jobs, and Datasets with facets for extensibility. **Best for**: teams wanting vendor-neutral lineage capture across data pipelines.

- **[Open Data Contract Standard (ODCS)](https://github.com/bitol-io/open-data-contract-standard)** [![GitHub_Stars](https://img.shields.io/github/stars/bitol-io/open-data-contract-standard?style=social&color=white)](https://github.com/bitol-io/open-data-contract-standard/stargazers)  
  **Apache 2.0 data contract standard** under Linux Foundation AI & Data (graduated project)—machine-readable, version-controlled agreements between data producers and consumers with official JSON Schema validation. **Best for**: teams wanting machine-readable data contracts with SLA and quality guarantees.

- **[Elastic Common Schema (ECS)](https://github.com/elastic/ecs)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/ecs?style=social&color=white)](https://github.com/elastic/ecs/stargazers)  
  **Open specification for common fields in Elasticsearch**—defines a common set of fields for ingesting data, helping correlate logs, metrics, and security analytics. Converging with OpenTelemetry Semantic Conventions. **Best for**: teams wanting a vendor-neutral field naming standard for observability data.

- **[OpenTelemetry Semantic Conventions](https://github.com/open-telemetry/semantic-conventions)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/semantic-conventions?style=social&color=white)](https://github.com/open-telemetry/semantic-conventions/stargazers)  
  **Standard naming for spans, metrics, and attributes**—defines conventions for HTTP, database, messaging, RPC, and custom telemetry. **Best for**: teams instrumenting applications with OpenTelemetry wanting standardized attribute names.

### Additional Strong Open-Source Options

- **AsyncAPI** — Specification for describing event-driven APIs (5,354 GitHub_Stars)—defines channels, messages, and schemas for Kafka, MQTT, AMQP, WebSockets [citation:4]. **Best for**: teams wanting schema definitions for event-driven APIs alongside OpenAPI for REST.
- **Apache Avro** — Data serialization system with schema evolution support—schemas embedded in data, eliminating per-record overhead. **Best for**: teams needing schema evolution in streaming pipelines.
- **JSON Schema** — IETF draft specification for describing and validating JSON data—media type `application/schema+json` . **Best for**: teams needing JSON validation at API boundaries.

**Frameworks for building custom systems**: For **field naming standardization across observability signals**, **ECS** and **OpenTelemetry Semantic Conventions** provide converging standards—with ECS converging into OTel SemConv [citation:2]. For **event envelope standardization**, **CloudEvents** provides CNCF-graduated bindings across AMQP, Kafka, MQTT, HTTP, and more . For **lineage capture**, **OpenLineage** provides a JSON Schema and OpenAPI spec with facet extensibility [citation:6]. For **data contracts with SLA and quality guarantees**, **ODCS** provides a machine-readable YAML standard with JSON Schema validation [citation:5]. For **metadata discovery and cataloging**, **DataHub** and **OpenMetadata** provide unified metadata graphs with APIs and AI-agent access [citation:15][citation:22]. **No open-source specification provides managed schema enforcement**—dbt Cloud and Snowflake provide governed semantic layers and schema evolution tooling; open-source specifications provide the standards that tools implement.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Specifications vs. platforms are distinct**: **ECS**, **OpenTelemetry Semantic Conventions**, **CloudEvents**, **OpenLineage**, and **ODCS** are **open specifications**—they define standards that tools implement. **dbt Cloud**, **Snowflake**, and **Databricks** are **platforms** that provide governed semantic layers and schema enforcement. **DataHub**, **OpenMetadata**, and **Amundsen** are **metadata platforms** that implement these standards. These solve different problems and are often combined.
- **ECS is converging with OpenTelemetry**: In April 2023, Elastic and OpenTelemetry announced their intention to converge ECS and OTel Semantic Conventions into a single standard maintained by OpenTelemetry . Teams adopting ECS should track this convergence—the long-term standard will be OTel SemConv.
- **dbt Cloud pricing has hidden usage dimensions**: **Starter $100/user/month** includes 15,000 models and 5,000 queried metrics—beyond that, overage charges apply [citation:23]. **Semantic Layer queries** incur additional charges beyond plan allocation [citation:23]. **Enterprise typically $200–$400/seat/month** with 100,000 models [citation:23].
- **Segment's MTU pricing can surprise**: A 50,000-MTU app pays **$575/month**, not $120—the flat tier covers only 20% of usage [citation:12]. If most traffic is anonymous visitors who never log in, the MTU count tracks marketing reach, not customer count [citation:12].
- **Monte Carlo's per-credit price is not public**: Consumption rates are published (1.75 credits/day for first 1,000 table monitors), but **the dollar price per credit is not**—third-party estimates put annual contracts at **$50,000–$300,000+** [citation:25]. Compute your daily credit burn before the sales call [citation:25].
- **OpenMetadata is a younger project than DataHub**: 16,015 GitHub_Stars vs. DataHub's larger community—but it has active development and AI-agent integration [citation:22][citation:29]. Evaluate maturity against your requirements.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Unified-Data-Schema-Modeling&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Unified-Data-Schema-Modeling&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Unified Data Schema & Modeling**! If you find this curated list helpful, please **star**, **fork**, and **share** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)

---

**Made for data architects, analytics engineers, and platform teams evaluating unified data schema and metadata infrastructure.**  
Let's make schema choices more open, standards-aware, and honestly scoped.
