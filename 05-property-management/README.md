# 05 — AI Property Management Operations Assistant

**Industry:** Residential and commercial property management, estate agencies and landlords  
**Status:** Concept / Planning Stage

## 1. Executive summary

This proposal describes a central operations assistant for tenant requests, maintenance coordination, property records and routine communication. It gives property managers a structured view of open issues, helps classify maintenance requests and supports coordination with approved contractors.

The system is intended to improve follow-through and visibility. It does not make legal, tenancy, eviction or emergency decisions.

## 2. Business problem

Property managers may receive maintenance requests through phone calls, email, messaging apps and office visits. Details can be incomplete, updates may not reach the right person and managers may struggle to track contractor attendance, approvals and completion evidence. Tenants and property owners can become frustrated when they do not know whether a request has been received or what happens next.

The workflow differs across single-property landlords, residential portfolios, commercial buildings and facilities operators. The initial scope should focus on a defined property type and maintenance process.

## 3. Proposed solution

- Provide a tenant portal and approved communication channels for maintenance requests.
- Collect property, unit, issue description, preferred access time and supporting photos.
- Classify the request into a suggested category and urgency using explicit rules.
- Immediately display emergency guidance supplied and approved by the property operator; direct emergencies to the client's established human response route.
- Create a work order and assign it to an internal team or approved contractor.
- Track quote requests, approvals, appointment windows, attendance and completion evidence.
- Send status updates to tenants and owners according to communication permissions.
- Maintain a property and asset history for recurring faults and maintenance planning.
- Report on open work orders, response times, contractor performance and recurring issues.

## 4. System architecture

```mermaid
flowchart TD
    A[Tenant Portal / Email / Approved Messaging] --> B[Request Intake]
    B --> C[Identity and Property Verification]
    C --> D[Request Record]
    D --> E[(Property and Work Order Database)]
    D --> F[AI Classification and Summary]
    F --> G[Rules-Based Urgency Check]
    G --> H{Emergency or sensitive?}
    H -->|Yes| I[Human Escalation / Client Emergency Process]
    H -->|No| J[Maintenance Queue]
    J --> K[Manager Review and Assignment]
    K --> L[Contractor / Technician]
    L --> M[Appointment and Completion Evidence]
    M --> N[Manager Close-out]
    N --> O[Tenant / Owner Updates]
    E --> P[Maintenance History and Reporting]
    I --> P
```

**Architecture notes:** AI classification is advisory. Emergency handling must use client-approved rules and escalation contacts. The property manager controls work-order approval, contractor assignment and close-out.

## 5. Functional requirements

- Tenant and staff authentication with property/unit access controls.
- Request intake with photos, attachments and structured issue details.
- Property, unit, tenant, owner, asset and contractor records.
- Configurable issue categories and urgency rules.
- Work-order creation, assignment, status and due dates.
- Quote submission and approval workflow.
- Appointment scheduling and access coordination.
- Tenant and owner notifications with communication history.
- Completion evidence, notes and maintenance history.
- Contractor directory and performance reporting.
- Search, export and audit logs.

## 6. Non-functional requirements

- Mobile-first tenant and contractor workflows.
- Secure handling of addresses, access instructions and contact information.
- Reliable notifications and retry handling.
- Clear auditability of changes to work orders and approvals.
- Configurable service hours, escalation rules and retention.
- Ability to support multiple property portfolios with strict data separation.

## 7. Security and responsible operation

- Enforce access by portfolio, property, unit and role.
- Never expose another tenant's personal information or maintenance history.
- Do not store door codes or access credentials in ordinary free-text fields; use restricted, short-lived access workflows if required.
- Encrypt personal data and uploaded images; scan attachments.
- Require human approval for contractor spend, lease changes, rent changes, compensation and other material actions.
- Do not make tenant screening, eviction, legal eligibility or rent-setting decisions.
- Establish a clear emergency escalation process; AI must not be the only emergency response channel.
- Define retention, consent and disclosure rules with the property operator and relevant legal advisers.

## 8. Integrations and dependencies

Potential integrations include property-management software, email, calendar, SMS or approved messaging providers, contractor portals, accounting systems and document storage. Access to existing tenant, unit and work-order data must be assessed. Payment collection is not required for the initial maintenance-focused scope and would need a separate security and compliance review.

## 9. Delivery roadmap

| Phase | Work | Exit criteria |
|---|---|---|
| 1. Discovery | Map property types, request flow, emergency process and roles | Approved workflow and escalation matrix |
| 2. Core records | Property, unit, tenant, contractor and work-order data | Access boundaries verified |
| 3. Intake and triage | Tenant request form, attachments and classification | Requests captured with correct ownership |
| 4. Maintenance workflow | Assignment, quotes, scheduling and close-out | End-to-end work-order scenarios pass |
| 5. Notifications and reports | Status messages, owner view and operational dashboards | Users validate information and permissions |
| 6. Pilot | Selected properties and contractor group | Response and resolution metrics reviewed |

## 10. Indicative costs and commercial model

Indicative USD planning ranges:

- **Discovery and process mapping:** $500–$2,000.
- **MVP for one portfolio and maintenance workflow:** $6,000–$16,000.
- **Multi-portfolio platform with property-system integrations:** $16,000–$40,000+.
- **Monthly operation:** $100–$1,200+, depending on users, properties, storage, notifications and support.

Possible commercial models include setup and migration fees, monthly pricing by property/unit or portfolio, and optional integration/support packages. SMS and third-party software charges should be itemised.

## 11. Success measures

Measure time to acknowledge a request, time to assign, time to first contractor contact, time to completion, overdue work orders, repeat maintenance issues, tenant update frequency, contractor attendance and tenant satisfaction. Compare similar property types and issue categories rather than relying on a single overall average.

## 12. Risks and exclusions

Risks include inaccurate issue descriptions, emergency misclassification, contractor availability, poor property records and privacy exposure. This proposal excludes emergency dispatch guarantees, legal advice, tenant screening decisions, eviction decisions, rent collection and autonomous approval of contractor payments.

## 13. Client discovery questions

- What property types and portfolio size are in scope?
- How do tenants currently submit maintenance requests?
- Which property-management system holds the current records?
- How are emergency issues identified and escalated?
- Who approves quotes and contractor expenditure?
- What tenant, owner and contractor access rules apply?

**Planning note:** No software has been implemented or deployed under this proposal.