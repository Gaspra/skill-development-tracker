---
name: development-tracker
description: Maintain lightweight development history for AI-agent work in a project. Use when an agent needs to record completed prompts, implementation context, decisions, follow-ups, agent codenames, or project-local development history under agent/development-tracker.
---

# Development Tracker

Use this skill to leave durable, scan-friendly context for future agents after completing a project task.

## Start of Task

1. Treat the target project root as the current repository or workspace root unless the user specifies another root.
2. If `agent/development-tracker/TRACKER.md` exists, scan it before work and open only the record files that look relevant to the current task.
3. Capture the prompt start timestamp as soon as practical. Use local time with timezone when available, such as `2026-05-27T09:30:00+01:00`. If the exact start time is unavailable, use the best available timestamp and state that in the final record.
4. Set the agent codename:
   - Reuse the codename if the user assigns one.
   - Otherwise generate a unique, human-readable codename with three lowercase words joined by hyphens, such as `green-river-ember`.
   - Check existing tracker entries and record filenames before using a generated codename.
5. Set the agent role from the user request when provided. If no role is provided, choose the most accurate role for the task, such as (but not limited to) `product owner`, `developer`, `technical architect`, `document writer`, or `reviewer`.

## First Use in a Project

Create this project-local structure when it is missing:

```text
agent/
  development-tracker/
    TRACKER.md
    records/
```

Initialize `TRACKER.md` with two sections:

```markdown
# Development Tracker

## Agents

| Codename | Role | Notes |
| --- | --- | --- |
| green-river-ember | developer | Focused on frontend implementation and UI fixes. |

## Completed Tasks
```

Use `Notes` to record stable context about the agent that helps future agents interpret history, such as recurring responsibilities, known focus areas, handoff context, or user-assigned identity. Keep notes concise and update them only when the agent's durable context changes.

## End of Task

When the task is complete, create exactly one record file and prepend exactly one entry to the `TRACKER.md` completed tasks list, with newest work first. If the agent is new, add their information to the agent table section.

Use the prompt start timestamp for the filename when available:

```text
agent/development-tracker/records/YYYYMMDD-HHmm-[agent-codename]-[short-title].md
```

Filename rules:

- Use a short agent-derived title that describes the task.
- Slug the title in lowercase hyphen-case.
- Keep the filename readable and concise.
- Avoid characters outside lowercase letters, digits, and hyphens in the codename and title slug.
- If a filename already exists, append a short numeric suffix, such as `-2`.

## Record Format

Write each record with this structure:

```markdown
# [Prompt Title]

- Agent codename: [three-word-codename]
- Agent role: [role]
- Prompt timestamp: [ISO 8601 timestamp, or best available timestamp with note]
- Completion timestamp: [ISO 8601 timestamp]
- Time to complete: [duration]

## Summary

[Briefly describe the prompt context, actions taken, and follow-ups future agents should know about.]

## Decisions Made

- [Decision and short rationale]
- [Decision and short rationale]
```

If no meaningful decisions were made, write `- None beyond following the requested task.` under `Decisions Made`.

## Tracker Format

Keep `TRACKER.md` lightweight by prepending new entries to the completed tasks list so the newest work appears first.

Use one line per record:

```markdown
- `agent/development-tracker/records/YYYYMMDD-HHmm-[agent-codename]-[short-title].md` | codename | role | short title | one-line context summary
```

The tracker is an index, not the full history. Keep each summary short enough that future agents can quickly decide which record files to open.
