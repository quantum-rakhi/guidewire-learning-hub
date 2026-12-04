# Source Standards

> **Last reviewed:** 2026-12-04
> **Author:** Independent educational initiative. Not affiliated with or endorsed by Guidewire Systems, Inc.

---

## 1. Purpose

This document defines the source hierarchy, confidence labels, and evidence requirements for all content produced by the **Guidewire Learning Hub**. Every factual, product-specific, or implementation claim must be traceable to a source and tagged with a confidence label.

---

## 2. Source Hierarchy (Priority Order)

Sources are ranked from most authoritative to least authoritative. Higher-tier sources take precedence when conflicts arise.

| Priority | Tier | Example Sources |
|:---:|---|---|
| 1 | **Official Guidewire Education** | [Guidewire Education Portal](https://education.guidewire.com/) — official courses, learning paths, and certifications |
| 2 | **Official Product Documentation** | Guidewire Cloud Platform release notes, developer guides, administrator guides, API references |
| 3 | **Official Developer & Release Resources** | [Guidewire Developer Resources](https://www.guidewire.com/developers/developer-resources/certification-for-developers), SDK documentation, release notes, known-issue lists |
| 4 | **Authoritative Insurance Sources** | ISO, SIIA, NAIC, regulatory filings, peer-reviewed actuarial texts, reinsurance standards |
| 5 | **Community & Vendor Materials** | [Guidewire Resources](https://www.guidewire.com/en/resources), [Guidewire Blog](https://www.guidewire.com/resources/blog/developers/guidewires-best-training-courses-for-developers), community forums, vendor whitepapers |

> ⚠️ **Tier 5 material is non-authoritative.** It may be used for illustrative or background context only. All Tier 5 claims must carry a **Conceptual** or **Illustrative** confidence label and link to the source.

---

## 3. Confidence Labels

Every product-specific statement must carry **one** of the following labels:

| Label | Meaning |
|---|---|
| **Verified** | Confirmed by a Tier 1 or Tier 2 source. The source URL, product name, and release version are cited. |
| **Conceptual** | Consistent with industry practice but not confirmed by current official Guidewire documentation for a specific product version. Marked explicitly as conceptual. |
| **Illustrative** | A hypothetical example, diagram, or walkthrough used to teach a concept. Not a statement of how Guidewire software behaves in production. |
| **Needs verification** | The claim cannot yet be traced to a Tier 1–3 source. Flagged for future review. Do not use as implementation guidance. |

---

## 4. Evidence Requirements

For any **Verified** claim, the following metadata must accompany the statement in the source record (e.g., a comment, appendix, or metadata file):

| Field | Description |
|---|---|
| **Product** | Which Guidewire product (e.g., PolicyCenter, ClaimCenter, BillingCenter, PC+CC+BC) |
| **Release** | Product version or release name (e.g., Cloud Platform Release 2025) |
| **Direct Source URL** | Full URL to the source page or document |
| **Accessed / Reviewed Date** | Date the source was consulted (default: 2026-12-04) |

### No-Invention Rules

The following must **never** be invented or presented as fact:

- ❌ UI navigation paths (e.g., "Click Admin → Settings → Policy").
- ❌ Gosu API method names or signatures.
- ❌ Entity schema details (field names, data types, inheritance).
- ❌ Certification exam objectives or passing scores.
- ❌ Exact configuration file XML structures.
- ❌ Release dates, EOL dates, or licensing terms.

If any of the above cannot be verified in current official documentation, label the claim **Conceptual**, **Illustrative**, or **Needs verification**.

---

## 5. Diagrams and Infographics

All diagrams (flowcharts, architecture maps, lifecycle illustrations) are **illustrative by default**. Each diagram must:

- State in a footnote: *"This diagram is illustrative and does not represent a definitive or exhaustive workflow. Actual behavior may differ based on product version, configuration, and implementation choices."*
- Include accessibility tags (`title`, `desc`, `role="img"`).
- Use consistent color palettes and typography.

---

## 6. Offical Guidewire Reference Links

These links are provided for learners who wish to consult authoritative sources:

| Resource | URL |
|---|---|
| Guidewire Developer Resources | https://www.guidewire.com/developers/developer-resources/certification-for-developers |
| Guidewire Resources (general) | https://www.guidewire.com/en/resources |
| Training Courses for Developers | https://www.guidewire.com/resources/blog/developers/guidewires-best-training-courses-for-developers |
| Cloud Platform Releases | https://www.guidewire.com/products/technology/guidewire-cloud-platform-releases |
| Education Portal | https://education.guidewire.com/ |

---

*Last updated: 2026-12-04*
