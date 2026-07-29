> **Document type: Architecture documentation**

# CloudHub 2.0 vs. Runtime Fabric — Detailed Comparison

Neither platform is universally better. Each comparison below is framed around the trade-off, not a winner — the [decision matrix](decision-matrix-and-recommendation.md) applies these to Northbridge's specific scenario.

## Security

| Aspect | CloudHub 2.0 | Runtime Fabric |
|---|---|---|
| Infrastructure security patching | MuleSoft's responsibility, applied on MuleSoft's schedule | Northbridge's responsibility — full control over timing, but also full accountability if it's neglected |
| Network isolation between environments | Native via Private Spaces | Northbridge configures via its own Kubernetes namespaces/network policies |
| Secrets management | Mule Secure Configuration Properties (platform-native); Azure Key Vault reachable via connector | Native Azure Managed Identity integration possible since the runtime lives inside Azure already |
| Attack surface for the runtime itself | Not Northbridge's to secure or audit directly — relies on MuleSoft's shared-responsibility model and compliance attestations | Fully within Northbridge's own security perimeter and audit scope — can be assessed with the same tools/processes used for other internal Kubernetes workloads |

**Trade-off:** CloudHub 2.0 reduces Northbridge's security operational burden but also reduces direct visibility into and control over the runtime layer. Runtime Fabric gives full visibility and control but requires Northbridge to actually have the Kubernetes security expertise to use it well.

## Networking

| Aspect | CloudHub 2.0 | Runtime Fabric |
|---|---|---|
| Path to on-prem SAP | Via a dedicated VPN/peering connection from a MuleSoft-managed environment into Northbridge's VNet | Native — Runtime Fabric already lives inside the same VNet as the ExpressRoute connection |
| Additional network components to manage | One more VPN/peering connection to monitor and maintain | None beyond what Northbridge already operates for other Azure workloads |
| Public internet exposure | Application endpoints can be public or private depending on environment configuration; the *management* plane is always MuleSoft-hosted | Same application-endpoint flexibility; the *data plane* never leaves Northbridge's network |

**Trade-off:** Runtime Fabric has a structurally simpler network story for this specific scenario (reaching on-prem SAP), because it avoids introducing a new cross-cloud VPN link. CloudHub 2.0's extra hop is a well-supported, common pattern — not fragile — but it is one more component in the reachability chain.

## Scalability

| Aspect | CloudHub 2.0 | Runtime Fabric |
|---|---|---|
| Scaling mechanism | Managed autoscaling via Anypoint Platform configuration | Kubernetes-native HPA + cluster autoscaler, configured by Northbridge |
| Capacity ceiling | Bounded by MuleSoft's available capacity for the environment tier purchased | Bounded by Northbridge's own AKS cluster size — can be scaled arbitrarily, at Northbridge's cost |
| Operational effort to scale | Low — largely declarative configuration | Higher — Northbridge must size and manage the underlying cluster capacity, not just the application replica count |

**Trade-off:** Both scale well for this scenario's expected load. CloudHub 2.0 requires less operational effort to scale; Runtime Fabric offers more headroom and control if Northbridge anticipates unusually large or spiky capacity needs beyond typical managed-tier limits.

## High Availability

| Aspect | CloudHub 2.0 | Runtime Fabric |
|---|---|---|
| Multi-AZ resilience | Built into the managed platform's environment design | Northbridge must explicitly design the AKS cluster across availability zones |
| Failover for a MuleSoft-side incident | Handled by MuleSoft per their platform SLA | Not applicable — no dependency on MuleSoft's compute availability, only on the Anypoint control plane for deployment/monitoring (not runtime execution) |
| Meeting the 99.9%+ target (AR-3) | Achievable, contingent on MuleSoft's platform SLA and the chosen environment tier | Achievable, contingent entirely on Northbridge's own AKS HA configuration |

**Trade-off:** CloudHub 2.0's HA posture is inherited "for free" from the platform's design; Runtime Fabric's HA posture is exactly as good as Northbridge configures it to be — potentially better (if done well) or worse (if under-resourced).

## Operational Ownership

| Aspect | CloudHub 2.0 | Runtime Fabric |
|---|---|---|
| Runtime/infrastructure on-call | MuleSoft | Northbridge (typically a platform/infrastructure team, not the integration team) |
| Application-level on-call | Northbridge (same under both models) | Northbridge (same under both models) |
| Required in-house expertise | MuleSoft/Anypoint platform knowledge | MuleSoft/Anypoint platform knowledge **plus** Kubernetes/AKS operational expertise |

