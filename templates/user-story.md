# User Story

**Title:** [Verb + object, for example "Cancel one passenger"]

**As a** [specific user], **I want** [action], **so that** [outcome].

## Acceptance criteria

```gherkin
Scenario: [Happy path]
  Given [starting state]
  When [one action]
  Then [visible result]

Scenario: [Something goes wrong]
  Given [starting state]
  When [failure]
  Then [what the user sees]
  And [what the system protects]
```

## Notes

- **Permissions:** [Who can and cannot]
- **Data:** [Fields, validation, defaults]
- **Tracking:** [Event to record]
- **Out of scope:** [What this story does not do]

## Ready check

- [ ] The user is specific, not "a user"
- [ ] The outcome is a benefit, not the feature repeated
- [ ] At least one failure scenario is covered
- [ ] The team can finish it in one sprint
- [ ] A tester could test it without asking a question

## Weak and strong

| Weak | Strong |
|---|---|
| As a user, I want a cancel button | As a travel agent, I want to cancel one passenger, so that the others can still travel |
| The page should be fast | Search results appear within 3 seconds for 95% of searches |
| Show an error | Say what happened, what was saved, and what to do next |
