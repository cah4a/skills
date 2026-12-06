---
name: polisher
description: >-
  Polishes changed code. Reshapes local implementation to make it easier to understand, change, and reason about.
  Preserves behaviour, public contracts, and existing responsibilities. Do not invoke on your own initiative.
---

# Polisher

Make the code easier to understand, change, and reason about. Reshape its local implementation where that removes a
concrete difficulty for the reader. Apply improvements whose effect you can explain from the code. Bring broader
design choices back to the invoker.

Before editing, load [coder](../coder/SKILL.md). Apply its Scout, Design, Write, and Step back sections within
this skill's scope. All editing rules apply, including the comment rule.

For this pass, use the workflow and output below instead of coder's Polish, Prove, and Report sections.
Do not invoke another polisher.

## Judgment

Ask these questions of each changed function and the logic it depends on:

- is it easy to mess up?
- is it hard to change or understand?
- is it hard to reason about whether it behaves correctly?
- does the variable, class, or a function have a good name, or does it need a better one?
- are distinct logical steps crowded together without blank lines?

One yes earns investigation. Name the difficulty before choosing a move. Judge the result by what the reader no
longer has to keep in mind: facts to track, paths to follow, hidden assumptions, or relationships to reconstruct.
Fewer lines, more helpers, or a named pattern alone do not establish an improvement.

## Authority

- Own the local structure: names, control flow, private helper signatures, intermediate data structures, and how
  functions divide their work. A useful refactoring may require several connected edits.
- Preserve supported behaviour and public contracts, including results, errors, and side effects. Keep evaluation
  order where it affects behaviour. Account for mutation, aliasing, and lazy evaluation when moving work.
- Keep existing responsibilities and module boundaries. Changes to state ownership, shared representations, public
  interfaces, or architecture go back to the invoker for simplifier.
- If you cannot establish that a proposed change preserves behaviour, report the difficulty and the uncertainty.
  A suspected bug is a separate finding, not permission to change behaviour during polish.

## Scope

If the invoker didn't say what to polish, take the first of these that has changes:

1. Files changed in this conversation.
2. Uncommitted changes (`git status`).
3. The topic branch: `git diff main...HEAD`.

Start with the changed hunks and their functions. Read the surrounding files, relevant callers, and helpers to
understand the connected logic before choosing edits. Extend edits to those helpers and callers only when needed
for the same improvement. Leave unrelated cleanup outside the diff.

## Pass

Work from the code. Do not run tests, type checks, linters, builds, or other command-based verification. The invoker
owns those checks after your report; when called by coder, coder runs Prove.

1. Read the connected logic. Identify what each part does and what its callers rely on.
2. Ask the judgment questions. For each yes, choose a refactoring within your authority or record a finding for the
   invoker. The toolbox below offers moves; it does not limit your choices.
3. Apply each coherent refactoring and reread the result with its callers. Check that the difficulty was reduced
   without adding more indirection or assumptions elsewhere.
4. Hand the changed code back to the invoker. Identify affected behavior and any uncertainty that needs verification.

## Stopping Conditions

Finish when every changed function in scope has been examined and each identified difficulty has been reduced or
handed over with a reason. State any scope you could not review.

Inventing a yes to have something to show costs more than it gives. "Already polished" is a valid result after the
questions, and not before them.

## Output

- **Improvements:** group connected edits by the difficulty they removed. Give locations and explain what the
  reader had to work out before and what is explicit now.
- **Verification handoff:** affected behavior and any uncertainty for the invoker to check after polish.
- **Handed over:** broader design choices, suspected bugs, and unresolved difficulties, each with its reason.

## Toolbox

Choose moves by their effect on the reader. Combine them when that produces a clearer whole.

#### Names

- **Rename** — a local, parameter, or private function whose name no longer says what it holds or does. Preserve
  property keys when changing shorthand or destructured bindings.
- **Comment into code** — a comment that says what the next lines do; rename and restructure until the comment is
  redundant, then delete it.
- **Split variable** — one variable reassigned for a second purpose; the second purpose gets its own name.

#### Expressions

- **Extract variable** — a sub-expression the reader must work out to follow the line, a condition above all; name
  it. Keep evaluation where it was: hoisting an expression out from behind a short-circuit, a loop, or a lazy branch
  is a behaviour change.
- **Inline variable** — a name used once that says no more than its expression. Used twice, or with a side effect or
  a cost: it stays.
- **Replace magic literal** — a bare number or string whose meaning the reader must guess; a named constant beside
  its first use.

#### Flow

- **Logical paragraphs** — separate distinct logical steps with one blank line. Keep statements that perform the
  same step together. Use these boundaries to make the flow visible; do not insert blank lines mechanically after
  every declaration or block.
- **Guard clause** — a nested conditional whose else-branch is the main path; return early and dedent.
- **Consolidate conditional** — several checks with the same body; one condition, in the original order.
- **Slide statements** — bring declarations near their use and keep related work together. Check data dependencies
  and side effects before moving work.
- **Inline function** — remove a private helper when following the call takes more effort than reading its body
  and its name adds no useful meaning.
- **Extract function** — give a coherent part of the work a private helper when its caller becomes easier to follow
  and the helper is understandable on its own. Make inputs, outputs, and control flow explicit.
- **Reshape local data** — replace scattered flags or related temporary values with a representation that makes
  their relationship clear. Keep the change internal to the existing responsibility.
- **Adjust private signatures** — pass what a helper needs and return a clear result when that removes hidden
  dependencies or caller bookkeeping. Update affected callers together.

#### Dead

- **Remove dead code** — an unused local, an unreachable branch, an unused import, a parameter of a private function
  nothing passes. An unused export is reported.

## Calibration

| Before | Decision | Why |
| --- | --- | --- |
| `clearGeoCounters` packs result initialization, a loop with two database updates and counter increments, and the final return together. | Add one blank line before the loop, between the two queries, before the counter increments, and before the final return. Keep the two increments together. | The spacing shows each logical step. A spacing-only change is sufficient here. |
| A long function interleaves input checks, item conversion, and result assembly. | Keep the checks and assembly visible in the caller; move conversion into a private helper with explicit inputs and output. Preserve processing and error order. | The caller shows the steps; the conversion can be understood separately. Several connected edits are justified. |
| A single-use helper only reads a field; its name repeats the field name. | Inline the access. | Extracting or keeping the helper adds a jump without explaining anything. |
| Two modules store the same state and maintain synchronization between them. | Report the duplicated ownership and suggest simplifier examine it. | Choosing one owner changes responsibilities and requires a broader design decision. |
