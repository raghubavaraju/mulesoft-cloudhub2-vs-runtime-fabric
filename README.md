# CloudHub 2.0 vs Runtime Fabric: Enterprise Deployment Decision Framework

An enterprise architecture case study on choosing between MuleSoft's two primary deployment models — fully managed CloudHub 2.0 versus self-managed Runtime Fabric — for a fictional enterprise with real hybrid-cloud constraints: on-premises SAP, private network connectivity, and enterprise data residency requirements.

> **Fictional scenario, no proprietary information.** Extends the same fictional company used elsewhere in this portfolio: [`enterprise-order-integration-platform`](https://github.com/raghubavaraju/enterprise-order-integration-platform), [`event-driven-supply-chain-integration`](https://github.com/raghubavaraju/event-driven-supply-chain-integration). See [Fictional Scenario Disclosure](#fictional-scenario-disclosure) below.

## The Core Point of This Case Study

**Neither platform is universally better.** This case study exists to demonstrate the *decision framework* — how to weigh security, networking, scalability, availability, operational ownership, cost, compliance, CI/CD fit, and organizational readiness against a specific enterprise's actual constraints — not to argue for one platform in general. A different organization with different existing infrastructure and different team capabilities would reasonably reach a different conclusion from the same framework.

## Start Here

| If you want to... | Read this |
|---|---|
| Understand the fictional scenario and requirements | [`docs/business-and-technical-context.md`](docs/business-and-technical-context.md) |
| See the CloudHub 2.0 architecture | [`docs/cloudhub2-architecture.md`](docs/cloudhub2-architecture.md) |
| See the Runtime Fabric architecture | [`docs/runtime-fabric-architecture.md`](docs/runtime-fabric-architecture.md) |
| See the full trade-off comparison | [`docs/comparison.md`](docs/comparison.md) |
| See the decision matrix and recommendation | [`docs/decision-matrix-and-recommendation.md`](docs/decision-matrix-and-recommendation.md) |
| See the formal decision record | [`docs/decisions/ADR-001-deployment-target-decision-framework.md`](docs/decisions/ADR-001-deployment-target-decision-framework.md) |
| Prepare for an interview using this material | [`interview-prep/interview-questions-and-answers.md`](interview-prep/interview-questions-and-answers.md) |

## Architecture Diagrams

### CloudHub 2.0 — private connectivity via VPN/peering

```mermaid
flowchart TB
    subgraph Azure["Northbridge Azure VNet"]
        Databricks[("Azure Databricks")]
        KeyVault[("Azure Key Vault")]
    end

    subgraph OnPrem["Northbridge On-Premises Data Center"]
        SAP[("SAP ERP")]
    end

    ExpressRoute["ExpressRoute<br/>(private circuit)"]
    OnPrem --> ExpressRoute
    ExpressRoute --> Azure

    subgraph CH2["MuleSoft-Managed Cloud — CloudHub 2.0 Dedicated Environment"]
        VPN["IPsec VPN / VPC Peering<br/>to Northbridge VNet"]
        MuleApps["Mule Applications"]
        VPN --> MuleApps
    end

    Azure -.->|Site-to-site VPN| VPN
    MuleApps -->|private route via VPN + ExpressRoute| SAP
    MuleApps --> Databricks
    MuleApps -->|OAuth2, public internet| Salesforce[("Salesforce CRM")]
    MuleApps -.->|secret retrieval| KeyVault
```

### Runtime Fabric — self-managed, inside Northbridge's own VNet

```mermaid
flowchart TB
    subgraph OnPrem["Northbridge On-Premises Data Center"]
        SAP[("SAP ERP")]
    end

    ExpressRoute["ExpressRoute<br/>(private circuit)"]
    OnPrem --> ExpressRoute

    subgraph Azure["Northbridge Azure VNet (customer-owned subscription)"]
        ExpressRoute --> AKS
        subgraph AKS["Azure Kubernetes Service — Runtime Fabric"]
            MuleApps["Mule Applications"]
        end
        Databricks[("Azure Databricks")]
        KeyVault[("Azure Key Vault")]
        AnypointCP["Anypoint Control Plane<br/>(management/monitoring only)"]
    end

    MuleApps -->|private route via ExpressRoute, same VNet| SAP
    MuleApps --> Databricks
    MuleApps -->|OAuth2, public internet| Salesforce[("Salesforce CRM")]
    MuleApps -.->|secret retrieval| KeyVault
    AKS -.->|outbound control-plane connection only| AnypointCP
```

## What This Case Study Covers

Business and technical context, architecture requirements, both platforms' architecture in detail, a section-by-section comparison across security, networking, scalability, high availability, operational ownership, deployment complexity, cost considerations (directional only — no invented pricing), compliance and data residency, CI/CD implications, and monitoring/support model, a weighted decision matrix, a recommendation for this specific fictional scenario, a formal ADR, and interview-ready Q&A.

## Fictional Scenario Disclosure

The company, systems, requirements, and all data in this case study are invented for demonstration purposes. No proprietary information from any real employer appears anywhere in this repository. The general *shape* of the problem — an enterprise with on-premises SAP, Azure investment, and evolving data residency needs choosing between managed and self-managed MuleSoft deployment — reflects the kind of decision integration architects make in practice, without describing any specific real organization's systems or decisions.

## License

MIT — see [LICENSE](LICENSE).
