# Plan Sync Skill

## Purpose

Use this skill whenever a milestone, document, or case set changes in the Ops Agent Lab project.

The goal is to keep `plan.md` synchronized with the current state of the project.

## When to Trigger

Trigger this skill after any meaningful project progress, including:

- updating the master PRD
- adding or revising case assets
- changing evaluation strategy
- changing interaction or protocol decisions
- adding a new support document
- completing a milestone or phase

## Required Actions

1. Update `plan.md`.
2. Mark completed items clearly.
3. Move active work into the `进行中` or equivalent section.
4. Keep pending work visible in the `待完成` section.
5. If the project direction changes, update the phase breakdown and document hierarchy.

## Update Rules

- Keep `plan.md` as the single source of truth for project progress.
- Never let completed work live only in chat.
- Every milestone should leave a trace in `plan.md`.
- Prefer small, frequent updates over large catch-up edits.

## Status Conventions

- `已完成`: work is done and no longer needs attention.
- `进行中`: work is active or partially complete.
- `待完成`: work is planned but not yet started.
- `阻塞`: work cannot move forward without new input or an external dependency.

## Output Expectations

When updating `plan.md`, include:

- current project state
- completed items
- in-progress items
- pending items
- next action

## Reminder

This skill is a process guardrail, not a product feature.
It exists to keep the project structured and maintainable.
