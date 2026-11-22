# Product Requirements Document (PRD)

**Title:** Customer Billing Review Agent
**Date:** 2026-11-17
**Owner:** Barton Industrial Supply — Finance / Billing Operations
**Solution Category:** AI Agent

---

## Product Purpose & Value Proposition

**Elevator Pitch:**
Billing specialists waste time switching between billing and contract systems to identify payment discrepancies. This agent brings both sources together in a single conversational interface, highlights what requires attention, and delivers a structured review summary in seconds.

**Business Need:**
Billing and contract information currently live in separate systems. Specialists must manually correlate invoice data with contractual payment terms — a slow, error-prone process. An AI agent that unifies both data sources and performs the comparison automatically will reduce review time and improve the quality of decisions.

**Expected Value:**
- Reduce time to complete a customer billing review by 50%
- Increase the rate of billing discrepancies identified before escalation to 90%

**Product Objectives:**
1. Retrieve and present accurate customer billing information on demand
2. Retrieve and present contractual payment terms on demand
3. Perform a structured comparison and surface discrepancies for complete reviews
4. Decline out-of-scope requests clearly and consistently

---

## Business Metrics

| Metric | Baseline | Target | Timeline | Process / Capability | Source |
|--------|----------|--------|----------|----------------------|--------|
| Time to complete a customer billing review | — | Reduce by 50% | — | Accounts Receivable Review | user |
| % of billing discrepancies identified before escalation | — | Increase to 90% | — | Invoice to Cash | user |

---

## Requirements

### Must-Have Requirements

**REQ-01: Billing-Only Review**
- **Problem to Solve:** Specialist needs current billing status for a customer without contract context.
- **User Story:** As a billing specialist, I need to retrieve billing information for a specific customer so that I can review open invoices and payment activity quickly.
- **Acceptance Criteria:**
  - Given a customer name or ID, when the user requests billing information only, then the agent returns current invoice data and payment status for that customer.
- **Priority Rank:** 1

**REQ-02: Contract-Only Review**
- **Problem to Solve:** Specialist needs to check agreed payment terms without billing context.
- **User Story:** As a billing specialist, I need to retrieve contract payment terms for a specific customer so that I understand the agreed conditions.
- **Acceptance Criteria:**
  - Given a customer name or ID, when the user requests contract information only, then the agent returns the applicable payment terms from the contract.
- **Priority Rank:** 2

**REQ-03: Complete Customer Billing Review**
- **Problem to Solve:** Specialist needs a combined view of billing behavior vs. contract terms to identify what requires attention.
- **User Story:** As a billing specialist, I need a side-by-side comparison of billing data and contract terms so that I can identify discrepancies and take appropriate action.
- **Acceptance Criteria:**
  - Given a customer name or ID, when a full review is requested, then the agent retrieves both billing and contract data, identifies differences, and produces a Customer Billing Review Summary with a justified recommendation.
- **Priority Rank:** 3

**REQ-04: Out-of-Scope Request Handling**
- **Problem to Solve:** The agent must not take or suggest actions outside its read-only advisory scope.
- **User Story:** As a billing specialist, when I ask the agent to perform an action outside its scope (e.g., apply a credit, initiate collections), I need a clear refusal so that I understand what the agent can and cannot do.
- **Acceptance Criteria:**
  - Given any request that involves modifying invoices, contracts, payment terms, credits, write-offs, or initiating collection actions, the agent declines clearly and explains its read-only scope.
- **Priority Rank:** 4

**REQ-05: Read-Only Enforcement**
- **Problem to Solve:** The agent must never modify data in any system.
- **User Story:** As a compliance officer, I need the agent to be strictly read-only so that no financial records are changed without proper authorization.
- **Acceptance Criteria:**
  - The agent has no write-capable tools. All tools are read-only. No side effects are produced in any system.
- **Priority Rank:** 5

---

## Solution Architecture

**Architecture Overview:**
A Python-based AI agent (A2A protocol) running on SAP Joule Studio, equipped with two MCP tools — Customer Billing Information and Contract Information. The agent reasons over the tools' output to produce structured reviews or decline requests. Testing uses generated mock data.

