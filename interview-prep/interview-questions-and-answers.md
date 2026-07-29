> **Document type: Architecture documentation (interview preparation)**

# Interview Questions and Answers Based on This Case Study

These are written as first-person, spoken-length answers — the kind of response that works said aloud in an interview, not a copy-paste of the docs above.

---

**Q1: When would you choose CloudHub 2.0 over Runtime Fabric?**

I'd default to CloudHub 2.0 when the organization doesn't already have real Kubernetes operational maturity, or doesn't need the specific things Runtime Fabric buys you — like placing the runtime inside your own network for a private-connectivity requirement, or having fine-grained control over exactly where data physically sits. CloudHub 2.0 gives you a much smaller operational surface area on day one, and for a lot of organizations that's the right trade — you're paying MuleSoft to own patching, HA, and infrastructure security so your team can focus on the integrations themselves.

**Q2: When would you choose Runtime Fabric instead?**

When you have a hard requirement that pushes you toward owning the runtime — most commonly private network connectivity to an on-prem system without wanting to stand up a separate VPN into a managed cloud, or a data residency requirement specific enough that you need direct control over placement rather than relying on a vendor's supported region list. But I'd only recommend it if the infrastructure team can actually operate Kubernetes well — Runtime Fabric doesn't remove operational complexity, it just moves the ownership of it to you.

**Q3: Isn't Runtime Fabric always better since it gives you more control?**

No — more control isn't free. Every bit of control you take on is also a bit of operational responsibility you take on: cluster patching, HA configuration, incident response when the runtime itself has a problem, not just the application. If a team doesn't have that Kubernetes muscle already, choosing Runtime Fabric "for control" often ends up being the riskier choice in practice, not the safer one. I'd rather ship on CloudHub 2.0 with a well-understood, smaller operational footprint than take on infrastructure ownership the team isn't ready for.

**Q4: How do you decide the deployment target for a new integration platform when the requirements aren't fully clear yet?**

I start from the requirements that are structural, not the ones that are preferences — things like "must never expose an on-prem system to the public internet" or "data must stay in a specific region" are hard constraints that meaningfully shift the decision. Then I look at what the organization already operates — if they're already running Kubernetes well elsewhere, Runtime Fabric's operational cost is much lower in practice than it looks on paper. I try to avoid picking a platform based on a feature checklist alone; the decision matrix approach — score each option against your actual requirements, weighted by what matters most to your organization — forces that discipline.

**Q5: How would you handle a situation where the infrastructure team pushes back on owning Runtime Fabric after you've recommended it?**

That's exactly the scenario this case study's ADR is built to handle explicitly — the recommendation is conditional, not absolute. If the team that would need to operate AKS says they don't have the capacity, that's not something to override with an architectural preference; it's new information that should flip the decision back to CloudHub 2.0. I'd rather revise the ADR than ship an architecture the organization isn't actually equipped to run.

**Q6: What's the biggest mistake you see architects make in this kind of decision?**

Treating it as a purely technical comparison and skipping the organizational readiness question. The matrix of technical trade-offs is real, but the single biggest predictor of whether Runtime Fabric works well in practice is whether the team operating it already knows Kubernetes — not which platform scores higher on a feature list.

**Q7: How does this decision interact with the CI/CD pipeline you already have?**

It matters more than people expect. If you've already invested in a GitOps deployment model — Argo CD applying Kubernetes manifests, in our case — Runtime Fabric extends that pattern directly, since it's just another Kubernetes target. CloudHub 2.0's deployment model is API-driven through Anypoint Platform, which is simple to set up but is a second deployment paradigm alongside your GitOps pipeline if you're already running one elsewhere. That's a real, if secondary, point in Runtime Fabric's favor for an organization already committed to GitOps.
