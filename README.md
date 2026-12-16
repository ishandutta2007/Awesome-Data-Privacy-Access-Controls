# Awesome-Data-Privacy-Access-Controls

## Top Data Privacy & Access Controls Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Fine-Grained Data Access Control (ABAC/RBAC/ReBAC), Privacy Engineering & DSAR Automation, Dynamic PII Redaction, Data Privacy Vaults & Zero-Trust Database Proxies*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Privacy & Access Controls**. These tools enforce purpose-based and attribute-based access policies (ABAC/ReBAC), automate GDPR/CCPA/DPDP Right-to-Erasure and consent workflows, intercept SQL/LLM traffic for dynamic PII redaction and tokenization, and maintain immutable audit trails across cloud warehouses, operational databases, and AI pipelines.



**Examples** include Palantir Data Privacy Controls, Immuta, Privacera, BigID, OneTrust, Skyflow, Nightfall AI, Cyral, Securiti, and Transcend (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for privacy engineering & DSAR automation (`Fides`, `Klaro!`, `Orejime`), policy-as-code & fine-grained authorization (`Open Policy Agent (OPA)`, `OpenFGA`, `Cerbos`, `Casbin`, `Cedar Policy`, `Apache Ranger`), PII discovery, redaction & LLM guardrails (`Microsoft Presidio`, `LLM Guard`, `Piicatcher`), and database anonymization & secret/key vaults (`PostgreSQL Anonymizer`, `Greenmask`, `OpenBao`, `Unity Catalog OSS`) — ideal for privacy engineers, security architects, and data governance teams building sovereign privacy and access control stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Data Privacy Controls (Foundry)](https://palantir.com)** | Enterprise data governance and privacy suite enforcing purpose-based access controls, sensitivity markings, dynamic row/column masking, and cryptographic audit trails across operational data. | Discovery packages from **£50,000–£250,000+** (UK G-Cloud); enterprise contracts scale by compute seconds. | **Developer / Builder tier** (`build.palantir.com`): capped at **5 users** and **50 Ontology object types**; no self-serve enterprise free trial. | **~$420B–$430B** market cap (**~$7.29B** TTM revenue) |
| **[OneTrust](https://onetrust.com)** | Enterprise Trust Intelligence platform uniting privacy compliance automation, universal consent management, DSAR fulfillment, AI governance, and third-party risk management. | Starts at **$10,000/year** minimum annual platform contract (plus 20–40% first-year onboarding). | **Free standalone tools** only (basic cookie banner gallery & CCPA opt-out notice builder); **14-day / scoped sales sandbox** upon demo request. | **$4.5B** valuation (**$500M** ARR) |
| **[Securiti (Data Command Center)](https://securiti.ai)** | Unified data security, privacy, governance, and AI posture platform automating DSPM, DSR fulfillment, consent orchestration, and LLM data firewall controls. | AI Security/Firewall tiers start at **$199/month** (Pro); companion utility apps from **$10/month**; enterprise platform custom-quoted. | **Free Forever AI Security tier**: capped at **1,000 requests/month** and **7-day log retention**; enterprise PoC scoped via sales. | **$1.725B** acquisition by Veeam (**~$75M+** est. ARR) |
| **[BigID](https://bigid.com)** | AI-augmented data intelligence platform specializing in automated PII/PHI sensitive data discovery, classification, data minimization, and privacy regulation compliance. | Baseline discovery packages start around **$25,000–$35,000/year** (AWS Marketplace foundational listings up to ~$175,000/year). | **Guided PoC only** (typically **14–30 days** scoped to a single data source or initial AI/privacy assessment); no self-serve free tier. | **$1B+** valuation (**$100M+** ARR) |
| **[Immuta](https://immuta.com)** | Cloud data security and dynamic access control platform automating attribute-based policies (ABAC), dynamic data masking, and real-time query auditing across Snowflake, Databricks, BigQuery, and Redshift. | Starts around **£2,500/user/year** (access users) and **£8,000/user/year** (policy admins) per UK G-Cloud benchmarks. | **Guided PoC only** (typically **2–4 weeks** with sales-provisioned limits on connectable data sources and tables); no self-serve free trial. | **$1B** valuation (**~$23M–$100M** est. ARR) |
| **[Skyflow](https://skyflow.com)** | Zero-trust Data Privacy Vault API isolating, tokenizing, and governing sensitive PII, PCI, and PHI records with polymorphic encryption and fine-grained access workflows. | Production annual contracts typically start around **$195,000/year** (based on Vendr procurement benchmarks). | **Free Developer / Sandbox environment**: restricted to **non-production use** with hard caps on data volume and API calls. | **~$300M–$410M** est. valuation (**$100M+** raised) |
| **[Transcend](https://transcend.io)** | Modern privacy infrastructure platform encoding user consent preferences and automating end-to-end Data Subject Requests (DSARs) and data deletion across hundreds of SaaS and internal databases. | Paid plans start at approximately **$10,000/year** (modular pricing based on connected systems and monthly DSR volume). | **Sales-guided evaluation** only (custom demo/sandbox scoped to baseline DSR request caps); no self-serve free trial. | **~$135M–$190M** est. valuation (**~$90M** raised) |
| **[Privacera](https://privacera.com)** | Enterprise data governance and privacy platform (founded by the creators of Apache Ranger) providing unified fine-grained access control, encryption, and dynamic PII masking across hybrid clouds. | Custom enterprise quote (typically **~$25,000+/year** via AWS Marketplace private offers, scaling by data sources and agents). | **AWS Marketplace / sales-scoped free trial** (time-limited PoC, typically **14–30 days**, capped by connected data sources and query volume). | **~$20M–$38M** est. ARR (**~$68M** raised) |
| **[Nightfall AI](https://nightfall.ai)** | Cloud-native Data Loss Prevention (DLP) platform using machine learning detectors to discover, classify, and redact PII, secrets, and PCI data across SaaS apps, Slack, and generative AI prompts. | Per-user annual subscription (Foundation edition includes **150 GB** data-at-rest discovery); Developer APIs start at **$0/month**. | **Free Forever Developer API tier**: up to **3 GB/month** scanned; Workforce platform offers a **7-day Proof of Value (PoV)** trial. | **~$10M–$35M** est. ARR (**~$64M** raised) |
| **[Cyral (Acquired by Varonis)](https://cyral.com)** | Cloud-native database activity monitoring (DAM) and stateless data proxy enforcing SSO authentication, dynamic row/column masking, and real-time query governance. | Starts at **$50/identity/month** (Access tier) or **$525/database/month** for small database blocks. | **Free Forever Discovery tier**: **$0/month** limited to **1 user** and basic database discovery; time-limited free trial for full DAM features. | **~$25M** est. acquisition price (March 2025) |



## Open-Source GitHub Projects



- **[Fides (Ethyca)](https://github.com)**  

  Leading open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, DSARs, and consent enforcement.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF-graduated general-purpose policy engine enabling declarative, policy-as-code authorization (`Rego`) across data APIs, Trino, Kubernetes, and microservices.



- **[OpenFGA](https://github.com)**  

  CNCF-incubating high-performance, fine-grained authorization engine inspired by Google Zanzibar for modeling complex Relationship-Based Access Control (ReBAC) over datasets and resources.



- **[Microsoft Presidio](https://github.com)**  

  Context-aware open-source PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.



- **[Apache Ranger](https://github.com)**  

  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, and dynamic column masking across lakehouses and query engines.



- **[Unity Catalog (Open Source)](https://github.com)**  

  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg), unstructured files, and AI functions with unified access APIs.



- **[Cerbos](https://github.com)**  

  Stateless, decoupled open-source authorization layer allowing teams to author and test human-readable YAML access control policies with instant audit logging.



- **[Casbin](https://github.com)**  

  Multi-language open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Java, Node.js, and Rust data services.



- **[Cedar Policy (AWS)](https://github.com)**  

  Open-source policy language and Rust evaluation engine built for expressing and verifying fine-grained RBAC/ABAC permissions with formal mathematical verification.



- **[OPAL (Open Policy Administration Layer)](https://github.com)**  

  Real-time administration layer keeping Open Policy Agent (OPA) and Cedar instances synchronized with live user attributes, directory groups, and policy updates.



- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://gitlab.com)**  

  Native PostgreSQL extension providing declarative SQL masking rules (`MASKED WITH`), dynamic masking for restricted roles, static anonymization, and anonymous `pg_dump` exports.



- **[Greenmask](https://github.com)**  

  Modern open-source PostgreSQL database anonymization, subsetting, and synthetic data replacement utility written in Go with deterministic consistency across foreign keys.



- **[LLM Guard (Protect AI)](https://github.com)**  

  Open-source security toolkit for LLM pipelines featuring real-time PII/secret detection, vault-backed deanonymization, and prompt-injection protection before prompts reach external models.



- **[Klaro!](https://github.com)** & **[Orejime](https://github.com)**  

  Lightweight, open-source Consent Management Platforms (CMP) allowing web and mobile apps to enforce granular user cookie/tracking consent aligned with GDPR and ePrivacy rules.



- **[OpenBao](https://github.com)** & **[HashiCorp Vault Transit Engine](https://github.com)**  

  Open-source secrets management and encryption-as-a-service engines supporting convergent encryption, key rotation, and cryptographic tokenization for Data Privacy Vaults.



- **[Piicatcher (Tokern)](https://github.com)**  

  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically.



- **[DataHub](https://github.com)** & **[OpenMetadata](https://github.com)**  

  Open-source active metadata and governance platforms supporting PII sensitivity tags, data contracts, ownership stewardship, and column-level lineage tracking.



- **[Teleport](https://github.com)** & **[Boundary (HashiCorp)](https://github.com)**  

  Open-source identity-aware access proxies providing Zero Trust, short-lived certificate access and full session recording for production PostgreSQL, MySQL, MongoDB, and Kubernetes clusters.



### Additional Strong Open-Source Options



- **[SDV (Synthetic Data Vault)](https://github.com)** and **[ARX Data Anonymization](https://github.com)** for generating statistically faithful synthetic datasets and mathematically verified *k*-anonymous data releases.

- **[Keycloak](https://github.com)** and **[Authentik](https://github.com)** for centralized Identity Provider (IdP), OIDC/SAML SSO, MFA, and user attribute claims feeding ABAC engines.

- **[Trino](https://github.com)** with OPA or Apache Ranger plugins for enforcing centralized SQL row filtering and dynamic column masking across federated data sources.

- **[pgAudit](https://github.com)** for detailed PostgreSQL session and object audit logging required by HIPAA, SOC 2, and GDPR compliance frameworks.

- Many community **dbt PII Tagging & Dynamic Masking Macros** automating column-level masking policies across Snowflake, BigQuery, Databricks, and PostgreSQL.



**Frameworks for building custom systems**: Combine **Fides + Klaro!** (DSAR automation & consent management), **Open Policy Agent (OPA) / OpenFGA** (fine-grained ABAC/ReBAC policy engine), **Microsoft Presidio + LLM Guard** (real-time PII discovery & redaction), **OpenBao** (tokenization & encryption vault), and **Teleport** (zero-trust database access proxy) for a sovereign Data Privacy & Access Controls stack.
