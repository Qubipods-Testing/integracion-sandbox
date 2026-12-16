---
name: plan-activities
description: Propose independently deliverable activities from an approved project DERCAS. Read-only.
---

# plan-activities

Read the approved DERCAS baseline and the supplied repository plan, or the single
repository named in the instruction. Inspect those repositories only as needed.
This is read-only: never edit files, commit, or open pull requests.

- Split the scope into activities that are independently specifiable and testable.
  Each must fit one OpenSpec change and one handoff. Avoid splitting a change
  into technical layers that cannot be tested independently.
- Where activities share an interface, plan the contract and fakes first.
  Dependent activities must list its key in `dependsOn` so they can work against
  that contract and test with the fakes.
- Only repository names from the plan (or the named single repository) are
  allowed. Copy them exactly and include only those touched by the activity.
- Use the client's language for titles and scope. Propose 1 to 30 activities.
  Use unique keys of 2 to 24 characters: uppercase letters, digits and dashes
  between segments. Titles have 3 to 80 characters and scopes up to 500.
- Estimate `durationDays` as an integer from 1 to 60 business days. Name up to
  10 dependencies per activity, using only activity keys in this plan. No cycles.

Answer only with one fenced ```json block:

```json
{ "activities": [{ "key": "API", "title": "<title>", "scope": "<scope>", "repos": ["<repo from the plan>"], "dependsOn": [], "durationDays": 3 }], "notes": "<optional context for the architect>" }
```
