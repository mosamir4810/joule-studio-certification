# Financial Closing Assistant Extension — Stonebridge Equipment Group

Extend the SAP Financial Closing Assistant with company-specific closing escalation rules to identify and prioritize critical period-end closing issues across multiple legal entities.

## Business challenge

Stonebridge Equipment Group's finance team manages a complex period-end closing process involving hundreds of interdependent tasks, reconciliations, and document postings across multiple legal entities. The existing SAP Financial Closing Assistant lacks company-specific rules to identify critical closing issues, prioritize time-sensitive tasks, and prevent delays that could affect financial reporting deadlines. The current process requires up to two hours to identify and escalate critical closing issues, which must be reduced to 15 minutes.

## Business Goals & Success Criteria

| Metric | Baseline | Target | Timeline | Process / Capability | Source |
|--------|----------|--------|----------|----------------------|--------|
| Time to identify & escalate critical closing issues | 2 hours | 15 minutes | — | Financial Period-End Close / Closing Escalation | user |

## Key Milestones

- **Escalation Rules Active**: Company-specific escalation rules for Critical, Urgent, and Flag categories are defined and active in the extended assistant.
- **Consolidated Summary Delivered**: The extended assistant produces a prioritized closing escalation summary (Critical → Urgent → Flag) on demand.
- **Read-Only Enforcement Verified**: The extension has been confirmed to take no write actions; all recommendations are advisory only.

## Business Architecture (RBA)

### End-to-End Process

Finance – Record to Report (generic)

### Process Hierarchy

```
Finance (E2E)
└── Record to Report (generic)
    └── Perform accounting and financial close (BPS-413)
        └── Perform financial closing (BA-2679)
```

### Summary

The business challenge of identifying and escalating critical period-end closing issues maps directly to the "Perform accounting and financial close" sub-process (BPS-413) within the Finance Record to Report E2E process. The extension targets the monitoring and escalation aspect of this activity for an industrial equipment manufacturer with multiple legal entities.

## Fit Gap Analysis

| Requirement (business) | Standard asset(s) found | API ORD ID | MCP Server ORD ID | MCP Server Version | Webhook API ORD ID | Data Product ORD ID | Gap? | Notes / assumptions |
| ---------------------- | ----------------------- | ---------- | ----------------- | ------------------ | ------------------ | ------------------- | ---- | ------------------- |
| Identify posting errors > €100,000 (Critical) | SAP Advanced Financial Closing – Local/Group Financial Closing | — | — | — | — | — | Yes | All AFC APIs unavailable in this environment; rule implemented via agent instructions |
| Identify incomplete tasks with < 4 hours to deadline (Urgent) | SAP Advanced Financial Closing – Local Financial Closing | — | — | — | — | — | Yes | All AFC APIs unavailable; rule implemented via agent instructions |
| Identify overdue tasks blocking downstream dependencies (Flag) | SAP Advanced Financial Closing – Local/Group Financial Closing | — | — | — | — | — | Yes | All AFC APIs unavailable; rule implemented via agent instructions |
| Prioritized escalation summary (Critical → Urgent → Flag) | SAP Financial Closing Assistant (existing) | — | — | — | — | — | No | Covered by extending the Financial Closing Assistant with custom instructions |
| Read-only advisory mode | SAP Financial Closing Assistant (existing) | — | — | — | — | — | No | Enforced via extension instructions; no write tools invoked |

### Key findings

- The SAP Financial Closing Assistant (`sap.agtcloass:agent:financial-closing-assistant:v1`) is available and extensible via its default capability, supporting custom instructions and tool additions.
- All SAP Advanced Financial Closing (AFC) APIs discovered (9 total) are marked unavailable in this environment; the extension relies on the assistant's existing data access and custom escalation instructions.
- No MCP servers were found for AFC APIs in this environment; the gap is bridged through agent instruction-based escalation logic.
- SAP S/4HANA Cloud and SAP Advanced Financial Closing provide the underlying capabilities for local and group financial closing that the assistant orchestrates.
- The extension must be strictly read-only and advisory — enforced through explicit instruction constraints within the extension descriptor.

## Recommendations

### Extend Financial Closing Assistant with Company-Specific Escalation Rules

#### Executive Summary

Extend the Financial Closing Assistant with read-only closing escalation instructions.

#### Recommended Solution

Extend the existing SAP Financial Closing Assistant (`sap.agtcloass:agent:financial-closing-assistant:v1`) by adding company-specific closing escalation instructions to its default capability. The extension introduces three prioritized escalation rules:

1. **Critical – Immediate Action Required**: Closing documents with posting errors involving amounts exceeding €100,000.
2. **Urgent – Deadline Imminent**: Incomplete closing tasks with fewer than four hours remaining before the official period-end deadline.
3. **Flag – Schedule Risk**: Closing tasks that have passed their scheduled completion time and are blocking downstream dependencies.

The extension produces a consolidated closing escalation summary prioritized as Critical → Urgent → Flag, with each entry including the relevant task or document reference, escalation reason, and recommended next steps. If multiple escalation rules apply to the same item, all applicable conditions are identified. The extension operates in strict read-only mode — it does not post documents, complete tasks, approve entries, or modify the closing schedule.

#### Problem Statement

The finance team at Stonebridge Equipment Group currently requires up to two hours to manually identify and escalate critical closing issues during period-end close, risking delays to financial reporting deadlines. Automated, rule-based escalation within the existing Financial Closing Assistant will reduce this to 15 minutes.

#### Affected User Roles

- Finance Controllers / Period-End Close Managers
- Accounting Team Members handling closing tasks

#### Important factors

##### Preserves Existing Assistant Capabilities

The extension adds to the Financial Closing Assistant without modifying or replacing its existing orchestration of journal entry, accruals, clearing, and analytical capabilities.

##### Strict Read-Only Enforcement

All escalation logic is advisory. The extension explicitly prohibits posting, task completion, approval actions, or schedule modifications, ensuring compliance with audit and separation-of-duties requirements.

##### Multi-Legal-Entity Coverage

The escalation rules apply across all legal entities managed in the Financial Closing Assistant, supporting Stonebridge's multi-entity closing structure.

#### Potential risks

##### API Unavailability

SAP Advanced Financial Closing APIs are currently unavailable in this environment. The extension relies on the Financial Closing Assistant's existing data access; direct AFC API calls are not available.

##### Escalation Rule Calibration

Thresholds (€100,000, 4 hours) are fixed as specified. Future business changes may require updating these values in the extension instructions.

#### Recommended solution category

Agent Extension

#### Intent fit
95%
