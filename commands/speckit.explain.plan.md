---
description: Explain the goal, architecture and implementation of a plan in an offline visual HTML review.
argument-hint: "[feature=<slug> | plan=<path>] [lang=<language>] [out=<path>] [no-open]"
---

# Explain a plan

Review request:

```text
$ARGUMENTS
```

Read and follow [the review instructions](skills/explain-plan/references/explain-plan.md) before composing the document. Use [the HTML base](skills/explain-plan/templates/review.html) for presentation. Resolve installed `.specify/` paths from the project root and bundled relative paths from the skill directory. If either resource is missing, report the incomplete installation rather than substituting another template.

This command explains plans only. Use the active feature unless the user selected another source. If the active feature has no plan, stop and suggest `__SPECKIT_COMMAND_PLAN__`. Do not generate the plan, run downstream commands or change the feature.
