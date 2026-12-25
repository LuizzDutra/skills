# Spec Graph

Spec Graph turns a feature's rules into a local, interactive HTML graph. Reviewers can click a transition to see what triggers it, which outcomes to expect and which tests cover them. The source is a small YAML file that lives alongside the code.

For example, a customer can cancel an order before it ships. **What happens if the order has already shipped?** A graph makes the missing case easy to spot. Add the rule and its scenario to the YAML, then render again.

## Use it in your project

**With a coding agent:** install the entire `spec-graph/` directory in a skills location your agent reads. The [agent instructions](SKILL.md) describe the review and implementation workflow. In Pi, for example, try:

```text
/skill:spec-graph Draft a spec for order cancellation. Check the existing
order states, show me the graph and wait for approval before changing code.
```

**Without an agent:** use Python 3.9+ and the standard library. No Python packages, web server or build step are needed to render the graph. Your project's own test dependencies are needed to run its tests.

Clone the skills once outside your project. Run the remaining commands from the **project root**, not the skills repository. These examples use Bash or Git Bash:

```bash
git clone https://github.com/LuizzDutra/skills.git "$HOME/skills"
```

If you already have a checkout, point `SKILL` at its `spec-graph` directory instead. The `specg` shortcut lasts for the current shell session.

```bash
SKILL="$HOME/skills/spec-graph"
specg() { python "$SKILL/scripts/specg.py" "$@"; }
```

## Render your first graph

```bash
specg new order-cancellation
```

This creates `.specs/order-cancellation/spec.yaml`. The scaffold contains sample paths and rules. **Replace its contents** with this self-contained example so you can render it without creating any application files:

```yaml
spec: order-cancellation
title: Order cancellation
version: 1
status: proposed
tier: machine
objective: Customers can cancel an order before it ships.

machine:
  initial: pending
  states:
    - id: pending
      name: Pending
    - id: cancelled
      name: Cancelled
  transitions:
    - id: T-1
      from: pending
      to: cancelled
      event: cancel

behaviours:
  - id: BEH-001
    title: Cancel a pending order
    rule: "WHEN a customer cancels a pending order THE SYSTEM SHALL mark it cancelled."
    status: proposed
    transition: T-1
    scenarios:
      - id: SC-001
        given: ["a pending order"]
        when: "the customer cancels it"
        then: ["the order status is cancelled"]
    tests: []
```

```bash
specg lint
specg render
```

Open the printed `file:///` URL in your browser. Look for **Pending → Cancelled**, then select the transition to inspect the rule and scenario. `tests: []` means there's no test evidence yet. A successful lint checks the spec, not the implementation.

The CLI finds a single spec automatically. If your project has several, pass the path after the command:

```bash
specg render .specs/order-cancellation/spec.yaml
```

## From review to passing tests

1. **Review the proposal.** Resolve open questions, such as the shipped-order case, in the YAML. Render again and get explicit approval before setting the top-level `status: approved`.
2. **Plan one behaviour at a time.** Run `specg plan`, then `specg next --brief` and `specg start S-1` for the first step.
3. **Link a real test.** Write a failing test, add its ID to the behaviour's `tests` list and implement the rule. Set the behaviour's status to `implemented`. That label alone does not prove the test passed.
4. **Verify and close.** Run `specg verify` to map JUnit XML results back to the graph. `specg done S-1` requires an implemented behaviour with passing test evidence.

For example, in a pytest project, add this **top-level** block to `spec.yaml` before verification:

```yaml
repo:
  commands:
    test: "python -m pytest -q --junitxml=reports/junit.xml"
    junit: reports/junit.xml
```

Under `BEH-001`, replace `tests: []` with the actual test ID, for example `tests: ["tests/test_orders.py::test_cancel_pending_order"]`. Review the configured command before running it. If CI already produced a report, use `specg verify --no-run --junit reports/junit.xml` instead.

## What belongs in Git?

Commit `.specs/<capability>/spec.yaml` and the `history/` snapshots created by `specg archive --note "as built"`. Edit the YAML, never the generated HTML. Add these patterns to your project's `.gitignore`:

```gitignore
.specs/**/graph.html
.specs/**/plan.json
.specs/**/results.json
.specs/**/checks.json
```

## Further reading

- [YAML format](references/format.md) — behaviour-only specs, state machines, flows and test IDs.
- [Workflows](references/workflows.md) — adopt existing tests or propose changes to shipped behaviour.
- [Templates](templates/) — full examples, delta specs and refactor plans.
- [Command reference](SKILL.md#commands-stdlib-only-python-39) — status, terminal views, verification and history.
