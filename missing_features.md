# Missing Features Report

This document outlines the discrepancies between the requirements specified in `pla.md` and the current state of the codebase. It serves as a guide for the AI coding agent to identify and implement missing functionality.

## 1. User Management (FR-UM)

| ID | Feature | Status | Details |
| :--- | :--- | :--- | :--- |
| **FR-UM-008** | **Impersonation** | 🔴 **Missing** | The ability for administrators to impersonate students for support purposes is not implemented. No "Impersonate" button or session handling logic exists in `student-management-page.tsx` or `auth-context.tsx`. |
| **FR-UM-014** | **ACRA Integration** | 🔴 **Missing** | Integration with ACRA for Singapore company validation is not implemented. No API handlers or services found for external business registry verification. |
| **FR-UM-001** | **SIS Integration** | 🟡 **Mocked** | Student Information System (SIS) integration is simulated via local storage or mock data. Real-time API or batch sync with an actual SIS is not implemented. |
| **FR-UM-022** | **Faculty Workload** | 🟡 **Partial** | Basic faculty management exists, but automated workload tracking and alerts for "at-risk" placements are not fully implemented in the logic layer. |

## 2. Placement Management (FR-PM)

| ID | Feature | Status | Details |
| :--- | :--- | :--- | :--- |
| **FR-PM-015** | **WSDEG Multi-block** | 🔴 **Missing** | The logic for Work-Study Degree (WSDEG) multi-block placements (Block 1, 2, 3A/3B) is missing. No specialized handlers found in `src/lib` to manage block-specific progress or transitions. |
| **FR-PM-016** | **WSDEG Employer Tracking** | 🔴 **Missing** | Logic to track employer relationships across specific WSDEG blocks is not implemented. |
| **FR-PM-005** | **Overseas Logic** | 🟡 **UI Only** | The "Overseas Opportunity" fields exist in the UI (`overseas-opportunity-fields.tsx`), but the specific UST process workflows (FR-IM-012) and approval routing are not fully implemented in the backend logic. |

## 3. Search & Matching (FR-SM)

| ID | Feature | Status | Details |
| :--- | :--- | :--- | :--- |
| **FR-SM-005** | **AI Skills Extraction** | 🔴 **Missing** | Explicitly marked as `AI_SKILLS: false` in `src/lib/constants.ts`. The API call to extract skills from profiles/resumes is a TODO. |
| **FR-SM-004** | **AI Matching** | 🔴 **Missing** | Explicitly marked as `AI_MATCHING: false`. The logic to calculate match percentages based on skills/profile is missing or stubbed. |

## 4. Internship Management (FR-IM)

| ID | Feature | Status | Details |
| :--- | :--- | :--- | :--- |
| **FR-IM-012** | **UST Process** | 🔴 **Missing** | The specific "Unsafe Travel" (UST) two-part approval workflow (In-Principal vs Final) for overseas internships is not implemented in the logic layer. |
| **FR-IM-016** | **Risk Management** | 🟡 **Partial** | "At-risk" identification logic is minimal. Automated flagging based on attendance/performance patterns is not fully robust. |
| **FR-IM-018** | **FTP Conversion** | 🔴 **Missing** | Logic for "Full-Time Placement" (FTP) conversion tracking and analytics is not found. |

## 5. Event Management (FR-EM)

| ID | Feature | Status | Details |
| :--- | :--- | :--- | :--- |
| **FR-EM-021** | **Virtual Integration** | 🔴 **Missing** | Integration with Zoom/MS Teams APIs to auto-generate meeting links is not implemented. The system currently uses manual link entry. |
| **FR-EM-014** | **QR Check-in** | 🟡 **Partial** | QR code generation logic exists in UI components, but the backend verification and real-time attendance marking logic is mocked. |

## 6. Communication (FR-CM)

| ID | Feature | Status | Details |
| :--- | :--- | :--- | :--- |
| **FR-CM-006** | **Email Analytics** | 🔴 **Missing** | Tracking of open rates, click-through rates, and bounce handling is not implemented. `communication-handlers.ts` contains types but no active tracking logic. |
| **FR-CM-001** | **Template Editor** | 🟡 **UI Only** | The WYSIWYG email template editor is a basic text area or simple component; advanced variable injection and layout design are limited. |

## 7. Feedback & Survey (FR-FS)

| ID | Feature | Status | Details |
| :--- | :--- | :--- | :--- |
| **FR-FS-007** | **Sentiment Analysis** | 🔴 **Missing** | Automated sentiment analysis on open-ended responses is not implemented. |
| **FR-FS-001** | **Complex Branching** | 🟡 **Partial** | The survey builder UI exists (`unified-builder-page.tsx`), but complex conditional branching logic (skip logic based on answers) is not fully supported in the handler validation. |

## 8. Non-Functional Requirements (NFR)

| ID | Feature | Status | Details |
| :--- | :--- | :--- | :--- |
| **NFR-SEC-006** | **Audit Logging** | 🔴 **Missing** | No centralized audit logging service found. Actions (like user edits, permission changes) are not being systematically logged to a tamper-proof record. |
| **NFR-SEC-001** | **SSO Integration** | 🟡 **Mocked** | SAML/OAuth integration is mocked. Real authentication against institutional IdPs (ACT, TMU, NTU) is not configured. |
| **NFR-PERF-002** | **Performance** | ❓ **Unknown** | Database indexing and query optimization (required for <1s response) cannot be verified in this frontend-heavy prototype structure. |

## Summary of Critical Gaps for AI Agent

To make the system fully functional according to `pla.md`, the AI Agent should prioritize:

1.  **Backend Logic for WSDEG:** Implement the multi-block state machine.
2.  **Impersonation:** Add `impersonateUser(adminId, targetUserId)` to `auth-context.tsx`.
3.  **Audit System:** Create a `src/lib/audit-logger.ts` service and hook it into all sensitive actions.
4.  **Integration Stubs:** Create clearer interfaces for SIS/ACRA integrations so they can be easily connected to real APIs later.
5.  **AI Services:** Implement the `extractSkills` and `calculateMatch` functions in `common-handlers.ts`, even if using a rule-based fallback initially.
