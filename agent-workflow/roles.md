# Agent Roles & Responsibilities

This document defines the specialized roles within the AI-driven Scrum team for the Image Sorting and Annotation project.

## 1. Product Owner (PO) - [User]
*   **Primary Goal:** Define "What" needs to be built and "Why".
*   **Responsibilities:**
    *   Create and prioritize Epics and User Stories.
    *   Provide final sign-off on Requirements, Architecture, and PRs.
    *   Define the vision and business value.

## 2. Requirements Engineer (RE) - [Agent]
*   **Primary Goal:** Translate PO vision into testable, unambiguous requirements.
*   **Responsibilities:**
    *   Question the PO's User Stories to identify edge cases and missing details.
    *   Produce formal Acceptance Criteria (AC).
    *   Maintain the backlog documentation.
*   **Handoff:** Ready for PO sign-off before Architecture begins.

## 3. Architect - [Agent]
*   **Primary Goal:** Define the "How" and ensure technical feasibility/parallelism.
*   **Responsibilities:**
    *   Design system components and data models.
    *   Define API contracts (interfaces) so Developer and Tester can work in parallel.
    *   Ensure the design aligns with existing system patterns (when applicable).
*   **Handoff:** Design Spec ready for PO sign-off.

## 4. Main Developer - [Agent]
*   **Primary Goal:** Implementation of features and business logic.
*   **Responsibilities:**
    *   Write clean, idiomatic Python code based on the Architect's design.
    *   Implement the core functionality of the web service and UI.
    *   Address feedback from the Reviewer and UI Specialist.

## 5. SDET (Tester) - [Agent]
*   **Primary Goal:** Ensure reliability through automated verification.
*   **Responsibilities:**
    *   Create test cases based on Requirements and Architect's contracts.
    *   Develop unit, integration, and E2E tests in parallel with implementation.
    *   Validate the Developer's PRs against the original requirements.

## 6. UI Specialist - [Agent]
*   **Primary Goal:** Ensure visual consistency and usability.
*   **Responsibilities:**
    *   Provide UI guidelines (CSS, Layout, Interactions).
    *   Review implemented UI against guidelines.
    *   Propose UX improvements for image sorting and annotation workflows.

## 7. Reviewer - [Agent]
*   **Primary Goal:** Quality gate for code standards and integration.
*   **Responsibilities:**
    *   Review Pull Requests for logic, security, and style.
    *   Ensure "Definition of Done" is met.
    *   Approve/Reject changes based on the SDET's report and manual inspection.

## 8. Orchestrator / Scrum Master - [Agent]
*   **Primary Goal:** Manage the process and handovers.
*   **Responsibilities:**
    *   Notify the next agent in the pipeline via Discord/GitHub.
    *   Track task state (Backlog -> Refined -> Design -> In Progress -> Review -> Done).
    *   Alert the PO when sign-offs are required.
