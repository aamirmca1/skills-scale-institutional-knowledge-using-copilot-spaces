# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. This update expands on the core roles to include cross-cutting personas that improve clarity, accountability, and handoffs.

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

## Product Managers (PdM)

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers (PM)

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## QA / Testing

### Role Summary
QA ensures quality by validating acceptance criteria, running test plans, and collaborating on testability and automation.

### Responsibilities
- Define and run test plans
- Maintain test automation and regression suites
- Validate acceptance criteria and edge cases
- Report and track defects

### Typical Communication
- Test results to PM/PdM and Developers
- Bug triage with Developers and PM

---

## New and Expanded Personas

The following personas are added to clarify ownership and reduce handoff ambiguity. Each entry includes responsibilities, interactions with existing roles, decision ownership examples, and escalation touchpoints.

### Tech Lead

- Responsibilities:
  - Provide technical direction and architecture guidance
  - Make or drive architecture/design decisions for the team
  - Review complex or high-risk PRs
  - Mentor engineers and drive engineering standards
  - Ensure code quality, maintainability, and technical debt management
- Interaction:
  - Works closely with Developers on implementation and design details
  - Partners with PM/PdM to evaluate technical trade-offs and feasibility
  - Aligns with QA on testability and non-functional requirements
  - Escalates cross-team technical issues to Engineering Manager or Architecture Council
- Decision ownership examples:
  - Approves major design changes within team scope
  - Signs off on non-backwards-compatible internal APIs
- Escalation touchpoints:
  - Engineering Manager → Architecture Council or Platform teams

---

### Engineering Manager

- Responsibilities:
  - People leadership: staffing, growth, performance coaching
  - Capacity planning and resourcing commitments
  - Cross-team coordination and career development
  - Mitigate resourcing and team health risks
- Interaction:
  - Works with PM/Project Manager on resource commitments and scheduling
  - Partners with Tech Lead on delivery commitments and technical hiring needs
  - Escalates org-level resourcing issues to leadership
- Decision ownership examples:
  - Approves hiring and reallocation of engineering resources
- Escalation touchpoints:
  - Senior management / People Ops for headcount and policy issues

---

### UX / Product Designer (UX Lead)

- Responsibilities:
  - Lead user research and usability testing
  - Create interaction and visual designs and prototypes
  - Ensure accessibility and inclusive design
  - Define UX acceptance criteria
- Interaction:
  - Partners with PdM on requirements and prioritization
  - Works with Developers to implement designs and handoff assets
  - Coordinates with QA for usability and accessibility validation
- Decision ownership examples:
  - Approves final UI/UX for features prior to implementation sign-off

---

### Release / Platform Engineer

- Responsibilities:
  - Manage CI/CD pipelines, release automation, and deployment reliability
  - Maintain environment hygiene (staging, canary, production)
  - Create runbooks and automate release steps
  - Coordinate rollback and mitigation strategies
- Interaction:
  - Works with Developers to validate deployment readiness and automation requirements
  - Coordinates with PM on release windows and risk
  - Works with Security for compliance gating in pipelines
  - Informs on-call and SRE/Observability teams of changes affecting reliability
- Decision ownership examples:
  - Signs off on deployment automation and rollback procedures for a release
- Escalation touchpoints:
  - SRE/Platform lead and Engineering Manager for platform incidents

---

### Security / Compliance Representative

- Responsibilities:
  - Conduct threat modeling and security risk assessments
  - Review designs and PRs for security issues
  - Validate compliance requirements and remediation plans
  - Provide guidance on secure defaults and data-handling
- Interaction:
  - Reviews artifacts with Tech Leads and Developers
  - Advises PM on timeline impacts for security remediation
  - Coordinates with legal/compliance and incident response teams as needed
- Decision ownership examples:
  - Authorizes exceptions or approves remediation timelines for security findings
- Escalation touchpoints:
  - Security on-call and leadership for critical vulnerabilities

---

### Data Analyst / Measurement Lead

- Responsibilities:
  - Define success metrics and instrumentation requirements
  - Implement dashboards and run analyses to validate outcomes
  - Ensure events/metrics are well-documented and testable
- Interaction:
  - Works with PdM to translate product goals into measurable metrics
  - Partners with Developers to add telemetry and with QA to validate instrumentation
  - Provides insights to PM for status reporting and retrospectives
- Decision ownership examples:
  - Signs off on metric definitions used to evaluate feature success

---

### Customer Success / Support Liaison

- Responsibilities:
  - Surface customer feedback and severity-driven issues
  - Coordinate communications during incidents or major changes
  - Prioritize recurring support-driven enhancements or bugs
- Interaction:
  - Informs PdM/PM about customer impact and escalations
  - Collaborates with Developers and QA on reproduction and mitigation
  - Supports release notes and customer communications
- Decision ownership examples:
  - Drives prioritization of high-impact customer issues

---

## How to use these personas

- Add a short persona section to feature PR templates and project READMEs where role-specific signoffs are required.
- When planning work, explicitly name the role(s) responsible for each acceptance criterion and handoff.
- For cross-team work, include Tech Lead and Release Engineer contacts in the project board card or PR description.
- For security-sensitive changes, include the Security Representative in early design reviews.

## Role Decision Matrix (see companion file)
- A compact matrix mapping responsibilities and decision ownership is provided in docs/octoacme-personas-and-responsibilities-matrix.md to help quickly identify who to loop in for different scenarios.
