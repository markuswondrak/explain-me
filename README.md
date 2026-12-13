# Explain Plan

Turn an implementation plan into a single offline HTML document you can review before coding starts. Use it as a **Spec Kit extension** or a **standalone Agent Skill**.

![Screenshot of a plan review with a component diagram distinguishing additions, changes and unchanged dependencies](docs/architecture-preview.png)

## What the review shows

**What changes and why?** Start with the intended outcome, the problem it solves and what stays the same.

**How does it work?** For changes spanning multiple parts, a diagram shows which parts are added, changed, reused or removed and how they interact. Where the source supports it, explore alternatives, compare snippets and see how a choice affects the result.

**How will it be built?** Inspect the work, dependencies, checks and unresolved decisions. The explanation distinguishes the design from the order of implementation. It flags missing information rather than inventing a sequence.

The agent chooses the visuals from the source material. There is no fixed page layout or required chapter count. The document needs no server, JavaScript or external assets. The original plan stays untouched.

## Install

Choose one entry point. Both use the same [review instructions](skills/explain-plan/references/explain-plan.md) and [HTML base](skills/explain-plan/templates/review.html).

### Spec Kit

From an initialized Spec Kit project with `specify` 1.0.13 or newer, install from a local checkout:

```sh
specify extension add --dev /path/to/explain-me
```

Use `/speckit-explain-plan` in skills mode or `/speckit.explain.plan` in command mode, with the invocation syntax of your agent. The optional `after_plan` hook offers a review after planning. Run it again when tasks are available to include explicit dependencies.

### Standalone

Install directly from GitHub:

```sh
npx skills add markuswondrak/explain-me --skill explain-plan
```

Alternatively, copy the entire [skills/explain-plan](skills/explain-plan/) directory into your agent's skills directory. Invoke `explain-plan` with the path to the document. No Spec Kit project is required.

## Inputs and output

| Option | Behavior |
| --- | --- |
| `plan=<path>` or a positional path | Review a selected document, regardless of filename. |
| `feature=<slug>` | Select a unique Spec Kit feature instead of an explicit path. |
| `lang=<language>` | Override English for the whole review, including controls. |
| `out=<path>` | Choose the HTML destination within the project or system temporary directory. |
| `no-open` | Return the link without launching a browser. |

With no explicit source, the agent checks `SPECIFY_FEATURE_DIRECTORY`, then `.specify/feature.json`. A missing or ambiguous selection needs clarification. Reviews of Spec Kit features default to `.specify/extensions/.cache/explain/<feature-slug>/plan.html`. Other reviews go beside the document as `<plan-stem>-explained.html`.

**Upgrading from 1.x:** The old configuration files, automatic language selection and layout/theme settings no longer apply. Use explicit request options instead. Existing source documents and previously generated reviews are not migrated.

[MIT license](LICENSE)
