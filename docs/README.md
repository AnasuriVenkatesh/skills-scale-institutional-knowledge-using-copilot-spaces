# OctoAcme Project Management Docs

OctoAcme follows a customer-first, iterative delivery approach that moves work through a clear lifecycle: Initiation (validate the problem, stakeholders, and success metrics with a lightweight Project One-pager), Planning (kickoff, prioritized backlog, estimates, and Definition of Done), Execution (iterative implementation with CI-backed PRs and QA), and Release & Close (staged deployment, post-deploy verifications, and a blameless retrospective). This structure ensures alignment before heavy investment and supports continuous learning after delivery.

Key workflows center on a project board (Backlog → Ready → In Progress → In Review → QA → Done), small, focused pull requests that include acceptance criteria and issue links, and automated CI that runs tests, linting, and security scans before review. Risk and dependency management use a Risk Register to capture, assess, and assign mitigations; cross-team dependencies are surfaced on the board and escalated during regular syncs.

Roles and communication are explicit: Product Managers (PdM) set outcomes and success metrics, Project Managers (PM) coordinate delivery and risks, Developers implement and maintain tests and docs, and QA validates acceptance criteria and test plans. Team rhythm includes short daily standups, weekly delivery syncs, sprint demos, and templated stakeholder updates; escalation paths (team → PM → Product Lead → Sponsor) and incident templates ensure timely, transparent communication.

Docs in this folder
- docs/octoacme-project-management-overview.md
- docs/octoacme-project-initiation.md
- docs/octoacme-project-planning.md
- docs/octoacme-execution-and-tracking.md
- docs/octoacme-release-and-deployment.md
- docs/octoacme-risks-and-communication.md
- docs/octoacme-retrospective-and-continuous-improvement.md
- docs/octoacme-roles-and-personas.md

How to use
- Keep this README as the central index for OctoAcme process docs and update it when individual documents change.
- Link this file from the repository root README or .copilot/ to improve discoverability for new teammates.
- If you propose changes to any process doc, open an issue (use the provided ISSUE_TEMPLATE) and follow the update workflow described in that template.
