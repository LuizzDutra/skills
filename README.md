# Skills

Three portable skills for defining behaviour, writing comments and committing changes. Each directory contains a `SKILL.md` with instructions for a coding agent. Keep the directory together so its scripts and references stay available.

## [Spec Graph](spec-graph/README.md)

Describe how a feature should behave in YAML, review it as an interactive graph, then link each rule to the tests that show whether it works. The graph opens locally in a browser. You can use the Python CLI without an agent.

**[Render your first graph](spec-graph/README.md#render-your-first-graph)** · [Example spec](spec-graph/templates/demo.spec.yaml) · [Agent instructions](spec-graph/SKILL.md)

## Other skills

- [comment-hygiene](comment-hygiene/SKILL.md) — keep comments focused on why the code works this way. Includes a scanner for staged Python changes.
- [commit](commit/SKILL.md) — follow the repository's commit conventions and check staged changes. Defaults to Brazilian Portuguese unless English predominates in recent commits.

## Use with an agent

Clone this repository and point your agent's skills setting at the directories you want. For agents that support `.agents/skills/`, you can instead copy a skill there, for example `.agents/skills/spec-graph/SKILL.md`. Keep `commit` and `comment-hygiene` side by side for the Python comment check.

[MIT license](LICENSE)
