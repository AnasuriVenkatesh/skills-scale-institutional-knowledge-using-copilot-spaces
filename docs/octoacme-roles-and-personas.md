# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## Additional Personas (new)

These additional personas capture common cross-functional responsibilities that affect planning, delivery, releases, and post-release measurement. Adding them helps reduce ambiguity and clarifies handoffs.

- Delivery Lead
  - Responsibilities: Coordinate sprint- and milestone-level planning, manage day-to-day delivery risks, ensure backlog readiness for upcoming iterations, track progress against milestones and commitments.
  - Interactions: Works closely with the Project Manager (PM) and Product Manager (PdM) to translate roadmap items into delivery plans; coordinates with Engineering Managers, Developers, and QA for capacity and quality; acts as the primary day-to-day point of contact for blockers and scheduling.
  - When to involve: During sprint planning, release cutover planning, and when resolving delivery blockers.

- Engineering Manager (EM)
  - Responsibilities: People management, capacity planning, career development for engineers, and technical roadmap alignment. Ensure team health and long-term maintainability decisions are considered during planning.
  - Interactions: Partners with Developers and Delivery Lead on staffing and technical trade-offs; escalates resourcing or hiring needs to PM; collaborates with Product on technical feasibility.
  - When to involve: During capacity planning, architecture decisions, and trade-off discussions that affect team scope.

- Tech Writer / Documentation Owner
  - Responsibilities: Maintain user-facing documentation, release notes, onboarding docs, API docs, and ensure documentation acceptance criteria are met before release.
  - Interactions: Collaborates with Developers, QA, and Product to gather implementation details and acceptance criteria; coordinates with Release Engineer to ensure docs are published with releases.
  - When to involve: When new user-facing behavior is added, when APIs change, or prior to production release.

- UX Researcher / Designer
  - Responsibilities: Conduct user research, produce design artifacts (wireframes, mockups), and validate usability of features.
  - Interactions: Works with PdM to shape requirements and prioritize user needs; collaborates with Developers to clarify UI/UX acceptance criteria and with QA to validate visual and interaction behavior.
  - When to involve: During discovery, design reviews, and prior to user-facing releases.

- Release Engineer / Build & Release Owner
  - Responsibilities: Maintain CI/CD pipelines, deployment automation, release orchestration, rollback procedures, and deployment verification steps (smoke tests).
  - Interactions: Coordinates deployments with Delivery Lead, on-call engineers, and Site Reliability/Operations teams; works with Security Reviewer for production safeguards.
  - When to involve: During release planning, pipeline changes, and production rollouts.

- Security Reviewer / Security SME
  - Responsibilities: Perform threat modeling, security reviews of designs and code, and ensure compliance and scanning requirements are met (SCA, SAST, dependency checks).
  - Interactions: Reviews designs/PRs with Developers and Product; escalates high-risk findings to Product Lead and Security on-call; advises on remediation and risk acceptance.
  - When to involve: For designs with sensitive data, externally-facing services, or when security risk is identified.

- Data Analyst / Measurement Owner
  - Responsibilities: Define success metrics, instrumentation requirements, set up tracking (events, dashboards), analyze results, and report on impact.
  - Interactions: Works with PdM to define measurable outcomes; partners with Developers to implement instrumentation; provides dashboards and insights for retrospectives and stakeholder reports.
  - When to involve: During planning (to define metrics), launch (to validate instrumentation), and post-release analysis.

### Examples of improved outcomes
- Clearer ownership and handoffs during planning, delivery, and incidents
- Faster decision-making with defined escalation and review responsibilities
- Higher release quality (documentation, security, and release processes covered)
- Measured outcomes with a named measurement owner to confirm impact

### Suggested placement and how to use
Add a new section titled "Additional Personas" (as above) in docs/octoacme-roles-and-personas.md. For each persona, include a short example scenario showing when to involve them (e.g., "Delivery Lead — escalate a multi-team dependency that blocks a sprint milestone").
