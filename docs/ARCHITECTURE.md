# Architecture: Guidewire Learning Hub

> **Disclaimer:** This document describes the technical architecture of the *Guidewire Learning Hub* repository as an independent educational project. It is **not** an official Guidewire architecture document.

---

## 1. Static-First Architecture Diagram (Text)

```
┌─────────────────────────────────────────────────────┐
│                   Learner / Browser                  │
│   (Markdown reader / GitHub Pages static renderer)  │
└──────────────────┬──────────────────────────────────┘
                   │ HTTPS (read-only)
                   ▼
┌─────────────────────────────────────────────────────┐
│              GitHub Pages (Static Hosting)           │
│                                                     │
│  ┌─────────────────────────────────────────────┐    │
│  │              Static Assets                   │    │
│  │  - HTML (index.html, page templates)         │    │
│  │  - CSS (styling, responsive design)          │    │
│  │  - JavaScript (vanilla JS, no frameworks)    │    │
│  │  - Markdown content (docs/, curriculum/)     │    │
│  └─────────────────────────────────────────────┘    │
│                                                     │
│  ┌─────────────────────────────────────────────┐    │
│  │         Content Management (Git/GitHub)      │    │
│  │  - Content authored in Markdown              │    │
│  │  - Version-controlled via git                │    │
│  │  - Reviewed via pull requests                │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────┐
│            GitHub Repository (Source)                │
│  - Branch protection (main branch)                  │
│  - Pull request workflow                            │
│  - Issue tracking and discussions                   │
└─────────────────────────────────────────────────────┘
```

**Key Principle:** The entire system is **read-only for end users**. Learners access pre-built static pages. All content changes happen through the standard GitHub pull-request workflow.

---

## 2. Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Content Authoring** | Markdown (`.md`) | Portable, version-control friendly, GitHub-native rendering |
| **Markup** | HTML5 | Semantic structure; minimal vanilla HTML |
| **Styling** | CSS3 | No external CSS frameworks; custom, lightweight stylesheets |
| **Interactivity** | Vanilla JavaScript | No frameworks or build tools; simple DOM manipulation where needed |
| **Hosting** | GitHub Pages | Free, automatic HTTPS, integrated with the source repository |
| **Version Control** | Git (GitHub) | Industry-standard; supports branches, PRs, code review |

**Design Principles:**

- **No backend, no server-side processing** — everything is static.
- **No user accounts** — learners do not need to sign up or log in.
- **No client-side tracking** — no analytics scripts, cookies, or fingerprinting.
- **Content and UI separation** — Markdown files contain all learning content; HTML/CSS/JS handle presentation only.
- **Progressive enhancement** — the site works fully without JavaScript; JS only adds minor enhancements (e.g., search, navigation helpers).

---

## 3. Content and UI Separation

```
docs/                     ← Learning content (Markdown)
  ├── PRODUCT_OVERVIEW.md
  ├── ARCHITECTURE.md
  ├── ROADMAP.md
  ├── GOVERNANCE.md
  └── curriculum/         ← Curriculum map and module content
      └── README.md

index.html                ← Entry point; minimal HTML shell
assets/                   ← Static assets (CSS, JS, images)
  ├── css/
  │   └── styles.css      ← Primary stylesheet
  ├── js/
  │   └── app.js          ← Vanilla JS for minor interactivity
  └── img/                ← Images, diagrams, logos (descriptive use only)
```

**Separation Rules:**

- Content files contain **no HTML** — pure Markdown with optional Markdown tables and blockquotes.
- Presentation files (`index.html`, `*.css`, `*.js`) contain **no learning content** — only styling and logic.
- Images are **descriptive only** and not used for essential content (text should suffice).

---

## 4. Current Scope: No-Backend Design

| Aspect | Current State |
|--------|--------------|
| **Backend** | None — fully static |
| **User Accounts** | None — no authentication |
| **Data Collection** | None — no analytics, no cookies |
| **Database** | None — content lives in git |
| **APIs** | None — no external API calls |
| **Hosting** | GitHub Pages (free tier) |

This deliberate simplicity ensures:

- **Privacy:** Learners' data is never collected or stored.
- **Transparency:** The entire codebase is public and auditable.
- **Reliability:** Static hosting eliminates server failure risks.
- **Cost:** Free to operate, with no recurring infrastructure costs.

---

## 5. Proposed Future Evolution

### 5.1 Search

- **Near-term:** Markdown-based client-side search using a pre-built index (e.g., FlexSearch or Meilisearch static build).
- **Exit criteria:** Search returns relevant results across all documentation within 100ms; no server-side dependency.

### 5.2 Progress Tracking

- **Near-term:** Optional, opt-in localStorage-based progress saved locally to the learner's browser (never transmitted).
- **Exit criteria:** Learners can resume reading from their last position; data is device-specific and never synced to any server.

### 5.3 Assessments

- **Medium-term:** Self-assessment quizzes embedded as interactive HTML/JS components.
- **Exit criteria:** Quizzes provide immediate feedback; no results are stored or transmitted.

### 5.4 Retrieval-Grounded AI (Future)

- **Long-term:** Optional integration with an open-source, self-hosted RAG (Retrieval-Augmented Generation) system that answers learner questions using the documentation as the knowledge base.
- **Design principles:**
  - Learner queries are processed server-side by the user's own RAG instance.
  - The Learning Hub content is the **only** indexed source — no external knowledge.
  - AI assistance is clearly labelled as non-authoritative and never replaces official Guidewire documentation.

---

## 6. Security and Privacy Guardrails

| Guardrail | Description |
|-----------|-------------|
| **No data collection** | No analytics, cookies, or tracking scripts are included |
| **No authentication** | No login forms, no tokens, no session management |
| **Static-only** | No server-side code execution; no SQL, no server templates |
| **Open source** | All code is visible, auditable, and independently verifiable |
| **Descriptive trademarks** | Guidewire names used only descriptively; no misleading branding |
| **External links** | Any external links (e.g., to official docs) open in new tabs without referrer leaking (using `rel="noopener noreferrer"`) |

---

## 7. Deployment Instructions

### 7.1 Prerequisites

- A GitHub account with a repository for this project.
- GitHub Pages enabled on the `main` branch.

### 7.2 Enabling GitHub Pages

1. Navigate to **Settings → Pages** in the repository.
2. Under **Source**, select **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder.
4. Click **Save**.

### 7.3 Automatic Build

- GitHub Pages automatically converts Markdown and HTML files to static pages.
- No build step or CI/CD pipeline is required for basic content updates.
- Custom domain support is available via **Settings → Pages → Custom domain**.

### 7.4 Custom Domain (Optional)

1. Point your domain's CNAME record to `{username}.github.io`.
2. Enable **Enforce HTTPS** in the Pages settings.
3. Add the domain to **Settings → Pages → Custom domain**.

---

*Last updated: 2026-12-04*
