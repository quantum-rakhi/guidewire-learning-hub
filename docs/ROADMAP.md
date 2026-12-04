# Roadmap: Guidewire Learning Hub

> **Disclaimer:** This document describes the strategic roadmap for the *Guidewire Learning Hub* repository as an independent educational project. It is **not** an official Guidewire document.

---

## 1. Overview

The roadmap outlines the evolution of the Guidewire Learning Hub from a static documentation repository into a comprehensive, intelligent learning platform. The plan is structured into five phases, each with defined deliverables and exit criteria.

> **Note:** Dates and owners for each phase are **to be agreed** by the project community. This roadmap serves as a directional guide rather than a fixed schedule.

---

## 2. Phased Roadmap

### Phase 1 — Foundation

**Goal:** Establish a reliable, well-structured static documentation site.

| Deliverable | Description |
|-------------|-------------|
| Repository structure | Organised directory layout with `docs/`, `assets/`, `curriculum/` |
| Product overview | Executive summary, vision, objectives, audiences |
| Architecture guide | Static-first architecture, technology stack, deployment instructions |
| Basic styling | Responsive CSS, consistent typography, accessibility foundations |
| README | Project introduction, contribution guidelines, licensing |

**Exit Criteria:**

- All pages render correctly on desktop and mobile browsers.
- Content is version-controlled with clear commit history.
- GitHub Pages is enabled and serving content via HTTPS.
- At least 3 core documentation files are complete (PRODUCT_OVERVIEW, ARCHITECTURE, README).

---

### Phase 2 — Core Curriculum

**Goal:** Build out the structured curriculum content for insurance domain foundations and Guidewire platform architecture.

| Deliverable | Description |
|-------------|-------------|
| Insurance Foundations module | Risk, underwriting, claims, billing, distribution |
| Guidewire Platform Architecture module | PolicyCenter, ClaimCenter, BillingCenter overview |
| Curriculum README | Structured map with prerequisites and learning outcomes |
| Integration & API module | Guidewire Cloud, APIs, connectors, event frameworks |
| Quality Engineering module | Testing strategies, automation, CI/CD for Guidewire |

**Exit Criteria:**

- All 5 curriculum modules have substantive content (minimum 500 words each).
- Curriculum README maps prerequisites and learning outcomes for each module.
- Content has been reviewed by at least 2 contributors.

---

### Phase 3 — Role-based Learning

**Goal:** Tailor learning paths for specific professional roles.

| Deliverable | Description |
|-------------|-------------|
| Consultant track | Business analysis, requirements gathering, solution design |
| Developer track | PolicyCenter configuration, Groovy scripting, integrations |
| Quality Engineer track | Test design, automation frameworks, defect management |
| Architect track | Enterprise architecture, integration patterns, deployment |
| Cloud/DevOps track | Infrastructure as code, CI/CD pipelines, monitoring |

**Exit Criteria:**

- At least 3 role-based tracks have dedicated content.
- Each track includes a prerequisite checklist and learning outcomes table.
- Cross-references to relevant curriculum modules are established.

---

### Phase 4 — Experience Enhancements

**Goal:** Improve the learner experience with interactive features.

| Deliverable | Description |
|-------------|-------------|
| Client-side search | Markdown-based search with pre-built index |
| Progress tracking | Optional, localStorage-based progress saved locally |
| Self-assessment quizzes | Interactive HTML/JS quizzes with immediate feedback |
| Responsive navigation | Improved sidebar navigation and table of contents |
| Print/export support | Clean print styles for offline reading |

**Exit Criteria:**

- Search returns relevant results across all documentation within 100ms.
- Progress tracking is opt-in, device-specific, and never transmits data.
- At least 5 self-assessment quizzes are available and tested.
- Accessibility audit passes WCAG 2.1 AA guidelines.

---

### Phase 5 — Intelligent Learning (Future)

**Goal:** Introduce retrieval-grounded AI assistance for learners.

| Deliverable | Description |
|-------------|-------------|
| RAG integration | Optional self-hosted RAG system using documentation as knowledge base |
| AI-assisted Q&A | Learner queries answered from documentation content only |
| Personalised recommendations | Content suggestions based on reading history (local only) |
| Citation system | AI responses include source references from the documentation |

**Exit Criteria:**

- AI responses are grounded exclusively in the project's documentation.
- Learner data is processed locally and never transmitted to external services.
- AI assistance is clearly labelled as non-authoritative and non-certifying.
- Users can opt in or out of AI features independently.

---

## 3. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Contributor burnout | Medium | High | Rotating review responsibilities; async collaboration |
| Content drift | Medium | Medium | Regular review cadence; version labels |
| Trademark disputes | Low | High | Clear disclaimer; descriptive use only; consultation with legal if needed |
| GitHub Pages downtime | Low | Medium | Content is always available via git clone; no server dependency |
| Knowledge obsolescence | Medium | High | Periodic content reviews; link-check automation |

---

## 4. Governance Gates

Each phase transition requires a governance gate review:

| Gate | Trigger | Review Criteria |
|------|---------|----------------|
| Gate 1 → 2 | Phase 1 exit criteria met | Content quality; community feedback; resource availability |
| Gate 2 → 3 | Phase 2 exit criteria met | Curriculum completeness; learner usability; contribution flow |
| Gate 3 → 4 | Phase 3 exit criteria met | Track usability; technical feasibility; accessibility compliance |
| Gate 4 → 5 | Phase 4 exit criteria met | Security review; AI policy; user consent frameworks |

> **Note:** Specific dates and responsible reviewers are **to be agreed** by the project community.

---

## 5. Continuous Improvement

Beyond the five phases, the project will maintain a continuous improvement cycle:

1. **Community feedback** — Regular issue reviews and suggestion collections.
2. **Content audits** — Biannual reviews of content accuracy and completeness.
3. **Security scans** — Automated checks for broken links and vulnerable dependencies.
4. **Accessibility improvements** — Ongoing compliance with evolving WCAG standards.
5. **Open source contributions** — Welcoming and integrating community contributions.

---

*Last updated: 2026-12-04*
*Dates and owners: To be agreed.*
