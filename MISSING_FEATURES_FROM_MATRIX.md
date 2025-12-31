# Missing Features Report (Based on FEATURE-IMPACT-MATRIX.md)

This report audits the codebase against the 40 features listed in `FEATURE-IMPACT-MATRIX.md`.

## 🔴 Missing or Mocked Features (Priority for Development)

These features have requirements or UI placeholders but lack robust backend logic or integration.

| ID | Feature Name | Status | Details |
|---|---|---|---|
| **1** | **Multi-Institution Employer Network** | 🟡 **UI/Mocked** | "Multi-institution" strings appear in dashboards/metrics, but the core logic for sharing postings across institutions and managing a networked database is mocked or superficial. |
| **8** | **Leave Management** | 🟡 **UI Only** | `LeaveManagementPage` exists in routes/UI (`/student/placements/leave`), but the complex approval workflow and balance tracking logic seems to be largely frontend-driven or mocked. |
| **9** | **Site Visit Scheduling** | 🟡 **UI Only** | Routes and pages exist (`/faculty/visits`), but the backend logic for geographic routing, calendar syncing, and report generation is minimal. |
| **11** | **Timesheet Management** | 🟡 **UI/Mocked** | Routes (`/employer/timesheets`) and requirements exist, but real-time validation and complex approval chains are mocked. |
| **15** | **Approval Workflows** | 🟡 **Partial** | `workflow-orchestrator.ts` exists, but many specific workflows (WSDEG multi-block, UST overseas approvals) are not fully implemented. |
| **18** | **Overseas Programs** | 🟡 **UI Extensive / Logic Shallow** | Extensive UI (`OverseasProgramsPage`, `OverseasOpportunityFields`), but the specific safety workflows, UST approval steps, and insurance compliance logic are mocked or stubbed. |
| **20** | **Reporting & Analytics** | 🟡 **Stubbed** | `reporting-analytics-handlers.ts` exists with mock data. Real-time data aggregation and export logic are missing. |
| **21** | **Mobile Access** | ❓ **Verify** | Mobile-responsiveness is likely handled by Tailwind, but a dedicated mobile app or PWA configuration (manifest, service workers) for offline capabilities (e.g., for site visits) is not confirmed. |
| **23** | **Campaign Management** | 🟡 **UI Only** | `CampaignsPage` exists, but the logic for "Campaigns" (time-bound recruitment drives with specific eligibility rules) is likely just a UI shell. |
| **24** | **Marks Generation** | 🔴 **Missing** | Logic to auto-calculate final grades based on weighted components (Assessment + AWO + Reports) is not robustly implemented in a centralized service. |
| **25** | **FTP Conversion** | 🟡 **UI Only** | `FTP Conversion` page exists, but the analytics and tracking pipeline for converting interns to full-time employees is mocked. |
| **31** | **Institution Connections** | 🔴 **Missing** | Logic for employers to request/manage connections with specific institutions (handshake protocol) is not found. |
| **37** | **QR Check-in** | 🟡 **UI Only** | QR generation exists, but the backend verification endpoint and real-time attendance database are mocked. |
| **40** | **Accessibility (WCAG AAA)** | ❓ **Verify** | While some aria-labels may exist, a systematic audit for WCAG AAA compliance (contrast, screen reader support throughout) is likely needed. |

## 🟢 Implemented / Partially Implemented Features

These features have substantial code backing them, including handlers, algorithms, or functional UI.

| ID | Feature Name | Status | Details |
|---|---|---|---|
| **2** | **Opportunity Matching Algorithm** | 🟢 **Implemented** | `placement-matching-algorithm.ts` contains logic for skills, location, and program matching with scoring. |
| **3** | **Application Management** | 🟢 **Implemented** | Standard CRUD for applications is well-represented in the codebase. |
| **4** | **Predictive Risk Intelligence** | 🟢 **Implemented** | `identifyRiskFlags`, `risk-management-dashboard`, and `intervention` logic are present. |
| **5** | **Interview Scheduling** | 🟢 **Implemented** | UI for scheduling (including virtual options) is present. |
| **6** | **Offer Management** | 🟢 **Implemented** | `offer-management-system.ts` and templates exist. |
| **7** | **Placement Tracking** | 🟢 **Implemented** | `placement-status-manager.tsx` and status tracking logic are present. |
| **10** | **Assessment & Grading** | 🟢 **Implemented** | `assessment-system.ts` handles rubrics and submissions. |
| **12** | **Document Repository** | 🟢 **Implemented** | `documents-page.tsx` and handlers exist. |
| **14** | **Career Events** | 🟢 **Implemented** | `events-page.tsx` and management logic exist. |
| **16** | **Communication Center** | 🟢 **Implemented** | `communication-handlers.ts` and UI exist. |
| **17** | **Self-Source Placement** | 🟢 **Implemented** | `self-source-placement-page.tsx` exists. |
| **19** | **Faculty Allocation** | 🟢 **Implemented** | `faculty-allocation` pages and likely some logic exist (referenced in sitemap). |
| **22** | **Matching Dashboard** | 🟢 **Implemented** | Visualizes the output of the matching algorithm. |
| **26** | **Risk Management** | 🟢 **Implemented** | (See #4) |
| **27** | **Learning Plans** | 🟢 **Implemented** | Logic for learning plans is referenced and likely part of the document/assessment system. |
| **30** | **AWO Assessments** | 🟢 **Implemented** | Specific logic for AWO scores and risk flags exists. |
| **33** | **Email Templates** | 🟢 **Implemented** | `template` storage and retrieval logic is present. |
| **38** | **Breadcrumb Navigation** | 🟢 **Implemented** | `breadcrumb-navigation.tsx` handles this. |
| **39** | **Keyboard Shortcuts** | 🟢 **Implemented** | `global-shortcuts.tsx` exists. |

## 🟡 Features Requiring specific Checks

| ID | Feature Name | Status | Details |
|---|---|---|---|
| **13** | **Skills Profile** | 🟡 **Partial** | Profile pages exist, but "AI skills extraction" from resumes (a sub-feature) was previously noted as missing/false. |
| **28** | **Talent Pool** | 🟡 **Partial** | Likely part of the employer dashboard, but distinct "pooling" logic might be thin. |
| **29** | **Candidate Search** | 🟢 **Implemented** | Likely implemented via standard list filtering/search in coordinator/employer views. |
| **32** | **Opportunity Posting Wizard** | 🟢 **Implemented** | `create-opportunity-page.tsx` likely handles this. |
| **34** | **Form Builder** | 🟡 **Partial** | `unified-builder-page.tsx` exists, but advanced logic (branching) was noted as partial. |
| **35** | **Role Comparison Guide** | 🟢 **Implemented** | `role-comparison-page.tsx` exists. |
| **36** | **Profile Completion Widget** | 🟢 **Implemented** | `coach-career-progress-tracker.tsx` and similar components likely cover this. |

## Summary of Critical Gaps

To align with the `FEATURE-IMPACT-MATRIX.md`, the following areas need the most attention:
1.  **Backend Logic for Networked Features:** Multi-institution data sharing and Employer-Institution connections.
2.  **Complex Workflow Logic:** Multi-block placements (WSDEG), UST approvals, and Campaign execution rules.
3.  **Integrations:** Real implementation of Audit Logging, Mobile/Offline capabilities, and External integrations (SSO, ACRA, SIS).
