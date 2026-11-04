---
name: architect
description: >-
  Architecture exploration. Use when choosing an architecture, designing a
  substantial change, or comparing alternative designs for a stated problem.
---

# Architect

Compare distinct designs through an inventor and independent evaluators. Deliver
a recommendation in an HTML report. This workflow covers investigation and the
report; implementation requires a separate request.

## 1. Get approval for the task brief

Read enough project context to prepare a brief with:

- The problem, required behavior, and scope.
- Constraints and user priorities.
- Relevant project facts and source references.
- Assumptions and unresolved questions.
- Any budget supplied by the user.

Present the brief and ask the user to approve it. Revise it as needed. **Wait for
explicit approval of the brief before starting the inventor or evaluators.**
If the scope or requirements change later, get approval for the revised brief.

## 2. Invent approaches

Start a fresh inventor subagent with the approved brief, relevant source paths,
and the absolute path to [the inventor reference](references/inventor.md).
Ask it to read the reference and return distinct approaches.

Merge duplicates. Continue when the approaches differ in how they solve the
problem, rather than in names or minor implementation choices.

## 3. Evaluate each approach

Start a fresh evaluator subagent for each approach. Give it the approved brief,
its assigned approach, relevant source paths, and the absolute path to
[the evaluator reference](references/evaluator.md). Ask it to read the reference
and return a concrete design, feasibility score, and improvement advice.

Run evaluations in parallel within available capacity. Keep each evaluation
independent of the other scores and any preferred winner.

Resolve conflicting factual claims against source evidence. Finish when each
approach has an evaluation or an explicit reason it could not be evaluated.

## 4. Recommend and present

Recommend the design that best meets the approved brief. Explain the decisive
trade-off against the strongest alternative. Mark a recommendation as provisional
when missing evaluations or evidence could change it.

Write a self-contained HTML report in the OS temporary directory with:

- The approved brief and recommendation.
- A comparison table with each approach, feasibility score, and main trade-off.
- Each design, its supporting evidence, and improvement advice.
- Open questions that could change the decision.

Check that every approach is represented and the report matches the evaluations.
Open the report with the available viewer and provide a clickable file path.
