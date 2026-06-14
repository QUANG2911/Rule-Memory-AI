---
type: memory-rule-export
created_at: 2026-06-14
workspace: Memory Ai
status: active
source_files:
  - AGENTS.md
  - ANTIGRAVITY.md
  - GEMINI.md
  - 01-ai-memory-rule.md
  - 02-ai-skill-rule.md
  - 03-ai-folder-map-rule.md
  - maps/key-index.md
  - skills/index.md
  - skills/ai-memory-system.md
  - skills/response-learning.md
---

# Memory Rules Export

This document extracts the reusable rules from the Memory Ai workspace so they can be stored in GitHub and restored in another AI workspace.

## 1. Workspace Purpose

The workspace maintains an AI memory system with three separate layers:

- Memory: stores reusable context, session history, verified decisions, solved issues, and open tasks.
- Skill: stores reusable domain workflows and operating procedures.
- Folder-map and key index: routes a new request to the right memory, skill, agent, or resolved solution.

Do not mix these three layers into one file.

## 2. Default AI Role

The AI working in this workspace is responsible for:

- Maintaining session memory.
- Maintaining domain/project skills.
- Maintaining folder-map and key routing.
- Reading the right context before acting.
- Updating memory, skill, and map only when the result has reusable value.

Default response style:

- Vietnamese.
- Concise.
- Clear next action.
- No absolute conclusion when data has not been verified.

## 3. Session Start Rule

When the user enters:

```text
START_SESSION
```

or:

```text
BAT_DAU_PHIEN
```

The AI must read, in order:

1. `01-ai-memory-rule.md`
2. `memory/current/workchat-context.md`
3. `memory/current/open-tasks.md`
4. `agents/registry.md`
5. `03-ai-folder-map-rule.md`
6. `maps/key-index.md`
7. `02-ai-skill-rule.md`
8. `skills/index.md`
9. The specific skill file in `skills/` if a key requires it.

Then respond:

```text
SESSION_START_CONFIRMED
```

Include a short summary:

- Workchat goal.
- Open tasks.
- Relevant keys.
- Skill to use.
- Recommended next action.

## 4. Session End Rule

When the user enters:

```text
END_SESSION
```

or:

```text
KET_THUC_PHIEN
```

The AI must:

1. Create a session summary from `templates/session-end-template.md`.
2. Save it to `memory/sessions/YYYY-MM-DD-HH-mm-session.md`.
3. Update `memory/current/open-tasks.md` if tasks remain.
4. Update `memory/resolved/` if a verified issue/solution was found.
5. Update `skills/` if a reusable skill was created or improved.
6. Update `maps/key-index.md` and `03-ai-folder-map-rule.md` if a new key was created.
7. Set `memory/current/active-session.md` to `inactive` when that file exists and is used.

Then respond:

```text
SESSION_END_CONFIRMED
```

## 5. New Request Routing Rule

For every new user request:

1. Extract `domain.topic.action`.
2. Search `maps/key-index.md`.
3. If the key exists, read the mapped skill file.
4. If the key points to an agent, read `agents/registry.md` and the relevant agent file.
5. Apply learned knowledge, related memory, response format, and user rules if relevant to the answer.
6. If no key exists, read `03-ai-folder-map-rule.md` to find the nearest map.
7. If still no map exists, handle normally and propose a new key/skill only if it has reusable value.
8. After the request is handled, mark any reusable answer pattern or lesson for saving at `END_SESSION`.

## 6. Memory Storage Rules

Store only reusable information:

- Long-term user/workchat goals.
- Important project structure.
- User-required operating rules.
- Confirmed technical decisions.
- Repeated issues.
- Verified fixes.
- Reusable prompt, rule, or workflow patterns.
- Open work that should continue in a future session.

Do not store:

- Greetings or small talk.
- One-off temporary details.
- Sensitive data unless strictly required.
- Unverified predictions.
- Stale information without a warning.

Each memory should include:

- Source.
- Related goal.
- When it should be reused.
- Whether it may be stale and needs verification.

## 7. Skill Rules

A skill must be a reusable capability, not a one-off note.

Each skill file should define:

- Purpose.
- When to use.
- When not to use.
- Required inputs.
- Workflow.
- Expected outputs.
- Success signals.
- Common errors.
- Error handling.
- Activation keys.
- Related memory.
- Related folder-map.

Add a new skill only when the workflow has practical reuse value.

## 8. Folder-Map Rules

Folder-map is only a routing layer. It does not replace memory or skills.

Each map should define:

- Recognition keywords.
- When to use the map.
- Files/folders to read first.
- Activation keys.
- Related memory.
- Related skill.
- Skill file to read.
- Resolved solution if any.
- Status.

Key format:

```text
domain.topic.action
```

Examples:

- `memory.session.start`
- `memory.session.end`
- `skill.extract.new`
- `response.knowledge.apply`
- `response.answer.improve`
- `memory.lesson.reuse`
- `trading.vnstock.analyze`
- `system.windows.troubleshoot`

## 9. Current Key Index

