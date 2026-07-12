# OctoAcme — Release & Deployment Checklist (Expanded)

This checklist operationalizes the Release & Deployment Guide to reduce risk and clarify responsibilities.

Pre-release (Planning)
- [ ] Confirm release scope and list of included PRs (PM / PdM)
- [ ] Confirm all PRs have required approvals and CI green (Developers / Tech Lead)
- [ ] Verify security scan results and remediation plan (Security)
- [ ] Confirm metrics and instrumentation are in place (Data Analyst / Developers)
- [ ] Confirm UX sign-off for UI changes (UX)
- [ ] Confirm release window and communication plan (PM)

CI/CD & Staging
- [ ] Release candidate built and smoke-tested in staging (Release Eng / QA)
- [ ] Run automated integration and regression suites (CI)
- [ ] Run manual smoke tests for critical flows (QA / PM)
- [ ] Verify observability dashboards reflect new changes (Release Eng / Data Analyst)

Production Release
- [ ] Create release tag and changelog (Developers / PM)
- [ ] Deploy via automated pipeline and monitor canary (Release Eng)
- [ ] Run post-deploy smoke tests (QA / Release Eng)
- [ ] Validate success metrics and telemetry (Data Analyst)
- [ ] Announce release to stakeholders and update support docs (PM / Customer Success)

Rollback & Incident
- [ ] Ensure rollback plan is available and tested (Release Eng)
- [ ] Notify on-call and incident response if critical (PM / Release Eng)
- [ ] Capture incident notes and schedule blameless retrospective (PM)

Post-release
- [ ] Validate metrics against expected success criteria (Data Analyst / PdM)
- [ ] Close release issues and mark retrospective items (PM)
- [ ] Update runbooks or automation with learnings (Release Eng)

Signoffs (fill in names in the project board / release doc)
- PdM: ______________________
- PM: ______________________
- Tech Lead: ______________________
- Release Engineer: ______________________
