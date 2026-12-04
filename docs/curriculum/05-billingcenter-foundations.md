# Module 5 — BillingCenter Foundations

> **Last reviewed:** 2026-12-04
> **Confidence of all claims:** Conceptual unless explicitly sourced to Tier 1/2 material per [SOURCE_STANDARDS.md](../SOURCE_STANDARDS.md).

---

## Prerequisites

- [Module 1: Insurance Domain Foundations](01-insurance-domain-foundations.md) — understanding of insurance billing concepts (premium, invoice, payment plan).
- [Module 2: Guidewire Platform Overview](02-guidewire-platform-overview.md) — familiarity with the InsuranceSuite and configuration model.

## Learning Outcomes

By the end of this module, learners will be able to:

1. Explain the concept of a billing account and its relationship to policies.
2. Describe invoice generation, payment plans, and installment structures.
3. Understand receipt processing, adjustments, and reconciliation.
4. Explain delinquency management and collections workflows.
5. Design scenario-based test cases for billing center operations.

---

## 1. The BillingCenter Overview

BillingCenter is the billing and finance management system within the Guidewire InsuranceSuite. It manages the financial relationship between the insurer and the policyholder, handling the complete billing lifecycle from invoice generation through payment receipt and reconciliation.

> **Conceptual note:** The billing concepts described in this module represent general industry practice. The actual implementation in Guidewire BillingCenter is highly configurable and varies by insurer.

---

## 2. Billing Lifecycle (Illustrative)

```
Billing Account → Invoice Generation → Payment Plan → Payment/Receipt → Adjustment → Delinquency → Reconciliation
```

> **Illustrative disclaimer:** This diagram is illustrative and does not represent a definitive or exhaustive workflow. Actual behavior may differ based on product version, configuration, and implementation choices.

### 2.1 Billing Account

A **billing account** is the primary container for all financial transactions related to a policy holder or group of related policies.

**Key concepts:**

- A single policy holder may have multiple billing accounts (e.g., separate accounts for auto and homeowners policies).
- A billing account may also cover multiple policies under a multi-policy discount arrangement.
- The billing account tracks the aggregate financial position — total balances, payment history, and delinquency status.
- Credit information (if stored) may be maintained at the billing account level.

### 2.2 Invoice Generation

An **invoice** is a request for payment generated based on the billing schedule and policy events.

**Invoice triggers:**

- **Initial billing:** Generated when a new policy is bound or a billing relationship is established.
- **Endorsement billing:** Generated when a policy change (endorsement) affects the premium — additional charge or credit.
- **Renewal billing:** Generated at each renewal term with the updated premium.
- **Adjustment billing:** Generated when manual adjustments are applied (e.g., rate corrections, prorations).

**Invoice components:**

- Policy number(s) covered.
- Coverage period (effective to expiration dates).
- Itemized charges (base premium, taxes, fees, surcharges).
- Credits or deductions (discounts, prior payments).
- Total amount due and due date.

### 2.3 Payment Plans and Installments

Most insurers offer **payment plans** that allow the policy holder to spread the premium over multiple payments rather than paying in full upfront.

**Common payment plan types:**

| Plan Type | Description |
|---|---|
| **Pay-in-full** | Single payment for the entire policy term. |
| **Monthly** | Premium divided into 12 equal (or adjusted) monthly payments. |
| **Semi-Annual** | Premium divided into two payments. |
| **Quarterly** | Premium divided into four payments. |
| **Annual** | One payment per policy term. |
| **Custom** | Insurer-specific installment schedules. |

**Installment concepts:**

- **Installment:** A single scheduled payment within a payment plan.
- **Payment plan configuration:** Determines the number of installments, due dates, and whether installment fees apply.
- **Auto-pay:** The policy holder authorizes automatic payments from a bank account or credit card.

### 2.4 Receipt Processing

A **receipt** is created when a payment is received. It documents:

- Payment amount and date.
- Payment method (cash, check, credit card, electronic funds transfer).
- Applied invoices (which invoices the payment is allocated against).
- Remaining balance on the billing account.

**Payment allocation:**

- Payments are typically applied to invoices in chronological order (oldest first).
- Partial payments may be applied to specific invoices or spread across multiple invoices.
- Overpayments create a credit balance on the billing account.

### 2.5 Adjustments

An **adjustment** is a manual or automated correction to a billing account or invoice.

**Types of adjustments:**

| Type | Description |
|---|---|
| **Credit** | A negative charge that reduces the amount owed (e.g., cancellation credit, error correction). |
| **Debit** | A positive charge that increases the amount owed (e.g., additional premium, late fee). |
| **Proration** | A proportional adjustment for mid-term changes (e.g., canceling a monthly policy after 3 months). |
| **Write-off** | An adjustment to remove an uncollectible balance from the ledger. |

