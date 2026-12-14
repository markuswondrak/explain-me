# Explain Plan and Concept

Explain plans and concepts as separate, single-file offline HTML pages. Use the matching **Spec Kit command** or **standalone Agent Skill**.

![Screenshot of a plan review with a component diagram distinguishing additions, changes and unchanged dependencies](docs/architecture-preview.png)

## Choose what to explain

| | Explain Plan | Explain Concept |
| --- | --- | --- |
| The reader asks | Should we build it this way? | What is the idea, and how does it work? |
| Shows | Changes, architecture, dependencies and delivery considerations | Outcome, flow, what is reused or new, ownership and one labelled example |
| Starts from | A plan or selected Spec Kit feature | A concept document or an idea agreed in conversation |
| Entry point | [`explain-plan`](skills/explain-plan/) / `/speckit.explain.plan` | [`explain-concept`](skills/explain-concept/) / `/speckit.explain.concept` |

For concepts, the agent agrees a concise text draft with the user before creating HTML. Resolved points become statements; unresolved points stay visible; out-of-scope topics are omitted.

For each topic, the agent considers what a visual would make easier to understand. It might draw a relationship, show a short code or API snippet, annotate an example or use a sentence when that is clearer. There is no fixed layout or diagram quota. The document needs no server, JavaScript or external assets. It follows the project's style definitions when there are any and uses the built-in style otherwise. Source documents stay untouched.

## Install

Choose an entry point for each capability. Both have separate instructions and use the same visual template structure.

### Spec Kit

From an initialized Spec Kit project with `specify` 1.0.13 or newer, install from a local checkout:

```sh
specify extension add --dev /path/to/explain-me
```

Use `/speckit-explain-plan` or `/speckit.explain.plan` for plans. Use `/speckit-explain-concept` or `/speckit.explain.concept` for concepts. The optional `after_plan` hook offers a plan review after planning. Run it again when tasks are available to include explicit dependencies.

### Standalone

Install the capability you need directly from GitHub:

```sh
npx skills add markuswondrak/explain-me --skill explain-plan
npx skills add markuswondrak/explain-me --skill explain-concept
```

Alternatively, copy the matching skill directory into your agent's skills directory. Invoke `explain-plan` for a plan or `explain-concept` for a concept. No Spec Kit project is required.

## Inputs and output

| Option | Behavior |
| --- | --- |
| `plan=<path>` or a positional path | Review a selected document, regardless of filename. |
| `concept=<path>` | Explain a concept document. Without a path, `explain-concept` uses the idea discussed in conversation and asks for the destination. |
| `feature=<slug>` | Select a unique Spec Kit feature instead of an explicit path. |
| `lang=<language>` | Override English for the whole review, including controls. |
| `out=<path>` | Choose the HTML destination within the project or system temporary directory. |
| `no-open` | Return the link without launching a browser. |

For a plan with no explicit source, the agent checks `SPECIFY_FEATURE_DIRECTORY`, then `.specify/feature.json`. A missing or ambiguous selection needs clarification. Reviews of Spec Kit features default to `.specify/extensions/.cache/explain/<feature-slug>/plan.html`. Other documents get `<source-stem>-explained.html` beside them.

[MIT license](LICENSE)
