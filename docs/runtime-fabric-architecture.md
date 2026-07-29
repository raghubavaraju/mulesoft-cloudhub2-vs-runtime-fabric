> **Document type: Architecture documentation**

# Runtime Fabric Architecture for This Scenario

## Overview

Runtime Fabric is MuleSoft's self-managed container runtime: a Kubernetes-based deployment target that runs **inside infrastructure Northbridge owns** (in this scenario, Azure Kubernetes Service within Northbridge's own Azure subscription and VNet), while still being managed and monitored through the Anypoint Platform control plane.

## How It Satisfies the Private-Connectivity Requirement (AR-1)

Because Runtime Fabric runs inside Northbridge's own Azure VNet — the same VNet already connected to on-premises SAP via ExpressRoute — Mule applications reach SAP over the private network path natively, with no additional VPN/peering connection required between a third-party-managed cloud and Northbridge's network. The only outbound connection to MuleSoft's infrastructure is a control-plane connection (deployment commands, monitoring data) — no application traffic flows through it.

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
            MuleApps["Mule Applications<br/>(System/Process/Experience APIs,<br/>Kafka consumers)"]
        end
        Databricks[("Azure Databricks")]
        KeyVault[("Azure Key Vault")]
        AnypointCP["Anypoint Control Plane<br/>(management/monitoring connection only —<br/>no application traffic)"]
    end

    MuleApps -->|private route via ExpressRoute, same VNet| SAP
    MuleApps --> Databricks
    MuleApps -->|OAuth2, public internet| Salesforce[("Salesforce CRM")]
    MuleApps -.->|secret retrieval| KeyVault
    AKS -.->|outbound control-plane connection only| AnypointCP
```

## Key Architectural Properties

- **Compute is Northbridge-operated.** The AKS cluster itself — node provisioning, Kubernetes version upgrades, node-level patching, capacity planning — is Northbridge's responsibility, typically owned by a platform/infrastructure team rather than the integration team alone.
- **Networking is entirely under Northbridge's existing Azure networking model** — no separate VPN/peering setup is needed beyond what's already in place for other Azure workloads, since Runtime Fabric is just another workload inside the same VNet.
- **Direct native integration with Azure Key Vault** is straightforward since the runtime already lives inside Azure — secrets can be pulled via Azure-native identity (Managed Identity) rather than only through Mule's own secure-properties mechanism.
- **Autoscaling is Kubernetes-native** (Horizontal Pod Autoscaler and cluster autoscaler), configured and owned by Northbridge, giving finer control but requiring the expertise to configure it correctly.
- **Deployment** is via `kubectl`/Helm-style manifests plus the Anypoint Runtime Fabric CLI, which fits naturally into a GitOps model — this is a strong match for the existing Argo CD-based deployment pattern already used for other containerized workloads on the platform (see [`enterprise-order-integration-platform/docs/ci-cd-design.md`](https://github.com/raghubavaraju/enterprise-order-integration-platform/blob/main/docs/ci-cd-design.md) for the GitOps pattern this would extend).

## What Northbridge Does Not Have to Own

Nothing at the infrastructure layer is automatically absorbed by MuleSoft under this model — the Anypoint control plane provides deployment orchestration and monitoring visibility, but the underlying Kubernetes cluster's health, security, and capacity are Northbridge's to run.

## What Northbridge Still Owns (In Addition to the CloudHub 2.0 List)

AKS cluster provisioning and lifecycle, node OS/Kubernetes patching cadence, cluster-level network policy and security hardening, and on-call ownership for infrastructure-layer incidents (a cluster outage, not just an application bug) — this is the direct trade for the private-connectivity and control benefits above.
