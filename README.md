# Guidewire Learning Hub

A beginner-first, visual and AI-enabled Guidewire learning platform, from insurance fundamentals to technical and career readiness.

> **Independent Initiative** — This project is an **independent educational initiative** and is **not affiliated with, endorsed by, or connected to Guidewire Software, Inc.** in any way. Guidewire and its trademarks are the property of their respective owners. This repository is created solely for learning and community purposes.

---

## 🎯 Project Purpose

The Guidewire Learning Hub provides a **structured, accessible, and visually engaging** learning path for individuals new to insurance technology and the Guidewire platform ecosystem. Whether you're exploring insurance fundamentals, diving into Guidewire architecture, or preparing for a career in insurtech, this repository offers curated documentation, a curriculum, and project roadmaps to guide your progress.

## 👥 Intended Audience

- **Students and career changers** entering the insurance technology space.
- **Business analysts, developers, and consultants** seeking to understand the Guidewire platform.
- **Self-motivated learners** who prefer structured, beginner-friendly documentation over vendor-only training.
- **Educators** looking for open learning resources to supplement their curricula.

## 📚 Learning Model

The learning platform follows a **progressive, tiered model**:

| Level | Focus | Description |
|-------|-------|-------------|
| **Foundation** | Insurance & Guidewire basics | Insurance domain knowledge, Guidewire product family overview, platform architecture |
| **Intermediate** | Application-level concepts | PolicyCenter, BillingCenter, ClaimCenter modules and their interactions |
| **Advanced** | Technical & integration topics | CloudSuite architecture, API design, data models, implementation patterns |
| **Career** | Professional readiness | Resume building, interview preparation, certification pathways, community engagement |

## 🏗️ Current Foundation Release Capabilities

The current (foundation) release of the Guidewire Learning Hub includes:

- **Domain fundamentals**: Insurance concepts, terminology, and the role of an Enterprise PolicySuite platform.
- **Product overview**: High-level descriptions of PolicyCenter, BillingCenter, and ClaimCenter.
- **Architecture documentation**: CloudSuite deployment models, integration patterns, and data architecture.
- **Curriculum structure**: A tiered learning path with modules, milestones, and assessment checkpoints.
- **Governance framework**: Contribution guidelines, project leadership, code of conduct, and decision-making processes.

Future releases will add hands-on labs, integration exercises, and advanced architecture deep-dives (see the [project roadmap](#-roadmap)).

## 📁 Repository Structure

```
guidewire-learning-hub/
├── README.md                    ← You are here
├── index.html                   ← GitHub Pages landing page
├── docs/
│   ├── README.md                ← Documentation index (linked below)
│   ├── PRODUCT_OVERVIEW.md      ← Insurance domain and Guidewire product family overview
│   ├── ARCHITECTURE.md          ← CloudSuite architecture, deployment, and integration
│   ├── ROADMAP.md               ← Project milestones and future development plans
│   ├── GOVERNANCE.md            ← Contribution standards, leadership, and code of conduct
│   └── curriculum/
│       └── README.md            ← Curriculum structure, learning paths, and milestones
└── (future: labs/, assets/, etc.)
```

### Documentation Index

| Document | Purpose |
|----------|---------|
| [docs/PRODUCT_OVERVIEW.md](docs/PRODUCT_OVERVIEW.md) | Insurance fundamentals and Guidewire product family |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | CloudSuite architecture and integration patterns |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Project roadmap and milestone tracking |
| [docs/GOVERNANCE.md](docs/GOVERNANCE.md) | Governance framework, leadership, and standards |
| [docs/curriculum/README.md](docs/curriculum/README.md) | Curriculum structure and learning paths |

## 💻 Local Preview Instructions

You can preview the documentation and landing page locally without GitHub Pages:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/quantum-rakhi/guidewire-learning-hub.git
   cd guidewire-learning-hub
   ```

2. **Preview the documentation (Markdown):**
   - Open any `.md` file in a Markdown previewer (VS Code, Typora, GitHub's web viewer).
   - Or use a static site generator like `mkdocs`:
     ```bash
     pip install mkdocs mkdocs-material
     mkdocs serve
     ```

3. **Preview the homepage (HTML):**
   - Open `index.html` directly in a browser: `file:///path/to/index.html`
   - Or serve it locally:
     ```bash
     python -m http.server 8000
     # Then visit http://localhost:8000
     ```

4. **Preview the full site on GitHub Pages** (requires push to `main`):
   - See the [GitHub Pages section](#-github-pages) below.

## 🌐 GitHub Pages

This repository is configured to publish to **GitHub Pages** using the **main branch root** as the source.

- **Expected project URL**: [https://quantum-rakhi.github.io/guidewire-learning-hub/](https://quantum-rakhi.github.io/guidewire-learning-hub/)
- **Pages source**: `main` branch, root folder (`/`)
- **Publication timing**: After pushing changes to `main`, it can take **a few minutes** for GitHub Pages to build and publish. Check the [Deployments](https://github.com/quantum-rakhi/guidewire-learning-hub/deployments/github-pages) page for status, or the **Actions** tab for build logs.

> ⏳ **Note**: If your changes don't appear immediately on the GitHub Pages URL, wait a few minutes and refresh. You can force a rebuild by pushing a new commit or toggling Pages settings.

## 🤝 Contribution Standards

We welcome contributions! Please read the following before getting started:

1. **Review [GOVERNANCE.md](docs/GOVERNANCE.md)** — Understand the governance framework, leadership roles, and code of conduct.
2. **Fork and clone** — Create your fork and open a feature branch from `main`.
3. **Follow documentation conventions**:
   - Use clear, beginner-friendly language.
   - Add tables or diagrams where they aid understanding.
   - Maintain consistent heading structure (`#`, `##`, `###`).
   - Link to other docs using relative paths (e.g., `[PRODUCT_OVERVIEW](docs/PRODUCT_OVERVIEW.md)`).
4. **Submit a Pull Request** — Describe your changes and link any relevant issues.
5. **Respect the scope** — This repository is for educational documentation. Do not add vendor-specific code, proprietary content, or paid-material references.

## ⚠️ Disclaimer

This project is an **independent educational initiative** and is **not affiliated with, endorsed by, or connected to Guidewire Software, Inc.** in any way. All product names, trademarks, and logos mentioned are the property of their respective owners. Use of these names is for identification and educational purposes only.

The content provided in this repository is for **learning purposes only** and does not constitute professional insurance, technology, or career advice. Always consult official Guidewire documentation and certified training materials for production guidance.

---

*Built for the learning community. Share, fork, and contribute!*
