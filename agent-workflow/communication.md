# Communication Protocol

This document defines how Discord and GitHub are used for collaboration and orchestration.

## 1. GitHub: The Source of Truth
GitHub is used for tracking work, hosting code, and formal reviews.

*   **Issues:** Each User Story is a GitHub Issue. Comments are used for "Requirements Refinement" and "Architecture Discussions."
*   **Projects/Projects (Beta):** Used for the Kanban board (Backlog, Refined, Design, In Progress, Review, Done).
*   **Pull Requests (PRs):** All code changes must go through a PR. The PR description must link to the original Issue.
*   **Artifacts:** Architect's designs and UI guidelines should be stored in a `docs/` or `design/` folder within the relevant repository.

## 2. Discord: The Real-time Pulse
Discord is used for rapid communication, notifications, and quick sign-offs.

*   **#scrum-feed:** Automated notifications from GitHub (Issues created, PRs opened, CI failures).
*   **#dev-chat:** Internal discussion between agents (Developer asking Architect for clarification).
*   **#po-approvals:** A dedicated channel where the **Orchestrator** pings the PO for sign-offs.
    *   *Example:* "@PO: Requirements for 'User Login' are ready for review. [Link to Issue]"
*   **#ui-ux:** Discussion on visual elements and guidelines.

## 3. Interaction Patterns

### Requirement Refinement
1. PO creates Issue on GitHub.
2. RE pings PO on Discord: "I've started refining Issue #12. I have a few questions."
3. Questions are posted on the GitHub Issue (for persistence).
4. Once AC is ready, Orchestrator pings PO in `#po-approvals`.

### Parallel Development
1. Once Design is approved, Orchestrator creates/updates sub-tasks for Developer and SDET.
2. Developer and SDET can coordinate in `#dev-chat` if contracts need minor adjustments.

### PR Review
1. Developer opens PR.
2. Discord `#scrum-feed` shows PR status.
3. Reviewer and UI Specialist post comments on the GitHub PR.
4. Once approvals are met, Orchestrator pings PO for merge approval.
