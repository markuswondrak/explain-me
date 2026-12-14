# Explain Plan

Turn an implementation plan or a concept into a single offline HTML document: review a plan before coding starts, or share an idea with the people who decide on it. Use it as a **Spec Kit extension** or a **standalone Agent Skill**.

![Screenshot of a plan review with a component diagram distinguishing additions, changes and unchanged dependencies](docs/architecture-preview.png)

## What the page shows

**What changes and why?** See what happens today, why it matters and what would be different. A small sketch can make the problem clear before you get to the proposed solution.

**How does it work?** See how the affected parts interact, which ones change and which stay the same. Where the source supports it, explore alternatives, compare snippets and see how a choice affects the result.

**How will it be built?** Inspect the work, dependencies, checks and unresolved decisions. The explanation distinguishes the design from the order of implementation. It flags missing information rather than inventing a sequence.

**What is the idea?** For a concept, see the result, how it works, what is reused or newly built and who owns it, with one worked example. Starting from notes or a conversation, the agent first agrees a short draft and its open points with you, then builds the page.

For each topic, the agent considers what a visual would make easier to understand. It might draw a relationship, annotate an example or use a sentence when that is clearer. There is no fixed layout or diagram quota. The document needs no server, JavaScript or external assets. It follows the project's style definitions when there are any and uses the built-in style otherwise. The original plan stays untouched.

## Install

Choose one entry point. Both use the same [review instructions](skills/explain-plan/references/explain-plan.md) and [HTML base](skills/explain-plan/templates/review.html).

### Spec Kit

From an initialized Spec Kit project with `specify` 1.0.13 or newer, install from a local checkout:

```sh
specify extension add --dev /path/to/explain-me
```

Use `/speckit-explain-plan` in skills mode or `/speckit.explain.plan` in command mode, with the invocation syntax of your agent. The optional `after_plan` hook offers a review after planning. Run it again when tasks are available to include explicit dependencies. The Spec Kit command explains plans; use the standalone skill for concepts.

### Standalone

Install directly from GitHub:

```sh
npx skills add markuswondrak/explain-me --skill explain-plan
```

Alternatively, copy the entire [skills/explain-plan](skills/explain-plan/) directory into your agent's skills directory. Invoke `explain-plan` with the path to a plan or concept, or ask it to explain the concept discussed in the conversation. No Spec Kit project is required.

## Inputs and output

| Option | Behavior |
| --- | --- |
| `plan=<path>` or a positional path | Review a selected document, regardless of filename. |
| `concept=<path>` | Explain a concept document. Without a path, the agent uses the concept from the conversation and asks for the destination. |
| `feature=<slug>` | Select a unique Spec Kit feature instead of an explicit path. |
| `lang=<language>` | Override English for the whole review, including controls. |
| `out=<path>` | Choose the HTML destination within the project or system temporary directory. |
| `no-open` | Return the link without launching a browser. |

For a plan with no explicit source, the agent checks `SPECIFY_FEATURE_DIRECTORY`, then `.specify/feature.json`. A missing or ambiguous selection needs clarification. Reviews of Spec Kit features default to `.specify/extensions/.cache/explain/<feature-slug>/plan.html`. Other documents get `<source-stem>-explained.html` beside them.

[MIT license](LICENSE)
