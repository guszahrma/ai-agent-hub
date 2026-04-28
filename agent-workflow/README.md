# Agent-Driven Scrum Workflow

Welcome to the AI Agent Hub's image sorting and annotation project management center. This folder contains the documentation for our specialized multi-agent workflow.

## Overview
We employ a Scrum-like process where specialized AI agents handle specific phases of the software development lifecycle (SDLC). The goal is to maximize parallelism, ensure rigorous quality, and maintain a clear audit trail of requirements and architectural decisions.

## Documentation Index
1.  **[Agent Roles](roles.md):** Detailed breakdown of each agent's responsibilities.
2.  **[Workflow Lifecycle](workflow.md):** The step-by-step journey from Epic to "Done," including PO sign-off gates.
3.  **[Communication Protocol](communication.md):** Guidelines for using Discord and GitHub as our primary interaction platforms.

## Getting Started
To begin a new feature or fix:
1.  **Product Owner (User):** Create a new Epic or User Story in the project's GitHub Backlog.
2.  **Orchestrator:** Will detect the new item and notify the **Requirements Engineer**.
3.  **Requirements Engineer:** Will begin the refinement process.

## Key Principles
*   **Context Isolation:** Agents focus only on their specific domain (e.g., the Developer doesn't change requirements).
*   **PO as the Gatekeeper:** Critical transitions (Requirements -> Design, Design -> Code, PR -> Merge) require explicit user approval.
*   **Traceability:** Every code change must be linked back to an Architect's design and a Requirements Engineer's acceptance criteria.
