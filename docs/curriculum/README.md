# Curriculum: Guidewire Learning Hub

> **Disclaimer:** This curriculum map is part of the *Guidewire Learning Hub*, an independent educational project. It is **not** an official Guidewire training programme or certification path.

---

## 1. Introduction

This curriculum provides a structured learning path through the insurance domain and the Guidewire Suite. It is designed for learners at all levels — from insurance newcomers to experienced software engineers transitioning into the Guidewire ecosystem.

Each module includes **prerequisites** and **learning outcomes** to guide learners through a progressive journey.

---

## 2. Curriculum Map

### Module 1: Insurance Domain Foundations

**Prerequisites:** None (introductory level)

| Learning Outcome | Description |
|-----------------|-------------|
| Understand insurance basics | Core concepts: risk, premium, coverage, claims, underwriting |
| Insurance business models | Direct vs. broker channels, P&C vs. Life, distribution strategies |
| Regulatory environment | Key regulations and compliance frameworks in insurance |
| The claims lifecycle | From first notice of loss (FNOL) to settlement and recovery |
| Billing and policy administration | Premium calculation, endorsements, renewals, cancellations |

---

### Module 2: Guidewire Platform Architecture

**Prerequisites:** Module 1 (Insurance Domain Foundations)

| Learning Outcome | Description |
|-----------------|-------------|
| Guidewire Suite overview | Understand the role of PolicyCenter, ClaimCenter, and BillingCenter |
| Shared services | Entities, workflows, rules, and data model across applications |
| Guidewire Cloud | Cloud deployment model, environments, and configuration |
| Integration layer | Enterprise Cloud Services (ECS), REST APIs, event framework |
| Configuration vs. customisation | Guidewire's approach to configurable, extensible applications |

---

### Module 3: PolicyCenter

**Prerequisites:** Module 2 (Guidewire Platform Architecture)

| Learning Outcome | Description |
|-----------------|-------------|
| Policy lifecycle | Quote, bind, issue, endorse, renew, cancel |
| Product configuration | Creating and managing insurance products in PolicyCenter |
| Rating and pricing | Rating engines, rating tables, and calculation flows |
| User interfaces | PolicyCenter UI configuration and custom screens |
| Policy administration | Day-to-day policy management tasks and workflows |

---

### Module 4: ClaimCenter

**Prerequisites:** Module 2 (Guidewire Platform Architecture)

| Learning Outcome | Description |
|-----------------|-------------|
| Claims lifecycle | FNOL, investigation, evaluation, settlement, recovery |
| Claims workflows | Task management, assignment, and approval processes |
| Reserving and payments | Reserve types, payment calculations, and recoveries |
| Fraud detection | Common fraud indicators and integration with detection systems |
| Litigation management | Managing legal proceedings and third-party claims |

---

### Module 5: BillingCenter

**Prerequisites:** Module 2 (Guidewire Platform Architecture)

| Learning Outcome | Description |
|-----------------|-------------|
| Billing models | Monthly, quarterly, annual billing cycles and plans |
| Invoice generation | Invoice calculation, payment processing, and allocations |
| Collections management | Dunning, past due notices, and payment plans |
| Financial integrations | Payment gateways, banks, and general ledger interfaces |
| Billing adjustments | Credits, refunds, and proration handling |

---

### Module 6: Integration and API Development

**Prerequisites:** Module 2 (Guidewire Platform Architecture)

| Learning Outcome | Description |
|-----------------|-------------|
| Enterprise Cloud Services (ECS) | Design and consume ECS services |
| REST API development | Building and testing REST endpoints in Guidewire |
| Event framework | Publishing and subscribing to application events |
| Third-party integrations | Common integration patterns with external systems |
| API security | Authentication, authorisation, and rate limiting |

---

### Module 7: Quality Engineering

**Prerequisites:** Module 2 (Guidewire Platform Architecture)

| Learning Outcome | Description |
|-----------------|-------------|
| Testing strategies | Unit, integration, system, and acceptance testing |
| Automated testing | Guidewire testing frameworks and best practices |
| Performance testing | Load testing and performance benchmarking |
| Test environment management | Setting up and managing test environments |
| Defect management | Bug tracking, root cause analysis, and resolution |

---

### Module 8: Cloud and DevOps

**Prerequisites:** Module 2 (Guidewire Platform Architecture)

| Learning Outcome | Description |
|-----------------|-------------|
| Cloud infrastructure | AWS/GCP/Azure foundations for insurance applications |
| CI/CD pipelines | Automated build, test, and deployment workflows |
| Infrastructure as code | Terraform and configuration management |
| Containerisation | Docker and Kubernetes for Guidewire deployments |
| Monitoring and observability | Logging, alerting, and performance monitoring |

---

### Module 9: Advanced Delivery

**Prerequisites:** At least one of Modules 3–8

| Learning Outcome | Description |
|-----------------|-------------|
| Solution design | Architecting scalable Guidewire solutions |
| Agile delivery | Sprint planning, backlog management, and estimation |
| Data migration | Strategies for migrating legacy data to Guidewire |
| Go-live and hypercare | Cutover planning, validation, and post-launch support |
| Continuous improvement | Feedback loops, retrospectives, and process optimisation |

---

## 3. Recommended Learning Path

```
Level 1 ────────────────▶ Level 2 ────────────────▶ Level 3
Insurance Foundations     Guidewire Architecture    Role-based tracks
                                                          │
                                          ┌───────────────┼───────────────┐
                                          ▼               ▼               ▼
                                    PolicyCenter    ClaimCenter     BillingCenter
                                          │               │               │
                                          └───────────────┼───────────────┘
                                                          ▼
                                               Module 6: Integration & API
                                                          ▼
                                            Module 7: Quality Engineering
                                                          ▼
                                            Module 8: Cloud & DevOps
                                                          ▼
                                            Module 9: Advanced Delivery
```

---

## 4. Learning Notes

- **Self-paced:** All modules are designed for independent study.
- **No certification:** This curriculum does not lead to any official certification.
- **Complementary:** Content complements, but does not replace, official Guidewire documentation and training.
- **Open contributions:** Learners and practitioners are welcome to contribute improvements via pull requests.

---

*Last updated: 2026-12-04*