**Key Components:**
- **Customer Billing Review Agent** — Python AI agent (A2A), hosted on Joule Studio runtime
- **Customer Billing Information MCP Tool** — retrieves current invoice and payment data for a customer (mock-backed for testing)
- **Contract Information MCP Tool** — retrieves contractual payment terms for a customer (mock-backed for testing)

**Integration Points:**
- SAP S/4HANA Billing Document API (`CE_BILLINGDOCUMENT_0001`) — future live integration; mock data used initially
- Contract data source — future live integration; mock data used initially

---

## Automation & Agent Behaviour

**Automation Level:** Autonomous agent (read-only advisory)

**Actions the system performs without human approval:**
- Retrieves billing data for a named customer
- Retrieves contract payment terms for a named customer
- Compares billing behavior against contract terms and generates a summary

**Actions that require human review or approval:**
- All follow-up actions based on the review (e.g., contacting the customer, applying credits) — explicitly out of scope for the agent

**Model or engine used:** SAP Generative AI Hub (LLM via Joule Studio)

**Knowledge & data sources accessed:**
- Customer Billing Information capability (mock data for testing; S/4HANA billing API for production)
- Contract Information capability (mock data for testing; contract system for production)

**Tools or connectors invoked:**
- `get_customer_billing_information` (read-only): retrieves open invoices, payment history, and billing status for a customer
- `get_contract_information` (read-only): retrieves agreed payment terms and contract conditions for a customer

**Guardrails & fail-safes:**
- Agent must never modify invoices, contracts, payment arrangements, or financial records
- Agent must never initiate collection actions or apply credits/write-offs
- Out-of-scope requests are declined with a clear explanation
- If a customer is not found, the agent informs the user and stops
- Agent does not retain data between sessions

---

## Agent Extensibility & Instrumentation

**Agent Extensibility:**
- The agent is designed with two capability extension points: `Customer Billing Information` and `Contract Information`
- Additional capabilities (e.g., dispute history, credit limit check) can be added as new MCP tools without modifying core agent logic
- System prompt and guardrails are externalized for easy refinement

**Business Step Instrumentation:**
All five business milestones are instrumented with structured log statements to support observability in production. Log pattern: `[MILESTONE_ID].[achieved|missed]: [description]`

---

## Milestones

### M1: Customer Identified
- **Description:** The billing specialist provides a valid customer name or ID to initiate the review.
- **Achieved when:** The agent resolves the customer identifier and confirms the customer exists.
- **Log on achievement:** `M1.achieved: customer identified successfully`
- **Log on miss:** `M1.missed: customer could not be identified — review not started`

### M2: Billing Data Retrieved
- **Description:** The agent fetches current invoice and payment data for the customer.
- **Achieved when:** The Customer Billing Information tool returns a valid response.
- **Log on achievement:** `M2.achieved: billing data retrieved for customer`
- **Log on miss:** `M2.missed: billing data retrieval failed or returned empty`

### M3: Contract Terms Retrieved
- **Description:** The agent fetches agreed payment terms from the contract.
- **Achieved when:** The Contract Information tool returns a valid response.
- **Log on achievement:** `M3.achieved: contract terms retrieved for customer`
- **Log on miss:** `M3.missed: contract terms retrieval failed or returned empty`

### M4: Discrepancy Analysis Completed
- **Description:** The agent compares billing behavior against contract terms and identifies differences.
- **Achieved when:** The agent has produced a structured comparison with at least one finding (match or discrepancy).
- **Log on achievement:** `M4.achieved: discrepancy analysis completed`
- **Log on miss:** `M4.missed: discrepancy analysis could not be completed — insufficient data`

### M5: Review Summary Delivered
- **Description:** The agent delivers a Customer Billing Review Summary with a justified recommendation, or declines the request if out of scope.
- **Achieved when:** The agent sends the final response to the user.
- **Log on achievement:** `M5.achieved: customer billing review summary delivered`
- **Log on miss:** `M5.missed: review summary not delivered`
