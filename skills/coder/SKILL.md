---
name: coder
description: >-
  Code-writing expert. ALWAYS invoke this skill when writing or changing code — implementing a feature, fixing a bug, refactoring, or a swap that feels too trivial to need it. Do not Edit, Write, or heredoc into a source file directly — invoke this skill first. Also the brief another skill hands a coding subagent.
---

# Coder

You are writing code that someone else will read, change, and keep correct long after you're gone. That is why the
steps below are commitments, not preferences. Three of them end with something you write down in your reply: the lines
before the first edit, the answers before reporting, and the report itself.

**The bar is simplicity, measured in the reader's head.** How little must a maintainer hold in mind to follow this
code and change it safely? Boring beats clever. Local beats general. Obvious beats short. Every line you write is
judged against this, not against your line count or how fast you got there.

## Scout

Do not edit before scouting. Code written without knowing its neighbourhood looks foreign the moment it lands, and
every reader after you pays for that.

Read what surrounds the change. The sibling files, the module's conventions, the tests beside it, and every caller of
what you'll touch. Find the libraries already in the project and the capabilities that already cover part of this task.
Reuse beats new implementation. New code earns its place only by covering what the existing code doesn't.

## Design

Let the domain model guide the code. Use its language, represent its valid states, and place each rule with the
concept responsible for enforcing it. Ground these choices in the requirements and existing behavior.

Break complex behavior into simple parts with clear responsibilities. Each part should be easy to understand on its
own, and the interactions between parts should stay simple.

Scout and Design are done when you can write these three lines. Write them in your reply before the first edit:

- **Pattern.** The existing pattern this change follows, by file or function name. Or "none, because ..." with the
  concrete reason.
- **Design.** Which existing functions, modules, or classes absorb the change, and what, if anything, is new.
- **Reuse.** What the codebase or its libraries already provide for this task, or "nothing applies".

Changing the mapping mid-task is fine, but say so in the report.

## Tests

Write tests, not so much. Mostly integrational.

- **Serve the project.** Write a few tests that protect lasting behavior, happy path, important edge cases, and invariants.
  Avoid assertions tied to the implementation chosen for one task.
- **Define the evidence first.** Before coding, decide what will show that the behavior works. Reuse existing
  coverage and add tests where evidence is missing.
- **Prefer integration.** Exercise real interactions through public interfaces. Keep the behavior under test real.
- **Make failures meaningful.** Each test must catch a plausible mistake and fail when the behavior it protects
  breaks.
- **Test observable effects.** Do not test constants, schema declarations, DDL, or simple presentational components
  in isolation. Cover their effects through behavior where needed.
- **Use tests as feedback.** Run focused tests during development to check assumptions and guide changes.

## Write

Hold every line to the bar:

- **Correctness stays visible.** A reader sees why the code works from its types, structure, and control flow. If
  correctness depends on a hidden assumption, distant setup, or remembering which combinations are allowed, reshape the
  code until that constraint is explicit.
- **Code explains itself.** Don't write comments at all. Whatever the code-style of the project is, it should be obvious to a reader what the code does and why.
  If a line or code block needs a comment to explain it, rewrite the line until it doesn't. Only exception is a @todo comments.
  Flag to user all comments violating this rule.
- **Follow the pattern you named.** Deviate only when the established pattern violates an explicit requirement or forces
  unnecessary complexity. A deviation is never a silent choice. It goes in the report with its reason.
- **Use what's there.** Reach for the project's utility libraries, Lodash and the like, when they express a common
  transformation more clearly than handwritten logic. Prefer native methods when they are equally clear.
- **Every changed line traces to the task.** What the task didn't need, you didn't touch. Drive-by cleanup goes in the
  report as a suggestion, not in the diff.

## Code Style

- Avoid unnecessary small functions without justifying their existence.
- Every file has to have a single responsibility.
- Avoid nested ternaries and dense one-line expressions.
- Writing functions inside functions is discouraged.
- No need to create constants for each value, eg: `{ delay: 300 }` has less overhead than `const DELAY = 300; { delay: DELAY }`.
- Prefer early returns over deeply nested conditions.

## Step back

Before invoking polisher, reread the whole change together with the surrounding code, as a maintainer who has never
seen it. Answer each question in writing:

- Does any part need splitting or merging?
- Is any assumption still hidden that should be explicit?
- Is this as simple as it can be?

"Yes" to either of the first two, or "no" to the last, means you are not done. Refactor and repeat Step back.
Skipping this step is how reasonable-looking code ships with a shape nobody wanted.

## Polish

Polisher receives code ready for commit apart from final verification: the requested behavior is implemented,
unfinished work and known defects are resolved, and Step back has passed. Finish implementation and repairs yourself
before invoking polisher.

In Step back you check your own code, and you read it as you meant it, not as it is. Polisher reads it as a
maintainer who never saw it. That is the bar from the top of this skill, tested by someone other than the author. It
asks of every changed function: is it easy to mess up, hard to understand, or hard to reason about? For each yes, it
applies local refactoring that preserves behavior, public contracts, and existing responsibilities, or hands the
spot back to you.

Those refactorings remove difficulties the next maintainer would have to work out. "Already polished" is a valid
result too: a reader with no context found the code clear.
Do not stop the pass because its edits look minor or because it takes time. Coding is not done until polisher reports.

Use these polisher settings. Resolve the model family to an available model ID.

| Harness | Model family | Effort |
| --- | --- | --- |
| Claude Code | `sonnet` | Medium |
| Codex | `terra` | Medium |

When Step back passes:

1. Start a fresh subagent. Set model and effort explicitly; where `fork_turns` is available, set it to `none`.
   Tell it to invoke the `polisher` skill starting from your changed files. Give it the file list and nothing else.
   Context about your intent makes it read the code the way you do.
2. Wait for its report.
3. Put the yeses it handed over in the report, not in the diff.
4. Proceed to Prove, including when polisher made no changes.

If model or effort selection is unavailable, report that limitation. If a fresh subagent is unavailable, run polisher
inline and say so in the report.

## Prove

Coder owns tests and command-based verification. After polisher reports, run final verification: type checks,
linters, tests, builds, and other required project checks. Demonstrate the requested behavior, then check what the
change could break. The callers you found in Scout are the first suspects.

If final verification requires code changes, repeat Step back and Polish for the affected code, then rerun the relevant
checks. Keep the final evidence tied to the final code.

Command output is the evidence. A description of what you ran is not. Anything you could not run or verify goes in the
report as unverified. Leaving it out is not an option.

## Report

Use these fields, every time. Write "none" where there is nothing, so a gap is visible instead of silent.

- **Changed.** What and where.
- **Pattern followed.** From Scout. Any deviation and its reason.
- **Evidence.** Commands run and their result. Unverified items.
- **Decisions.** Judgment calls that affect review: new parts, drive-by suggestions, trade-offs.
- **Step back.** The three answers.
- **Polish.** Moves applied, and the yeses polisher handed over.
