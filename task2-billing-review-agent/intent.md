# Customer Billing Review Agent

Barton Industrial Supply — AI agent for billing specialists to review customer payment behavior vs. agreed contract terms.

## Business challenge

Billing specialists at Barton Industrial Supply need to understand whether a customer's current payment behavior matches the agreed payment terms. Today, billing and contract information must be checked separately across different systems. An AI agent is needed to bring this information together, highlight differences, and help billing specialists identify what requires attention — without modifying any records.

## Business Goals & Success Criteria

| Metric | Baseline | Target | Timeline | Process / Capability | Source |
|--------|----------|--------|----------|----------------------|--------|
| Time to complete a customer billing review | — | Reduce by 50% | — | Accounts Receivable Review | user |
| % of billing discrepancies identified before escalation | — | Increase to 90% | — | Invoice to Cash | user |

## Key Milestones

1. **Customer Identified** — Billing specialist provides a customer name or ID to initiate the review.
2. **Billing Data Retrieved** — Agent fetches current invoice and payment data for the customer.
3. **Contract Terms Retrieved** — Agent fetches agreed payment terms from the contract.
4. **Discrepancy Analysis Completed** — Agent compares billing behavior against contract terms and highlights differences.
5. **Review Summary Delivered** — Agent produces a Customer Billing Review Summary with a justified recommendation or declines out-of-scope requests clearly.

## Business Architecture (RBA)

### End-to-End Process

Finance — Invoice to Cash (generic)

### Process Hierarchy

```
Finance (E2E)
└── Invoice to Cash (generic)
    └── Process accounts receivables and collect payment (BPS-366)
        └── Process accounts receivable (AR)
        └── Process disputes
```

### Summary

The billing review challenge maps to the "Process accounts receivables and collect payment" sub-process (BPS-366) under Finance / Invoice to Cash, covering AR management, dispute processing, and billing data preparation.

## Fit Gap Analysis

| Requirement (business) | Standard asset(s) found | API ORD ID | MCP Server ORD ID | MCP Server Version | Gap? | Notes |
|------------------------|------------------------|------------|-------------------|--------------------|------|-------|
| Retrieve customer billing / invoice data | SAP S/4HANA (Collections Mgmt, Open Item Mgmt) | `sap.s4:apiResource:CE_BILLINGDOCUMENT_0001:v1` | — | — | Yes | No MCP server found; custom MCP tool or mock capability required |
| Retrieve customer contract payment terms | SAP S/4HANA (Customer Payment Collaboration) | `sap.s4:apiResource:API_SUBSQNT_BILLG_DOC_SBI_SRV:v1` | — | — | Yes | No MCP server found; Contract Information capability to be mocked |
| Compare billing behavior vs. contract terms | AI reasoning layer | — | — | — | No | Handled by agent logic |
| Decline out-of-scope requests | Agent guardrails / system prompt | — | — | — | No | Implemented via agent instructions |

### Key findings

- SAP S/4HANA Cloud covers AR and billing processes (BPS-366) with mandatory capabilities for Collections, Dispute, and Open Item Management.
- Two billing OData APIs are available (`CE_BILLINGDOCUMENT_0001`, `API_SUBSQNT_BILLG_DOC_SBI_SRV`); no pre-built MCP servers exist for them.
- Contract information APIs (Ariba, S/4 Contract) are not available in this landscape — capabilities will be provided as mock tools.
- The agent must be strictly read-only; no write operations, credits, or collection actions permitted.
- Testing will use generated mock data for both Customer Billing Information and Contract Information capabilities.

## Recommendations

### Customer Billing Review AI Agent

#### Executive Summary

Read-only Python AI agent combining billing and contract data for specialist review.

#### Recommended Solution

A pro-code Python AI agent (A2A protocol) with two MCP tool capabilities: **Customer Billing Information** (retrieves invoice/payment data) and **Contract Information** (retrieves agreed payment terms). The agent uses either or both capabilities depending on the request, performs a comparison analysis, and produces a structured Customer Billing Review Summary. Out-of-scope requests are declined via system prompt guardrails. Testing uses generated mock data.

#### Recommended solution category

AI Agent

#### Intent fit
92%
