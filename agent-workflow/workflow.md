# Workflow Lifecycle & Handoffs

This document outlines the lifecycle of a task and the specific handoff requirements between agents.

## 1. Discovery Phase
*   **Trigger:** PO creates an Epic or User Story in the Backlog.
*   **Action:** **Requirements Engineer (RE)** reviews the story and asks questions via Discord/GitHub.
*   **Handoff:** RE produces a "Refined User Story" with Acceptance Criteria (AC).
*   **Gate 1 (PO Sign-off):** PO must approve the AC before moving to Design.

## 2. Design Phase
*   **Trigger:** PO approves Refined Story.
*   **Action:** **Architect** designs the technical solution, focusing on interface/API contracts.
*   **Handoff:** Architect produces a "Design Specification" (API contracts, DB schema changes, etc.).
*   **Gate 2 (PO Sign-off):** PO reviews the design for alignment with the product vision.

## 3. Implementation & Verification Phase (Parallel)
*   **Trigger:** PO approves Design Specification.
*   **Action A:** **Main Developer** starts coding the feature.
*   **Action B:** **SDET (Tester)** starts writing test cases and test automation code.
*   **Action C:** **UI Specialist** provides styling guidelines or specific UI components.
*   **Handoff:** Developer submits a Pull Request (PR) on GitHub.

## 4. Review & QA Phase
*   **Trigger:** PR is submitted.
*   **Action A:** **SDET** runs automated tests and reports results.
*   **Action B:** **Reviewer** performs code review and ensures logic correctness.
*   **Action C:** **UI Specialist** reviews the visual implementation.
*   **Handoff:** Reviewer provides a "Ready for Merge" status or requests changes.

## 5. Deployment & Closure
*   **Trigger:** Reviewer and SDET approve the PR.
*   **Gate 3 (PO Final Sign-off):** PO reviews the PR summary and (optionally) the live/staging version.
*   **Action:** **Orchestrator** merges the PR and closes the GitHub Issue.

---

## Handoff Matrix

| From | To | Channel | Requirement | PO Sign-off Needed? |
| :--- | :--- | :--- | :--- | :--- |
| PO | RE | GitHub Issue | Initial Story | Yes (Prioritization) |
| RE | Architect | Discord / GitHub | Approved AC | **YES** |
| Architect | Dev/Tester | Discord / GitHub | Design Spec / API Contract | **YES** |
| Dev/Tester | Reviewer | GitHub PR | Code + Tests | No (Automated) |
| Reviewer | PO | Discord | Approved PR | **YES** (Final Merge) |
