# OctoAcme Project Management Documentation

## Welcome to OctoAcme Project Management

This directory contains the complete OctoAcme project management framework, a lightweight yet structured approach to delivering projects with clarity, accountability, and continuous improvement.

---

## Core Principles

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has named accountability
- **Data-informed**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

---

## Project Lifecycle at a Glance

The OctoAcme approach follows a five-phase lifecycle:

```
Initiation → Planning → Execution → Release → Retrospective
```

### Phase Overview

1. **Initiation**: Validate business need, identify stakeholders, define success metrics, and make a go/no-go decision
2. **Planning**: Break work into shippable increments, identify dependencies, align timelines, and create a prioritized backlog
3. **Execution**: Build, test, review, and iterate on features; manage daily standups, blockers, and quality assurance
4. **Release**: Standardize deployments to production, including pre-release checks, smoke tests, and rollback plans
5. **Retrospective**: Capture learnings, celebrate successes, and convert insights into actionable improvements

---

## Core Project Management Processes

### Team Rhythm & Cadence

OctoAcme maintains regular communication patterns to ensure alignment and transparency:

- **Daily standups** (15 min): Focus on progress, blockers, and dependencies
- **Weekly PM + Product Lead sync**: Align on priorities, risks, and next steps
- **Weekly delivery sync**: Show progress, flag risks, and review metrics
- **Sprint/Iteration planning**: Define scope, capacity, and acceptance criteria for each iteration
- **Demo/Review**: Showcase completed work at the end of each sprint or milestone
- **Monthly stakeholder updates**: Provide high-level status to business stakeholders
- **Retrospectives**: Held after sprints, releases, or important milestones to capture learnings

### Key Workflows

**Project Board Management**
- Use GitHub Projects with columns: Backlog → Ready → In Progress → In Review → QA → Done
- Each item includes acceptance criteria and linked issues

**Pull Request & Code Review**
- Keep PRs small (≤ 400 lines when possible)
- Include issue links and acceptance criteria in PR descriptions
- Require automated tests and linting to pass before review
- Require at least one approval before merging

**Quality & Testing Standards**
- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows before release
- Security scanning in CI pipeline
- Manual QA for feature acceptance when needed

### Risk & Dependency Management

Risk management is ongoing throughout the project lifecycle:

- **Risk Register**: Maintain a simple table capturing ID, Description, Impact, Likelihood, Owner, Mitigation Plan, and Status
- **Risk lifecycle**: Identify (planning and execution) → Assess (impact and likelihood) → Mitigate (actions and contingencies) → Monitor (weekly syncs)
- **Dependency tracking**: Mark cross-team dependencies in the project board and escalate during weekly syncs
- **Blocker escalation**: Level 1 (team triage) → Level 2 (PM escalates to Product Lead) → Level 3 (Sponsor-level for business-impacting issues)

### Stakeholder Communication

- Identify stakeholder groups and communication needs (engineering, sales, support, etc.)
- Use a single source of truth (project README or release doc) for status
- Provide regular updates (weekly or milestone-based)
- Use standardized templates for status updates and incident communication

### Metrics & Reporting

- Track velocity and burndown charts
- Monitor success metrics defined in the Project One-pager
- Use dashboards for key signals (errors, latency, usage)
- Measure impact of retrospective action items

---

## Core Roles

The OctoAcme framework defines clear accountability through three primary roles:

- **Project Manager (PM)**: Coordinates delivery, manages schedules, risks, and communications
- **Product Manager (PdM)**: Defines outcomes, prioritizes the backlog, and measures success
- **Development Team**: Implements features, collaborates on design and testability, participates in estimation

See [Roles and Personas](./octoacme-roles-and-personas.md) for detailed descriptions of all roles and responsibilities.

---

## Documentation Guide

### Start Here

- **[Project Management Overview](./octoacme-project-management-overview.md)** — Concise introduction to OctoAcme principles, roles, and key artifacts

### By Project Phase

| Phase | Document | Use When |
|-------|----------|----------|
| **Initiation** | [Project Initiation](./octoacme-project-initiation.md) | Starting a new project; need to validate business need and secure stakeholder alignment |
| **Planning** | [Project Planning](./octoacme-project-planning.md) | Creating a detailed plan; breaking work into actionable backlog items with acceptance criteria |
| **Execution** | [Execution & Tracking](./octoacme-execution-and-tracking.md) | Managing day-to-day delivery; running standups, tracking progress, and managing blockers |
| **Release** | [Release & Deployment](./octoacme-release-and-deployment.md) | Preparing for production release; standardizing deployment process and rollback procedures |
| **Closure** | [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) | Closing out a sprint or release; capturing learnings and converting insights into improvements |

### Cross-Cutting Concerns

- **[Risk Management & Communication](./octoacme-risks-and-communication.md)** — Identify, assess, monitor, and communicate risks and dependencies throughout the project lifecycle
- **[Roles and Personas](./octoacme-roles-and-personas.md)** — Detailed descriptions of PM, Product Manager, Developers, QA, and Stakeholders

---

## Key Artifacts

Projects in OctoAcme maintain the following artifacts:

- **Project Charter / One-pager**: Problem statement, objectives, success metrics, stakeholders, timeline
- **Roadmap and Release Plan**: High-level features and delivery timeline
- **Sprint/Iteration Backlog**: Prioritized work items with acceptance criteria
- **Risk Register**: Active risks, mitigation plans, and status
- **Project Board**: Real-time tracking of work status (GitHub Projects)
- **Definition of Done**: Team-agreed checklist for work completion
- **Retrospective Notes**: Learnings, action items, and follow-up owners

---

## Quick Tips for Teams

1. **Keep the Project Charter updated** in your project repository
2. **Add process-specific context** to your project's `.copilot/` folder if using Copilot Spaces
3. **Use the phase-specific documents** as checklists during each stage of your project
4. **Reference risk and communication documents** continuously—don't just create them at the start
5. **Schedule retrospectives early** and capture action items immediately after each sprint or release
6. **Make decisions visible**: Document decisions in issues, PRs, or meeting notes so future team members can understand the "why"

---

## Questions or Feedback?

The OctoAcme documentation is a living resource. If you find gaps, have questions, or want to improve these docs, please open an issue in the repository using the **"Add Content to Project Management Process Docs"** issue template.

---

**Last Updated**: July 2026  
**Framework Version**: 1.0
