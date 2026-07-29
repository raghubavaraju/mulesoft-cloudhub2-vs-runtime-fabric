# ADR-001: Runtime Fabric as the Default Deployment Target, Conditional on Infrastructure Team Readiness

**Status:** Accepted
**Date:** 2026-07-28

## Context

Northbridge Consumer Products is extending its Mule integration platform to support a Direct-to-Consumer Analytics & Personalization initiative touching on-premises SAP, Salesforce, and Azure Databricks. The integration architecture team must choose a default deployment target — CloudHub 2.0 or Runtime Fabric — for this and future Mule applications on the platform. Full requirements are in [business-and-technical-context.md](../business-and-technical-context.md); the full comparison is in [comparison.md](../comparison.md).

## Options Considered

1. **CloudHub 2.0** — fully managed, simplest operational model, requires a VPN/peering connection to reach on-premises SAP privately.
2. **Runtime Fabric on Azure Kubernetes Service** — self-managed, deployed inside Northbridge's existing Azure VNet (already connected to on-prem SAP via ExpressRoute), gives full control over data residency and infrastructure but requires real Kubernetes operational capability.
3. **A hybrid approach** — some applications on CloudHub 2.0, others on Runtime Fabric, chosen per-application based on that application's specific requirements. Considered but rejected as the *default*, since a platform-wide default is needed for consistency, though this ADR does not preclude a documented exception for a specific application later.

## Decision

Adopt **Runtime Fabric** as the default deployment target for this platform, **conditional on** Northbridge's infrastructure/platform team confirming they can genuinely own AKS cluster operations (patching, HA configuration, incident response) before the first production workload moves.

## Consequences

- Private connectivity to on-premises SAP is simpler and requires one fewer network component than the CloudHub 2.0 VPN/peering alternative.
- Data residency control is maximized, which matters given Northbridge's stated plans to expand into new regions with region-specific data requirements.
- The existing Argo CD GitOps investment is extended rather than duplicated with a second deployment paradigm.
- **This decision creates a real dependency**: if the infrastructure/platform team's AKS readiness is not actually confirmed and resourced, this decision should be reversed in favor of CloudHub 2.0 — the architecture team explicitly does not want to inherit undocumented Kubernetes operational risk by default.
- This ADR should be revisited if Northbridge's data residency requirements turn out to be satisfiable entirely within MuleSoft's supported CloudHub 2.0 regions, since that would remove the single strongest argument in Runtime Fabric's favor and shift the calculus toward CloudHub 2.0's lower operational burden.
