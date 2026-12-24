# Release Checklist: [Release name]

**Date:** [ ] **Owner:** [ ] **Decision to stop or roll back belongs to:** [ ]

## Before

- [ ] Acceptance criteria passed, including failure scenarios
- [ ] UAT signed off by a named person
- [ ] Permissions tested with each role
- [ ] Arabic and English checked, including right-to-left layout
- [ ] Tracking events verified in the test environment
- [ ] Data migration rehearsed, if there is one
- [ ] Rollback steps written and tried
- [ ] Support team knows what changes and what to say
- [ ] Release notes written for users, not developers

## During

- [ ] Released to a small group first, where possible
- [ ] One critical journey tested in production
- [ ] Errors and the primary metric watched

## Go or no-go

| Signal | Continue | Stop |
|---|---|---|
| Error rate | [ ] | [ ] |
| Critical journey | [ ] | [ ] |
| Support tickets | [ ] | [ ] |

## After

- [ ] Result compared with the PRD target
- [ ] Feedback collected from real users
- [ ] Follow-up work added to the backlog
- [ ] Old feature flag removed
- [ ] One lesson written down
