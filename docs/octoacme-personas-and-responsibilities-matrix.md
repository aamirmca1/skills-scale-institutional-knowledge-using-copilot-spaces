# Personas and Responsibilities Matrix

This quick-reference matrix maps common responsibilities to the core and extended personas to speed decision-making and make handoffs explicit.

| Responsibility / Task | Developers | Tech Lead | Eng Manager | PdM | PM | QA | UX | Release Eng | Security | Data Analyst | Customer Success |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Implement feature code | X | review |  |  |  |  |  |  |  |  |  |
| Architecture decision |  | X (owner) | advise |  |  |  |  |  |  |  |  |
| Accept feature (business) |  |  |  | X (owner) |  |  |  |  |  |  |  |
| Release sign-off |  |  |  |  | X (owner) |  |  | X (owner) |  |  |  |
| Security review |  |  |  |  |  |  |  |  | X (owner) |  |  |
| Instrumentation & metrics |  |  |  | X / Data Analyst |  |  |  |  |  | X (owner) |  |
| Customer impact triage |  |  |  |  |  |  |  |  |  |  | X (owner) |

Notes:
- "X (owner)" indicates the primary decision owner for that responsibility.
- Use this matrix to populate PR templates and project checklists.
