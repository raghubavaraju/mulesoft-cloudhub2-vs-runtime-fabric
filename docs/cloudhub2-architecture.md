> **Document type: Architecture documentation**

# CloudHub 2.0 Architecture for This Scenario

## Overview

CloudHub 2.0 is MuleSoft's fully managed, Kubernetes-based integration platform-as-a-service. Mule applications are deployed into MuleSoft-operated infrastructure; Northbridge never sees or manages the underlying Kubernetes cluster.

## How It Satisfies the Private-Connectivity Requirement (AR-1)

CloudHub 2.0 supports **Dedicated environments** with private connectivity — a VPN (IPsec) or VPC/VNet peering connection between the CloudHub 2.0 environment and Northbridge's Azure VNet. Combined with the existing ExpressRoute circuit from Azure back to the on-premises data center, this gives Mule applications running on CloudHub 2.0 a private network path to SAP without ever traversing the public internet.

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
        MuleApps["Mule Applications<br/>(System/Process/Experience APIs,<br/>Kafka consumers)"]
        VPN --> MuleApps
    end

    Azure -.->|Site-to-site VPN| VPN
    MuleApps -->|private route via VPN + ExpressRoute| SAP
    MuleApps --> Databricks
    MuleApps -->|OAuth2, public internet| Salesforce[("Salesforce CRM")]
    MuleApps -.->|secret retrieval| KeyVault
```

## Key Architectural Properties

- **Compute is entirely MuleSoft-operated.** Northbridge deploys application artifacts; MuleSoft owns the Kubernetes cluster, node patching, and runtime infrastructure underneath it.
- **Environments map to CloudHub 2.0 "Private Spaces"** — isolated networking boundaries per environment (dev/QA/prod), satisfying AR-6 natively as a platform feature rather than something Northbridge has to build.
- **Autoscaling is a managed capability** — replica count for a given application scales based on configured rules without Northbridge managing underlying node pools.
- **Deployment is via the Anypoint Platform API/CLI**, which integrates with the existing GitHub Actions pipeline as a deployment step (as already used in [`enterprise-order-integration-platform/ci-cd/github-actions-ci.yml`](https://github.com/raghubavaraju/enterprise-order-integration-platform/blob/main/ci-cd/github-actions-ci.yml)).
- **Secrets** are managed via Mule's Secure Configuration Properties module, with the encryption key itself typically supplied as a CloudHub 2.0 environment variable; direct Azure Key Vault integration is possible via a connector but is not the platform's native secret store.

## What Northbridge Does Not Have to Own

Kubernetes version upgrades, node-level security patching, cluster capacity planning, and the underlying compute's physical/infrastructure security are entirely MuleSoft's responsibility under this model.

## What Northbridge Still Owns

Application-level configuration, the VPN/peering connection's own health and configuration on Northbridge's side, IAM/access control within Anypoint Platform, and all application code, DataWeave, and business logic — same as under Runtime Fabric.
