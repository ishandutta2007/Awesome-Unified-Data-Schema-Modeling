# Awesome-Unified-Data-Schema-Modeling

## Top Unified Data Schema & Modeling Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Open Standards, Semantic Layers & Self-Hosted Metadata Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Unified Data Schema & Modeling**. These tools define how data is structured, named, and governed across systems—using open specifications like Elastic Common Schema (ECS), OpenTelemetry Semantic Conventions, CloudEvents, OpenLineage, and Open Data Contract Standard (ODCS) to create interoperability without vendor lock-in.

**Examples** include Elastic Common Schema, dbt Cloud, Snowflake, Databricks, Segment, RudderStack, Amundsen, DataHub, Atlan, Monte Carlo, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the specification and metadata layers**. **Elastic Common Schema (ECS)** is an open specification for field naming—and in April 2023, Elastic and OpenTelemetry announced their intention to converge ECS and OTel Semantic Conventions into a single standard maintained by OpenTelemetry . **CloudEvents** is a CNCF-graduated specification for describing event data in common formats across services and platforms . **OpenLineage** provides an open lineage specification with a JSON Schema and OpenAPI spec [citation:6]. **ODCS** is an Apache 2.0 data contract standard under the Linux Foundation AI & Data [citation:5]. The gap versus SaaS is **managed semantic layers and automated schema enforcement**—dbt Cloud and Snowflake provide governed metric definitions and schema evolution tooling, while open-source specifications provide the standards that tools implement.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[dbt Cloud](https://www.getdbt.com/)**  
  **Data transformation and semantic layer platform**—defines models, metrics, and schema transformations in code. **Pricing**: **Developer Free** (1 seat, 3,000 models/month); **Starter $100/user/month** (up to 5 seats, 15,000 models, 5,000 queried metrics) [citation:23][citation:30]. **Enterprise custom** (typically $200–$400/seat/month, 100,000 models, 20,000 queried metrics, SSO/SCIM/RBAC) [citation:23]. **Semantic Layer**: queried metrics incur additional charges beyond plan allocation [citation:23]. **Best for**: data teams wanting version-controlled SQL transformations and a governed semantic layer—accepting per-seat and per-model pricing.

- **[Snowflake](https://www.snowflake.com/)**  
  **Cloud data warehouse with schema evolution and governance**—**Standard $2.00/credit**, **Enterprise $3.00/credit**, **Business Critical $4.00/credit** in US East [citation:26]. **Virtual warehouses** bill per second with a **one-minute minimum** on start/resume [citation:26]. **AI Features** bill in separate **AI Credits** ($2.00 global, $2.20 regional) that do **not** receive capacity discounts [citation:26]. **Best for**: enterprises wanting a mature warehouse with strong schema governance—accepting credit-based consumption pricing.

- **[Databricks](https://www.databricks.com/)**  
  **Lakehouse platform with Unity Catalog for unified governance**—**SQL Serverless $0.70/DBU** (includes cloud instance cost), **SQL Classic $0.22/DBU**, **SQL Pro $0.55/DBU** [citation:11]. **Unity Catalog** provides centralized metadata, lineage, and access control across workspaces. **Best for**: teams wanting open formats (Delta Lake, Iceberg) with unified governance—accepting DBU-based pricing.

- **[Segment](https://segment.com/)**  
  **Customer data platform with tracking plans for schema enforcement**—**MTU-based pricing** (monthly tracked users, not events). **Free $0** (limited MTUs); **Team flat $120/month up to 10,000 MTUs**, then ~$11–$12 per additional 1,000 [citation:12]. **Example**: 50,000 MTUs = **$575/month** [citation:12]. **Tracking Plans** replace hand-kept event spreadsheets with validation code that stops typos from corrupting dashboards [citation:12]. **Best for**: product teams wanting schema governance for event data—accepting MTU-based pricing that tracks marketing reach if anonymous visitors are counted.

- **[RudderStack](https://www.rudderstack.com/)**  
  **Customer data platform with tracking plans and transformations**—**Free** (250K events/month); **Growth $265/month** (1M events); **Enterprise custom** [citation:13]. **Tracking Plans**: 1 plan/5 events on Free, unlimited plans/75 events on Growth, unlimited on Enterprise [citation:13]. **Transformations**: 5 on Free, 25 on Growth, unlimited on Enterprise [citation:13]. **Best for**: teams wanting warehouse-native CDP with schema governance—accepting event-based pricing.

- **[Atlan](https://atlan.com/)**  
  **Active metadata platform for data discovery and governance**—**no public pricing**; sales-negotiated. **Capabilities**: automatic crawling to register data assets, business glossary, lineage, and governance workflows. **Best for**: enterprises wanting metadata discovery and governance across multiple catalogs—accepting quote-based pricing.

- **[Monte Carlo](https://www.montecarlodata.com/)**  
  **Data observability with consumption-based credit pricing**—**no public per-credit price**; tiers (Start, Scale, Enterprise, Business Critical) differ in caps and features [citation:25]. **Consumption rates are public**: **Table Monitors 1.75 credits/day** for first 1,000 tables, sliding to **0.010 past 10,000**; **Query Performance Monitors flat 20 credits/day** [citation:25]. **Independent estimates**: real annual contracts **$50,000–$300,000+** [citation:25]. **Best for**: enterprises wanting automated data quality monitoring—accepting opaque per-credit pricing.

## Open-Source GitHub Projects

- **[Elastic Common Schema (ECS)](https://github.com/elastic/ecs)**  
  **Open specification for common fields in Elasticsearch**—defines a common set of fields for ingesting data, helping correlate logs, metrics, and security analytics . **Convergence with OpenTelemetry**: In April 2023, Elastic and OpenTelemetry announced their intention to converge ECS and OTel Semantic Conventions into a single standard maintained by OpenTelemetry . **Latest commit**: March 17, 2026—increased total fields limit from 2000 to 2500 . **Best for**: teams wanting a vendor-neutral field naming standard for observability data—accepting that ECS is converging with OTel SemConv.

- **[OpenTelemetry Semantic Conventions](https://github.com/open-telemetry/semantic-conventions)**  
  **Standard naming for spans, metrics, and attributes**—defines conventions for HTTP, database, messaging, RPC, and custom telemetry [citation:2]. **Naming rules**: lowercase, dot-namespaced (`service.version`), snake_case inside multi-word components (`http.response.status_code`); pluralize attributes only when holding several entities [citation:2]. **Stability**: v1.44.0—HTTP spans and duration metrics Stable; Generative AI moved to separate repository [citation:2]. **Best for**: teams instrumenting applications with OpenTelemetry wanting standardized attribute names—accepting that conventions are still evolving in some domains.

- **[CloudEvents](https://github.com/cloudevents/spec)**  
  **CNCF-graduated specification for describing event data**—common formats for interoperability across services, platforms, and systems . **Graduated**: CNCF sandbox May 2018, incubator Oct 2019, **graduated Jan 2024** . **Bindings**: AMQP, AVRO, HTTP, JSON, Kafka, MQTT, NATS, Protobuf, Webhook—all v1.0.2 . **SDKs**: C#/.NET, Kotlin, PHP . **Best for**: teams building event-driven architectures wanting a standard event envelope—accepting that not all producers generate CloudEvents by default.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)**  
  **Open lineage specification with JSON Schema and OpenAPI**—captures Run Events, Jobs, and Datasets with facets for extensibility [citation:6]. **Core concepts**: **Run Event** (observed state of a job run—START and COMPLETE/FAIL/ABORT required); **Job** (process definition consuming/producing datasets); **Dataset** (abstract data representation with unique name within datasource namespace) [citation:6]. **Facets**: Job, Dataset, Input, Output—custom facets use distinct prefixes to avoid collision [citation:6]. **Best for**: teams wanting vendor-neutral lineage capture—accepting that emitting lineage requires instrumenting jobs.

- **[Open Data Contract Standard (ODCS)](https://github.com/bitol-io/open-data-contract-standard)**  
  **Apache 2.0 data contract standard** under Linux Foundation AI & Data (graduated project)—machine-readable, version-controlled agreements between data producers and consumers [citation:5]. **Current version**: v3.2.0 "Peter Flook" [citation:5]. **Blocks**: **Fundamentals and Schema required**; Context, Data quality, Pricing, Infrastructure, Security, SLA, Team, Support, Authoritative definitions, Tags, Custom properties optional [citation:5]. **Infrastructure support**: Snowflake, BigQuery, Databricks, PostgreSQL, Kafka, S3, Apache Iceberg, SAP HANA, Exasol, Teradata [citation:5]. **Validation**: official JSON Schema published with every release; published at SchemaStore.org [citation:5]. **Best for**: teams wanting machine-readable data contracts with SLA and quality guarantees—accepting that adoption requires producer/consumer coordination.

- **[Amundsen](https://github.com/amundsen-io/amundsen)**  
  **Data discovery and metadata engine**—"Google search for data" using page-rank style search based on usage patterns . **Architecture**: frontend (Flask/React), search (Elasticsearch), metadata (Neo4j or Apache Atlas), databuilder (ingestion library), common, gremlin (Neptune), rds (relational backend) . **Connectors**: Amazon Athena, Redshift, BigQuery, Hive, PostgreSQL, Snowflake, dbt, Kafka Schema Registry, and more . **Lineage granularity**: scored **4** in a 2024 evaluation—but **no support for business lineage** [citation:21]. **Best for**: teams wanting usage-based data discovery with broad table connectors—accepting no business lineage visualization.

- **[DataHub](https://github.com/datahub-project/datahub)**  
  **Open-source AI data catalog** (Apache 2.0)—originally built at LinkedIn, powers data discovery at thousands of organizations [citation:15]. **Capabilities**: unified metadata graph, real-time streaming or batch ingestion, GraphQL/OpenAPI APIs, Python/Java SDKs, CLI tools [citation:15]. **Lineage granularity**: scored **3** in 2024 evaluation; **business glossary can be created and linked to technical lineage** [citation:21]. **Deployment**: Docker quickstart (8GB+ RAM), Kubernetes (Helm), or managed DataHub Cloud [citation:15]. **Best for**: teams wanting a developer-first metadata platform with rich APIs and active community—accepting operational complexity for self-hosting.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)**  
  **Open context layer for data and AI** (Apache 2.0)—**16,015 GitHub stars**, unified metadata store for discovery, collaboration, and governance [citation:22]. **Capabilities**: centralized metadata store, data quality rules, lineage, and **AI-agent access** via MCP server [citation:29]. **Version 1.12**: programmatic AI access, standardized data quality rules, GitHub Metadata Sink (beta) for version-controlled metadata [citation:29]. **Best for**: teams wanting a modern metadata platform with AI-agent integration—accepting that it is a younger project than DataHub.

### Additional Strong Open-Source Options

- **AsyncAPI** — Specification for describing event-driven APIs (5,354 GitHub stars)—defines channels, messages, and schemas for Kafka, MQTT, AMQP, WebSockets [citation:4]. **Best for**: teams wanting schema definitions for event-driven APIs alongside OpenAPI for REST.
- **Apache Avro** — Data serialization system with schema evolution support—schemas embedded in data, eliminating per-record overhead. **Best for**: teams needing schema evolution in streaming pipelines.
- **JSON Schema** — IETF draft specification for describing and validating JSON data—media type `application/schema+json` . **Best for**: teams needing JSON validation at API boundaries.

**Frameworks for building custom systems**: For **field naming standardization across observability signals**, **ECS** and **OpenTelemetry Semantic Conventions** provide converging standards—with ECS converging into OTel SemConv [citation:2]. For **event envelope standardization**, **CloudEvents** provides CNCF-graduated bindings across AMQP, Kafka, MQTT, HTTP, and more . For **lineage capture**, **OpenLineage** provides a JSON Schema and OpenAPI spec with facet extensibility [citation:6]. For **data contracts with SLA and quality guarantees**, **ODCS** provides a machine-readable YAML standard with JSON Schema validation [citation:5]. For **metadata discovery and cataloging**, **DataHub** and **OpenMetadata** provide unified metadata graphs with APIs and AI-agent access [citation:15][citation:22]. **No open-source specification provides managed schema enforcement**—dbt Cloud and Snowflake provide governed semantic layers and schema evolution tooling; open-source specifications provide the standards that tools implement.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Specifications vs. platforms are distinct**: **ECS**, **OpenTelemetry Semantic Conventions**, **CloudEvents**, **OpenLineage**, and **ODCS** are **open specifications**—they define standards that tools implement. **dbt Cloud**, **Snowflake**, and **Databricks** are **platforms** that provide governed semantic layers and schema enforcement. **DataHub**, **OpenMetadata**, and **Amundsen** are **metadata platforms** that implement these standards. These solve different problems and are often combined.
- **ECS is converging with OpenTelemetry**: In April 2023, Elastic and OpenTelemetry announced their intention to converge ECS and OTel Semantic Conventions into a single standard maintained by OpenTelemetry . Teams adopting ECS should track this convergence—the long-term standard will be OTel SemConv.
- **dbt Cloud pricing has hidden usage dimensions**: **Starter $100/user/month** includes 15,000 models and 5,000 queried metrics—beyond that, overage charges apply [citation:23]. **Semantic Layer queries** incur additional charges beyond plan allocation [citation:23]. **Enterprise typically $200–$400/seat/month** with 100,000 models [citation:23].
- **Segment's MTU pricing can surprise**: A 50,000-MTU app pays **$575/month**, not $120—the flat tier covers only 20% of usage [citation:12]. If most traffic is anonymous visitors who never log in, the MTU count tracks marketing reach, not customer count [citation:12].
- **Monte Carlo's per-credit price is not public**: Consumption rates are published (1.75 credits/day for first 1,000 table monitors), but **the dollar price per credit is not**—third-party estimates put annual contracts at **$50,000–$300,000+** [citation:25]. Compute your daily credit burn before the sales call [citation:25].
- **OpenMetadata is a younger project than DataHub**: 16,015 GitHub stars vs. DataHub's larger community—but it has active development and AI-agent integration [citation:22][citation:29]. Evaluate maturity against your requirements.

---

**Made for data architects, analytics engineers, and platform teams evaluating unified data schema and metadata infrastructure.**  
Let's make schema choices more open, standards-aware, and honestly scoped.