### 2.6 Delinquency Management

**Delinquency** occurs when a payment is not received by its due date. BillingCenter manages delinquent accounts through automated workflows:

**Delinquency stages:**

1. **Past Due (1-30 days):** Late notices are sent. Late fees may be assessed.
2. **Overdue (31-60 days):** Escalated collection notices. Payment plans may be offered.
3. **Critical (61-90 days):** Policy cancellation may be initiated. Regulatory notices may be required.
4. **Cancelled:** Policy coverage is terminated due to non-payment. Reinstatement may be possible (subject to underwriting review).

> **Conceptual note:** Regulatory requirements for cancellation notices, grace periods, and reinstatement rules vary by jurisdiction. The above stages are representative, not prescriptive.

### 2.7 Reconciliation

**Reconciliation** is the process of matching payments received to invoices issued and ensuring the financial ledger is accurate.

**Reconciliation activities:**

- **Daily reconciliation:** Matching bank deposits to payment receipts.
- **Invoice-to-payment matching:** Verifying that each invoice has the correct payment allocation.
- **Account balance verification:** Confirming that the sum of individual invoice balances equals the billing account balance.
- **General ledger posting:** Transferring billing data to the insurer's financial accounting system.

---

## 3. Common QA Scenario Tests

| Scenario | Description | Expected Result |
|---|---|---|
| New policy billing | A new policy is bound with monthly payment plan | Invoice generated; payment plan created with 12 installments; first invoice due immediately. |
| Endorsement additional premium | Policy holder adds a vehicle mid-term | Endorsement invoice generated for the additional premium; payment plan adjusted. |
| Payment on time | Full payment received by due date | Invoice marked as paid; no delinquency triggered. |
| Partial payment | Payment received that is less than the invoice amount | Partial payment applied; remaining balance carried forward; delinquency may be triggered on the unpaid portion. |
| Overpayment | Payment exceeds the total amount owed | Credit balance created on billing account; credited against future invoices. |
| Delinquency workflow | Payment not received within 30 days | Late notice sent; late fee assessed; status updated to past due. |
| Cancellation for non-payment | Policy cancelled after 60 days delinquency | Policy cancelled; prorated refund or balance due calculated; cancellation notice sent. |
| Reconciliation mismatch | Bank deposit does not match payment receipts | Exception flagged for manual review; reconciliation report generated. |

---

## 4. Knowledge Checks

### Question 1
What is a **billing account**?
- [ ] A single invoice for one policy.
- [x] A container for all financial transactions related to a policy holder or group of policies.
- [ ] A payment plan option.
- [ ] A delinquency notice.

> **Answer:** A billing account is a container for all financial transactions related to a policy holder or group of policies.

### Question 2
What triggers an **endorsement invoice**?
- [ ] A new policy is bound.
- [x] A policy change (endorsement) affects the premium.
- [ ] A payment is received.
- [ ] A reconciliation is performed.

> **Answer:** An endorsement invoice is generated when a policy change affects the premium.

### Question 3
What happens when a payment exceeds the amount owed?
- [ ] The excess is lost.
- [x] A credit balance is created on the billing account.
- [ ] The policy is automatically cancelled.
- [ ] A new invoice is generated.

> **Answer:** Overpayments create a credit balance that is applied against future invoices.

### Question 4
What is the first stage of **delinquency management**?
- [ ] Policy cancellation.
- [x] Past due — late notices sent, late fees may be assessed.
- [ ] Critical — policy cancellation initiated.
- [ ] Reconciliation.

> **Answer:** The first delinquency stage is past due (1-30 days), where late notices are sent.

---

## 5. Sources &amp; Version Caveats

| Source | Tier | URL |
|---|---|---|
| Billing concepts (invoice, payment plan, receipt, adjustment, delinquency, reconciliation) | 4 | Standard insurance billing industry texts and financial management guidance |
| BillingCenter product description | 5 | [Guidewire Resources](https://www.guidewire.com/en/resources) — high-level only |
| QA scenario tests | 5 | Conceptual based on standard billing center testing practices |

- All BillingCenter-specific claims are labeled **Conceptual**.
- No UI paths, entity names, API signatures, or configuration examples are provided.
- **Last reviewed:** 2026-12-04.
- **Disclaimer:** This module is produced by the Guidewire Learning Hub, an independent educational initiative. It is not affiliated with, endorsed by, or certified by Guidewire Systems, Inc.

---

*Next: [Module 6 — Quality Engineering Foundations](06-quality-engineering-foundations.md)*