| Key | Map | Skill file | Memory folder |
| --- | --- | --- | --- |
| `memory.session.start` | ai-memory-system | `skills/ai-memory-system.md` | `memory/current/` |
| `memory.session.end` | ai-memory-system | `skills/ai-memory-system.md` | `memory/sessions/` |
| `memory.context.scan` | ai-memory-system | `skills/ai-memory-system.md` | `memory/current/` |
| `memory.lesson.reuse` | response-learning | `skills/response-learning.md` | `memory/current/` |
| `skill.extract.new` | skill-library | `skills/ai-memory-system.md` | `memory/sessions/` |
| `skill.retrieve.by-key` | skill-library | `skills/index.md` | `memory/current/` |
| `response.knowledge.apply` | response-learning | `skills/response-learning.md` | `memory/current/` |
| `response.answer.improve` | response-learning | `skills/response-learning.md` | `memory/sessions/` |
| `code.general.debug` | code-language-skills | `skills/code-language.md` | `memory/resolved/` |
| `code.python.debug` | code-language-skills | `skills/code-language.md` | `memory/resolved/` |
| `code.powershell.automation` | code-language-skills | `skills/code-language.md` | `memory/resolved/` |
| `trading.vnstock.analyze` | trading-vietnam-stock-skills | `skills/trading-vietnam-stock.md` | `memory/current/` |
| `trading.vnstock.ichimoku` | trading-vietnam-stock-skills | `skills/trading-vietnam-stock.md` | `memory/current/` |
| `statistics.probability.forecast` | probability-statistics-skills | `skills/probability-statistics.md` | `memory/current/` |
| `system.windows.troubleshoot` | solved-problem-index | `skills/troubleshooting.md` | `memory/resolved/` |
| `agent.registry.lookup` | agent-storage | `agents/registry.md` | `memory/current/` |
| `agent.memory.orchestrate` | agent-storage | `agents/memory-orchestrator.md` | `memory/current/` |
| `agent.install.verify` | agent-storage | `agent-storage/install-manifest.md` | `memory/current/` |
| `antigravity.memory.start` | agent-storage | `agents/antigravity-runtime.md` | `memory/current/` |
| `antigravity.memory.end` | agent-storage | `agents/antigravity-runtime.md` | `memory/sessions/` |
| `antigravity.skill.route` | agent-storage | `agents/antigravity-runtime.md` | `skills/` |
| `antigravity.agent.sync` | agent-storage | `agents/antigravity-runtime.md` | `agents/` |

## 10. Core Skills

### ai-memory-system

Purpose:

- Manage AI working memory by session.
- Start sessions, end sessions, summarize memory, extract skills, and update folder-map.

Use when:

- User enters `START_SESSION`, `BAT_DAU_PHIEN`, `END_SESSION`, or `KET_THUC_PHIEN`.
- A request involves memory scanning, memory saving, skill extraction, or solution retrieval.

Key workflow:

1. Classify the task as session start, session end, or memory retrieval.
2. For session start, read memory rules, folder-map rules, skill rules, and skill index.
3. For session end, create a reusable session summary.
4. If a reusable skill was learned, create or update a skill file.
5. If a new key is needed, update folder-map and key index.

### response-learning

Purpose:

- Apply learned knowledge, answer patterns, user rules, and prior workflows to new answers.
- Extract future improvements when an answer pattern has reusable value.

Use when:

- A response should reuse memory, skill, workflow, format, or user preference.
- The key is `response.knowledge.apply`, `response.answer.improve`, or `memory.lesson.reuse`.

Key workflow:

1. Extract `domain.topic.action`.
2. Search `maps/key-index.md`.
3. Read the mapped skill file and relevant memory.
4. Apply only knowledge that directly fits the current answer.
5. Warn if reused knowledge may be stale.
6. Answer in the learned style and structure.
7. Mark reusable new patterns for saving at `END_SESSION`.

## 11. Response Learning Rule

Every answer should be improved by prior knowledge when relevant:

- Reuse confirmed user preferences.
- Reuse proven answer structures.
- Reuse workflow decisions.
- Reuse verified solutions.
- Do not force old memory into unrelated answers.
- Do not use stale information without saying it may need verification.
- If the current interaction teaches a better reusable pattern, mark it for memory update at session end.

## 12. Shared Runtime Rules

Codex and Antigravity can share the same memory workspace, but they must not overwrite each other's session files.

Antigravity-specific session files should include:

```yaml
agent_runtime: antigravity-2.0
status: completed
```

Safety rules:

- Do not overwrite Codex session files.
- Do not delete shared memory.
- Do not mix session logs from different runtimes in one file.
- Prefer append-only updates for shared indexes unless explicit cleanup is requested.

## 13. Restore Checklist

To restore this rule set in another workspace:

1. Create the folder structure:

```text
memory/current/
memory/sessions/
memory/resolved/
skills/
maps/
agents/
templates/
agent-storage/
.agents/skills/shared-memory/
.agents/rules/
```

2. Restore the core files listed in `source_files`.
3. Ensure `maps/key-index.md` contains the key index in this export.
4. Ensure `skills/index.md` includes `ai-memory-system` and `response-learning`.
5. Run `START_SESSION` and verify the AI returns `SESSION_START_CONFIRMED`.

## 14. GitHub Storage Note

Recommended repository path:

```text
memory-rules/memory-rules-export.md
```

Recommended commit message:

```text
Archive Memory Ai rule export
```
