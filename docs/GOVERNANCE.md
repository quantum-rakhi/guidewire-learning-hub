# Governance: Guidewire Learning Hub

> **Disclaimer:** This document describes the governance framework for the *Guidewire Learning Hub* repository as an independent educational project. It is **not** an official Guidewire governance document.

---

## 1. Content Quality Checklist

All content submitted to this repository should satisfy the following criteria:

| Check | Description |
|-------|-------------|
| **Accuracy** | Information is factually correct and consistent with known public sources |
| **Clarity** | Language is clear, concise, and accessible to the target audience |
| **Originality** | Content is original or properly attributed; no copied proprietary material |
| **Structure** | Content uses consistent headings, tables, and formatting |
| **Disclaimers** | All pages include the independence disclaimer at the top |
| **References** | External sources (e.g., official docs) are linked rather than reproduced |
| **Timeliness** | Content is flagged for review when version-specific information may change |
| **Accessibility** | Tables are properly structured; images include descriptive alt text |

---

## 2. Authoritative Source Hierarchy

Content should be sourced and cross-referenced using the following priority order:

1. **Current official Guidewire documentation** — The definitive source for product-specific details, configuration, and API reference.
2. **Public Guidewire release notes** — For version-specific changes and new features.
3. **Peer-reviewed insurance technology publications** — For domain knowledge and industry context.
4. **Community blogs and forums** — For practical insights and community experiences (secondary only).
5. **Internal team notes** — Only where they add original analysis or curation.

> **Rule:** When official Guidewire documentation conflicts with community sources, the official documentation takes precedence. All content should link to the relevant official source.

---

## 3. Review Cadence

| Activity | Frequency | Description |
|----------|-----------|-------------|
| **Pull request review** | Per submission | Every change is reviewed by at least one other contributor before merging |
| **Content audit** | Quarterly | Systematic review of all pages for accuracy, relevance, and formatting |
| **Link check** | Monthly | Automated check for broken external links |
| **Accessibility review** | Semi-annually | Verify WCAG 2.1 AA compliance across all pages |
| **Disclaimer review** | Annually | Ensure independence disclaimers are current and legally appropriate |

---

## 4. Version Labeling

The repository uses a structured versioning approach:

| Label | Description |
|-------|-------------|
| **`v1.x.x`** | Minor content updates; no structural changes |
| **`v0.9.x`** | Pre-1.0 development versions |
| **`changelog`** | A CHANGELOG.md file (when created) will track all notable changes |
| **`draft`** | Content that is actively being worked on and not yet reviewed |
| **`archive`** | Superseded content moved to an archive for reference |

All version tags are applied via Git tags. No automated version bumping is configured — changes are versioned manually at the time of release.

---

## 5. Pull Request and Change Control

### 5.1 Workflow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Fork    │────▶│  Branch  │────▶│  Pull    │────▶│  Review  │
│  Repo    │     │  Feature │     │  Request │     │  & Merge │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
```

### 5.2 Guidelines

| Step | Action |
|------|--------|
| **1. Fork** | Fork the repository and create a feature branch from `main` |
| **2. Edit** | Make changes following the content guidelines and style |
| **3. Preview** | Use GitHub's built-in Markdown preview to verify formatting |
| **4. Submit PR** | Create a pull request with a clear title and description |
| **5. Review** | At least one contributor reviews and requests changes if needed |
| **6. Merge** | Squash merge into `main` after all review comments are addressed |

### 5.3 PR Template Content

All pull requests should include:

- **What:** Summary of changes made.
- **Why:** Context or motivation for the change.
- **Sources:** Links to authoritative references used.
- **Impact:** Which documentation pages are affected.
- **Checks:** Confirmation that the quality checklist items are satisfied.

---

## 6. IP and Trademark Policy

### 6.1 Intellectual Property

- All original content in this repository is contributed under the project's open-source licence.
- Contributors retain copyright of their contributions but grant the project a perpetual, irrevocable licence to use and distribute the content.

### 6.2 Trademark Policy

- **Guidewire**, **PolicyCenter**, **ClaimCenter**, **BillingCenter**, and related marks are trademarks of Guidewire Software, Inc.
- These marks are used **solely** for descriptive and educational purposes.
- No implication of endorsement, affiliation, or sponsorship is intended or should be inferred.
- Content must never suggest that this project is an official Guidewire product, programme, or certification.
- Logos and branded imagery, if used, must be clearly marked as trademarked and linked to the official trademark page.

### 6.3 User-Generated Content

- Contributors warrant that their submissions do not infringe any third-party intellectual property.
- Reports of potential IP or trademark concerns should be submitted via GitHub Issues and addressed promptly.

---

## 7. Privacy and Security

| Policy | Description |
|--------|-------------|
| **No data collection** | The project does not collect, store, or transmit any personal data |
| **No analytics** | No tracking scripts, cookies, or telemetry are deployed |
| **No authentication** | No user accounts, logins, or session management |
| **Public only** | All content and code is public; no secrets or credentials are stored |
| **Dependency security** | No external dependencies beyond GitHub's built-in tooling; regular security advisories are monitored |

---

## 8. Accessibility

The project commits to the following accessibility standards:

| Standard | Implementation |
|----------|---------------|
| **WCAG 2.1 AA** | All pages are designed to meet Level AA conformance |
| **Semantic HTML** | Proper use of headings, lists, tables, and landmarks |
| **Keyboard navigation** | All content is navigable using a keyboard alone |
| **Color contrast** | Text meets minimum contrast ratios (4.5:1 for normal text) |
| **Screen readers** | Images include descriptive alt text; tables are properly structured |
| **Responsive design** | Pages render correctly on all standard screen sizes |

---

## 9. Suggested Roles and Accountability

| Role | Responsibilities | Suggested Accountability |
|------|-----------------|--------------------------|
| **Maintainer** | Reviews PRs, manages releases, enforces governance | Active within 7 days of PR submission |
| **Content Lead** | Sets content standards, conducts quarterly audits | Publishes audit report after each cycle |
| **Reviewer** | Reviews incoming PRs for quality and accuracy | Provides feedback within 5 business days |
| **Contributor** | Submits content changes following guidelines | Follows the quality checklist before submitting |
| **Community Manager** | Engages with issues, welcomes new contributors | Responds to issues within 3 business days |

> **Note:** Specific individuals for these roles are **to be agreed** by the project community. Any active contributor may volunteer for any role.

---

*Last updated: 2026-12-04*
