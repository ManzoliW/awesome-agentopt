# Contribution Guidelines

Thanks for helping improve Awesome AgentOpt.

## What belongs here

A project fits if it **optimizes an AI agent or its surroundings** (skills, prompts, context, harness, workflow, evaluator, environment, model selection) and is **runnable**: open-source code, not only a paper. Papers without code belong in the [related paper lists](README.md#related-lists).

## Adding an entry

- One pull request per entry, or a small group of related entries.
- Put it in the most specific section and keep the section's existing order.
- Use this format, with a description of one sentence that ends with a period:

  ```
  - [Name](https://github.com/owner/repo) - What it optimizes and how.
  ```

- Add a venue tag such as `(ICLR 2026)` or `(ICML 2026 oral)` only when the project's README or repository description states the acceptance.
- Methods that update model weights belong in Agent RL Training. Use Harness Optimization for tools that optimize your agent against your benchmark, and Evolutionary and Self-Improving Systems for open-ended search where agents or programs modify themselves.
- Don't use marketing words ("revolutionary", "the best"). Describe what the project does.
- The project must be public, maintained (a commit in the last 12 months, or a recognized reference implementation) and have a README that explains its usage.
- If the repository uses GitHub topics, consider asking its maintainers to add [`agentopt`](https://github.com/topics/agentopt).

## Removing or updating an entry

Open a pull request if a project is archived, moved or no longer fits. Renamed repositories should point to their new URL.
