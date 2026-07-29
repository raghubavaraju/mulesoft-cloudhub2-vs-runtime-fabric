> **Document type: Architecture documentation** — fictional scenario, no proprietary information. See [Fictional Scenario Disclosure](../README.md#fictional-scenario-disclosure) in this repository's README.

# Business and Technical Context, and Architecture Requirements

## Business Context

Northbridge Consumer Products (the same fictional enterprise used elsewhere in this portfolio — [`enterprise-order-integration-platform`](https://github.com/raghubavaraju/enterprise-order-integration-platform), [`event-driven-supply-chain-integration`](https://github.com/raghubavaraju/event-driven-supply-chain-integration)) is extending its integration platform to support a new Direct-to-Consumer Analytics & Personalization initiative. This requires order data from an **on-premises SAP** system and customer data from **Salesforce** to flow into **Azure-based analytics (Databricks)** in near-real-time, alongside the existing API-led and event-driven integration workloads already running on the platform.

The integration architecture team must decide where the next generation of Mule applications supporting this initiative should be deployed: **MuleSoft CloudHub 2.0** (fully managed) or **Runtime Fabric** (self-managed, deployed inside Northbridge's own Azure environment). This case study documents that decision process.

## Technical Context

- **On-premises SAP**: the system of record for order and inventory data. Must never be directly reachable from the public internet — all access is via private network connectivity only.
- **Salesforce**: SaaS CRM, reachable over the public internet with OAuth2-secured API access (no private connectivity constraint).
- **Azure services**: Northbridge's cloud footprint of choice for this initiative — Azure Databricks (analytics), Azure Key Vault (secrets), Azure Virtual Network with ExpressRoute back to the on-premises data center.
- **Private network connectivity**: an ExpressRoute circuit connects Northbridge's on-premises data center (hosting SAP) to their Azure Virtual Network. Any compute that needs to reach SAP must be able to route through this private connection — it is not exposed via any public endpoint.
- **Multiple Mule applications**: the platform already runs the four APIs from `enterprise-order-integration-platform` and the four applications from `event-driven-supply-chain-integration`. This decision applies to those existing workloads as they're extended, plus new applications supporting the analytics initiative — this is a platform-wide deployment-target decision, not a single-app one.
- **Enterprise security requirements**: no direct public exposure for SAP-facing components; centralized secrets management; mutual TLS between internal services; network-level segmentation between environments (dev/QA/prod).
- **High availability requirements**: the integration layer is designed to a target of 99.9%+ availability, with no single point of failure within Northbridge's control.
- **DevSecOps automation**: an existing CI/CD pipeline (GitHub Actions for build/test, Argo CD for GitOps-style deployment — see [`enterprise-order-integration-platform/docs/ci-cd-design.md`](https://github.com/raghubavaraju/enterprise-order-integration-platform/blob/main/docs/ci-cd-design.md)) must extend cleanly to whichever deployment target is chosen.

## Architecture Requirements

| ID | Requirement |
|---|---|
| AR-1 | Mule applications that call on-premises SAP must reach it exclusively over private network connectivity (ExpressRoute), never over the public internet. |
| AR-2 | The deployment platform must support horizontal scaling of individual Mule applications independently. |
| AR-3 | The deployment platform must support a documented target of 99.9%+ availability for the integration tier, including tolerance for a single availability zone failure. |
| AR-4 | Secrets (SAP credentials, Salesforce OAuth client secrets, database credentials) must be centrally managed and never stored in application configuration files or source control. |
| AR-5 | The platform must integrate with the existing GitHub Actions + Argo CD CI/CD pipeline without requiring a fundamentally different deployment model per application. |
| AR-6 | The platform must support network-level segmentation between dev, QA, and production environments. |
| AR-7 | The platform must support a defined data residency posture — certain customer data must remain within a specific geographic/regulatory boundary per Northbridge's data governance policy, as the company expands operations into new regions. |
| AR-8 | The operations team's ability to patch, monitor, and troubleshoot the runtime itself must be clearly defined and scoped — the platform should not create ambiguity about who owns runtime-level operations versus application-level operations. |

These eight requirements are the lens the rest of this case study evaluates both deployment models against.