**Trade-off:** This is the most organizationally significant difference. Runtime Fabric is the right choice only if Northbridge already has (or is willing to build) real Kubernetes operational capability — otherwise it creates a support burden the team isn't equipped for.

## Deployment Complexity

| Aspect | CloudHub 2.0 | Runtime Fabric |
|---|---|---|
| Initial setup | Simpler — provision an environment, configure the VPN/peering connection, deploy | More involved — provision and harden the AKS cluster, install the Runtime Fabric agent, configure networking and storage before any application deployment |
| Ongoing deployment (per release) | Comparable once set up — both integrate with the same GitHub Actions + Argo CD pattern | Comparable once set up |

**Trade-off:** The complexity gap is front-loaded into initial setup, not ongoing operations. If Northbridge already runs AKS elsewhere, this gap narrows significantly since much of the platform expertise already exists.

## Cost Considerations (Directional, No Specific Pricing)

- **CloudHub 2.0** costs are primarily a MuleSoft subscription/consumption cost, scaling with vCore usage — predictable in structure, but Northbridge has less ability to independently optimize underlying compute costs (e.g., reserved instance pricing, spot capacity).
- **Runtime Fabric** shifts a portion of cost to Northbridge's own Azure spend (AKS nodes, networking, storage) — this can be more cost-efficient at scale if Northbridge already has committed Azure spend/reserved capacity, but requires Northbridge to actually manage that cost optimization itself rather than it being abstracted away.
- **Total cost of ownership** must include the *people* cost of operating Kubernetes under Runtime Fabric — a real cost that a pure infrastructure-pricing comparison misses.

This case study does not estimate specific dollar figures — actual costs depend on Northbridge's negotiated MuleSoft contract tier and Azure commitment levels, neither of which is meaningful to invent for a fictional scenario.

## Compliance and Data Residency

| Aspect | CloudHub 2.0 | Runtime Fabric |
|---|---|---|
| Data residency control | Data plane runs in MuleSoft's chosen cloud region for the environment — Northbridge selects from MuleSoft's supported regions | Data plane runs entirely inside Northbridge's own Azure subscription and chosen Azure region — full control over exact regional placement |
| Compliance attestations | Relies on MuleSoft's platform-level certifications (as published by MuleSoft) covering the managed infrastructure | Relies on Northbridge's own Azure environment's compliance posture, which Northbridge already governs for other workloads |
| Meeting AR-7 (region-specific data residency as Northbridge expands) | Feasible if MuleSoft supports a CloudHub 2.0 region matching the requirement | Feasible by construction, since Northbridge places the AKS cluster in whatever Azure region satisfies the requirement |

**Trade-off:** Runtime Fabric gives Northbridge direct, first-party control over exactly where data physically resides, which matters more as Northbridge's data residency requirements become more specific or unusual. CloudHub 2.0 is sufficient as long as MuleSoft's supported regions already align with Northbridge's requirements.

## CI/CD Implications

Both platforms integrate with the existing GitHub Actions build/test pipeline without change — the difference is entirely in the deployment stage:

- **CloudHub 2.0**: deployment stage calls the Anypoint Platform deployment API/CLI directly.
- **Runtime Fabric**: deployment stage fits naturally into a GitOps model (Argo CD applying Kubernetes manifests), consistent with the pattern already used for other containerized workloads on this platform (see [`enterprise-order-integration-platform/docs/ci-cd-design.md`](https://github.com/raghubavaraju/enterprise-order-integration-platform/blob/main/docs/ci-cd-design.md)).

**Trade-off:** Runtime Fabric's GitOps fit is slightly more natural given Northbridge's existing Argo CD investment; CloudHub 2.0's deployment step is simpler to configure initially since it doesn't require Kubernetes manifest authoring.

## Monitoring and Support Model

| Aspect | CloudHub 2.0 | Runtime Fabric |
|---|---|---|
| Application-level monitoring | Anypoint Monitoring, same on both platforms | Anypoint Monitoring, same on both platforms |
| Infrastructure-level monitoring | MuleSoft's responsibility, limited visibility for Northbridge into underlying infrastructure health | Northbridge's responsibility and full visibility — can integrate with Northbridge's existing Azure Monitor / Kubernetes observability stack |
| Support escalation for a platform-level incident | MuleSoft support | Northbridge's own infrastructure team, with Anypoint support available for the control-plane connection specifically |

**Trade-off:** CloudHub 2.0 simplifies the support model (one vendor to escalate to for anything below the application layer); Runtime Fabric requires Northbridge to have a real infrastructure support process in place, but that process can be unified with however Northbridge already supports its other AKS workloads.
