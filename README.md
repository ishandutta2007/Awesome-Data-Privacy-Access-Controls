<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data Privacy & Access Controls Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Data Privacy & Access Controls

> **Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects** for **Fine-Grained Data Access Control (ABAC/RBAC/ReBAC)**, **Privacy Engineering & DSAR Automation**, **Dynamic PII Redaction**, **Data Privacy Vaults**, and **Zero-Trust Database Proxies**.

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Privacy & Access Controls**. These tools enforce purpose-based and attribute-based access policies (ABAC/ReBAC), automate GDPR/CCPA/DPDP Right-to-Erasure and consent workflows, intercept SQL/LLM traffic for dynamic PII redaction and tokenization, and maintain immutable audit trails across cloud warehouses, operational databases, and AI pipelines.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global **Data Privacy Software & Services** market is valued at roughly **$4.2B–$6.0B** (2025–2026), while the broader **Access Control Systems** market spans **$12.5B–$13.5B+** in 2026, driven by GDPR/CCPA/DPDP compliance, cloud data governance, and AI/LLM security demands.
- **Market Structure:** The sector is **moderately fragmented** at the specialized SaaS layer—with distinct vendors competing across DSAR automation, consent management, DLP/PII redaction, and data privacy vaults—while exhibiting **high concentration at the enterprise top tier** among large platform suites.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*(Sorted descending by GitHub Stars_Count)*

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Open-source Identity and Access Management (IAM) solution providing OIDC/SAML SSO, fine-grained authorization services, MFA, and user attribute claims feeding ABAC engines.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible, open-source Identity Provider (IdP) supporting OAuth2, OIDC, SAML, LDAP, and dynamic policy-based access flows for applications and data platforms.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source identity-aware access proxy providing Zero Trust, short-lived certificate access, and full session recording for production PostgreSQL, MySQL, MongoDB, and Kubernetes clusters.

- **[Casbin](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Multi-language open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Java, Node.js, and Rust data services.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata, data discovery, observability, and governance platform with automated PII classification, data quality, and column-level lineage.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible open-source metadata and governance platform supporting PII sensitivity tags, data contracts, ownership stewardship, and column-level lineage tracking.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF-graduated general-purpose policy engine enabling declarative, policy-as-code authorization (`Rego`) across data APIs, Trino, Kubernetes, and microservices.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Context-aware open-source PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Community-driven open-source secrets management and encryption-as-a-service engine supporting convergent encryption, key rotation, and cryptographic tokenization for Data Privacy Vaults.

- **[SpiceDB (AuthZed)](https://github.com/authzed/spicedb)** [![GitHub_Stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers)  
  Open-source, Google Zanzibar-inspired database system for storing and querying fine-grained Relationship-Based Access Control (ReBAC) permissions at scale.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF-incubating high-performance, fine-grained authorization engine inspired by Google Zanzibar for modeling complex Relationship-Based Access Control (ReBAC) over datasets and resources.

- **[Permify](https://github.com/Permify/permify)** [![GitHub_Stars](https://img.shields.io/github/stars/Permify/permify?style=social&color=white)](https://github.com/Permify/permify/stargazers)  
  Open-source authorization service inspired by Google Zanzibar for building fine-grained RBAC and ReBAC permission systems across microservices and data APIs.

- **[OPAL (Open Policy Administration Layer)](https://github.com/permitio/opal)** [![GitHub_Stars](https://img.shields.io/github/stars/permitio/opal?style=social&color=white)](https://github.com/permitio/opal/stargazers)  
  Real-time administration layer keeping Open Policy Agent (OPA) and Cedar instances synchronized with live user attributes, directory groups, and policy updates.

- **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Stateless, decoupled open-source authorization layer allowing teams to author and test human-readable YAML access control policies with instant audit logging.

- **[Neosync](https://github.com/nucleuscloud/neosync)** [![GitHub_Stars](https://img.shields.io/github/stars/nucleuscloud/neosync?style=social&color=white)](https://github.com/nucleuscloud/neosync/stargazers)  
  Open-source data anonymization and synthetic data orchestration platform for safely syncing production databases to staging/dev environments with PII masking.

- **[Boundary (HashiCorp)](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based access management tool providing zero-trust, just-in-time access to hosts, databases, and services without managing static credentials.

- **[SDV (Synthetic Data Vault)](https://github.com/sdv-dev/SDV)** [![GitHub_Stars](https://img.shields.io/github/stars/sdv-dev/SDV?style=social&color=white)](https://github.com/sdv-dev/SDV/stargazers)  
  Open-source Python library for generating statistically faithful synthetic tabular, relational, and time-series datasets to protect sensitive PII.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg), unstructured files, and AI functions with unified access APIs.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source security toolkit for LLM pipelines featuring real-time PII/secret detection, vault-backed deanonymization, and prompt-injection protection before prompts reach external models.

- **[Cedar Policy (AWS)](https://github.com/cedar-policy/cedar)** [![GitHub_Stars](https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white)](https://github.com/cedar-policy/cedar/stargazers)  
  Open-source policy language and Rust evaluation engine built for expressing and verifying fine-grained RBAC/ABAC permissions with formal mathematical verification.

- **[Greenmask](https://github.com/GreenmaskIO/greenmask)** [![GitHub_Stars](https://img.shields.io/github/stars/GreenmaskIO/greenmask?style=social&color=white)](https://github.com/GreenmaskIO/greenmask/stargazers)  
  Modern open-source PostgreSQL database anonymization, subsetting, and synthetic data replacement utility written in Go with deterministic consistency across foreign keys.

- **[pgAudit](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  Open-source PostgreSQL extension providing detailed session and object audit logging required by HIPAA, SOC 2, and GDPR compliance frameworks.

- **[Klaro!](https://github.com/klaro-org/klaro-js)** [![GitHub_Stars](https://img.shields.io/github/stars/klaro-org/klaro-js?style=social&color=white)](https://github.com/klaro-org/klaro-js/stargazers)  
  Lightweight, open-source Consent Management Platform (CMP) allowing web and mobile apps to enforce granular user cookie/tracking consent aligned with GDPR and ePrivacy rules.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, and dynamic column masking across lakehouses and query engines.

- **[Fides (Ethyca)](https://github.com/ethyca/fides)** [![GitHub_Stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Leading open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, DSARs, and consent enforcement.

- **[Piicatcher (Tokern)](https://github.com/tokern/piicatcher)** [![GitHub_Stars](https://img.shields.io/github/stars/tokern/piicatcher?style=social&color=white)](https://github.com/tokern/piicatcher/stargazers)  
  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically.

**Recommended Sovereign Stack:** Combine **Fides + Klaro!** (DSAR automation & consent management), **OPA / OpenFGA / SpiceDB** (fine-grained ABAC/ReBAC policy engine), **Microsoft Presidio + LLM Guard** (real-time PII discovery & redaction), **OpenBao** (tokenization & encryption vault), and **Teleport** (zero-trust database access proxy).

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry (keep descriptions factual, include official links, and place open-source repos in star-count order).
3. Submit a Pull Request!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Privacy-Access-Controls&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Privacy-Access-Controls&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Privacy & Access Controls**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it.
- 🍴 **Fork** and **Share** it with your security, privacy, and data engineering teams.
- ☕ **Buy me a coffee** / support ongoing maintenance via **[GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**.

---

## ⚖️ Disclaimer

Pricing, free-tier limits, and company valuations/revenues are compiled from public vendor documentation, cloud marketplaces, and industry benchmarks as of late 2026 and are subject to change. Always verify exact terms with the respective vendor.
