# 04 — AI Recruitment & HR Operations Assistant

**Industry:** Recruitment agencies, staffing firms and internal HR teams  
**Status:** Concept / Planning Stage

## 1. Executive summary

This proposal focuses on administrative work around recruitment: collecting applications, extracting information into structured records, answering routine process questions, coordinating interviews and supporting onboarding administration. It is designed to give recruiters more time for conversations and professional judgement.

The system must not make final hiring, rejection, promotion or employment decisions. Selection remains with accountable human decision-makers.

## 2. Business problem

Recruitment teams manage applications, CVs, emails, interview availability, feedback and candidate questions across several tools. Re-entering candidate information and coordinating calendars can consume time and create delays. Candidates may receive inconsistent updates or have difficulty understanding the next step in a process.

The precise pain points differ between high-volume recruitment, specialist search and internal hiring. Discovery should map the current applicant tracking system (ATS), calendar tools, communication channels and candidate journey.

## 3. Proposed solution

1. Receive applications from approved career pages, email or ATS integrations.
2. Parse CVs into structured fields such as contact details, work history, education and stated skills, preserving a link to the original document.
3. Allow candidates to correct information and recruiters to review extracted data.
4. Answer process questions using approved role descriptions and recruitment policy.
5. Coordinate interview availability through calendar integrations, with candidate and interviewer confirmation.
6. Send reminders, rescheduling requests and status updates using approved templates.
7. Collect interview feedback and organise it for human review without generating an automated hiring recommendation.
8. Support onboarding checklists and document reminders after an authorised offer decision.

## 4. System architecture

```mermaid
flowchart TD
    A[Career Page / Email / ATS] --> B[Application Intake]
    B --> C[Consent and File Validation]
    C --> D[CV Parsing]
    D --> E[(Candidate Records)]
    E --> F[Recruiter Review Workspace]
    G[Approved Role and Process Content] --> H[Knowledge Retrieval]
    H --> I[Candidate FAQ Assistant]
    I --> J[Candidate Communication]
    F --> K[Interview Coordination]
    K --> L[Calendar Integration]
    L --> M[Candidate and Interviewer Confirmations]
    M --> N[Reminders and Status Updates]
    F --> O[Human Interview Feedback]
    O --> P[Onboarding Checklist]
    E --> Q[Audit, Retention and Reporting]
```

**Architecture notes:** The ATS should remain the source of truth where the client already has one. Parsing creates draft structured data for review. The assistant can organise information but must not rank candidates or decide who progresses.

## 5. Functional requirements

- Application intake and duplicate detection.
- CV/document parsing with field-level confidence and source traceability.
- Candidate profile review and correction.
- Job and process knowledge base with version control.
- Candidate FAQ assistant restricted to approved information.
- Interview availability collection and calendar scheduling.
- Rescheduling, cancellation and reminder workflows.
- Recruiter dashboard for outstanding actions and candidate status.
- Interview feedback collection and structured notes.
- Onboarding checklist and document-status tracking.
- Consent, retention, export and deletion workflows.

## 6. Non-functional requirements

- Accessible candidate experience across mobile and desktop.
- Secure handling of CVs, contact details and employment information.
- Reliable calendar synchronisation and time-zone handling.
- Clear audit trail for recruiter actions and candidate communications.
- Configurable retention and deletion rules.
- High availability for candidate-facing application periods.

## 7. Fairness, privacy and security

- Do not make or automate final hiring, rejection, ranking or promotion decisions.
- Do not infer protected characteristics or use proxies to score candidates.
- Avoid facial, voice, emotion or personality inference.
- Provide human review and a correction route for parsed candidate data.
- Explain what information is collected and why; obtain appropriate notices and consent where required.
- Restrict access by recruitment role and hiring team.
- Encrypt data, protect integrations and maintain access logs.
- Define retention periods and deletion procedures with legal/HR stakeholders.
- Test for disparate errors in parsing across document formats, languages and accessibility needs.
- Review applicable employment, privacy and AI laws in every jurisdiction where the system is used.

## 8. Integrations and dependencies

Potential integrations include ATS platforms, Microsoft 365/Google calendars, corporate email, career sites, e-signature tools and HR information systems. Connector scope depends on vendor API permissions, client licences and whether the ATS allows candidate records and workflow updates. Avoid creating a parallel candidate database if the ATS can serve as the authoritative system.

## 9. Delivery roadmap

| Phase | Work | Exit criteria |
|---|---|---|
| 1. Discovery | Map hiring workflow, ATS, roles, notices and retention | Approved scope and prohibited-use list |
| 2. Intake | Application capture, secure document storage and candidate records | Applications traceable and access controlled |
| 3. Parsing and FAQ | CV extraction, correction UI and approved knowledge retrieval | Parsing quality and FAQ boundaries reviewed |
| 4. Scheduling | Calendar availability, confirmations and reminders | End-to-end scheduling scenarios pass |
| 5. Pilot | One hiring team and selected roles | Recruiter and candidate feedback reviewed |
| 6. Readiness | Security, accessibility, fairness and legal review | HR/legal sign-off and operational ownership |

## 10. Indicative costs and commercial model

Indicative USD planning ranges:

- **Discovery and workflow design:** $750–$2,500.
- **MVP with intake, parsing and scheduling:** $7,500–$18,000.
- **Broader ATS/HRIS integrations and multi-team workflows:** $18,000–$45,000+.
- **Monthly operation:** $150–$1,500+, depending on application volume, document processing, hosting and support.

Possible commercial model: discovery fee, implementation milestones, monthly maintenance and usage-based document/model costs. Third-party ATS and calendar licences remain client costs unless explicitly included.

## 11. Success measures

Track application processing time, data correction rate, interview scheduling lead time, rescheduling rate, candidate response time, recruiter administrative hours, candidate satisfaction and onboarding checklist completion. Do not use automated hiring outcomes as a success metric.

## 12. Risks and exclusions

Risks include parsing errors, calendar conflicts, candidate data exposure, biased downstream use and changing employment regulations. The solution does not select candidates, assess personality, make employment recommendations, conduct automated background checks or replace recruiter judgement.

## 13. Client discovery questions

- Which ATS and calendar platform are used?
- What is the application volume and number of recruiters?
- Which steps create the most coordination work?
- Which candidate communications are approved for automation?
- What candidate notices, consent and retention rules apply?
- Which jurisdictions govern the recruitment process?

**Planning note:** No software has been implemented or deployed under this proposal.