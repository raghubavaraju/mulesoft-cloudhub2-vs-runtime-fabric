> **Document type: Architecture documentation**

# Decision Matrix and Recommendation

## Decision Matrix

Each dimension is scored for **fit to Northbridge's specific requirements** (from [architecture-requirements](business-and-technical-context.md)) — not as a general statement that one platform is better. A different organization with different constraints would score this matrix differently.

| Dimension | Weight (illustrative) | CloudHub 2.0 fit | Runtime Fabric fit | Notes |
|---|---|---|---|---|
| Private connectivity to on-prem SAP (AR-1) | High | Good (via VPN/peering) | Excellent (native, same VNet) | Both satisfy the requirement; RTF is structurally simpler here |
| Independent horizontal scaling (AR-2) | Medium | Excellent | Excellent | No meaningful difference for Northbridge's expected load |
| 99.9%+ availability (AR-3) | High | Good (inherited from platform) | Good (if properly configured) | Depends on Northbridge's AKS HA discipline under RTF |
| Centralized secrets management (AR-4) | Medium | Good | Excellent | RTF's native Azure Key Vault integration is a better fit given Northbridge's existing Azure investment |
| CI/CD fit with existing GitHub Actions + Argo CD (AR-5) | Medium | Good | Excellent | RTF's GitOps model is a more natural extension of the existing pattern |
| Environment network segmentation (AR-6) | Medium | Excellent (native Private Spaces) | Good (Northbridge must configure) | CloudHub 2.0 provides this out of the box |
| Data residency control (AR-7) | High (given Northbridge's expansion plans) | Good (if MuleSoft supports the required region) | Excellent (full control) | Becomes more important the more specific Northbridge's residency requirements get |
| Clear operational ownership (AR-8) | High | Excellent (unambiguous — MuleSoft owns infra) | Depends entirely on organizational readiness | The single biggest risk factor for Runtime Fabric if Northbridge lacks Kubernetes operational maturity |

## Recommended Architecture for This Fictional Scenario

**Recommendation: Runtime Fabric, conditional on Northbridge's platform/infrastructure team confirming real operational capacity to run and support AKS.**

Reasoning, weighing the matrix above against Northbridge's specific stated context:

1. Northbridge already operates other workloads in Azure and has an existing ExpressRoute connection into the same VNet Runtime Fabric would use — the private-connectivity requirement (AR-1) is satisfied more simply and with one fewer moving part than CloudHub 2.0's VPN/peering approach.
2. Northbridge's stated data residency requirement (AR-7) is described as becoming more specific as the company expands into new regions — Runtime Fabric's direct control over exact data placement is the safer long-term bet against that trend.
3. Northbridge already has a GitOps-based CI/CD investment (Argo CD) from the existing containerized workloads described in the companion projects — Runtime Fabric extends that investment rather than introducing a second deployment paradigm alongside it.
4. **The explicit condition**: this recommendation only holds if Northbridge's infrastructure/platform team can genuinely own AKS operations (AR-8) — cluster patching, HA configuration, and incident response. If that capability doesn't exist and isn't being built, CloudHub 2.0 is the more defensible choice **despite** scoring lower on data residency and networking simplicity, because an under-resourced Runtime Fabric deployment creates operational risk that outweighs its architectural advantages.

## When CloudHub 2.0 Would Be the Right Call Instead

If Northbridge did not already have Azure/Kubernetes operational maturity, did not have an existing ExpressRoute-connected VNet to deploy into, or needed to move fastest with the smallest possible new operational surface area, CloudHub 2.0 would be the correct recommendation — the VPN/peering approach to reach on-prem SAP is a well-supported, common pattern, not a workaround.

This is the core point of this case study: **the right answer depends on organizational readiness and existing infrastructure investment, not on one platform being categorically superior.**
