---
name: storm
description: "Run a sourced STORM report on a topic. Use only when the user types /storm or asks for a STORM report."
argument-hint: "[topic]"
disable-model-invocation: true
---

The topic is: $ARGUMENTS

If the topic is empty, ask what to research and stop.

Read `${CLAUDE_SKILL_DIR}/references/method.md` and follow it. You are the orchestrator. Do not do the research passes yourself.

How to run the passes in Claude Code:

- Spawn each worker with the Agent tool. Set `subagent_type` to `general-purpose`.
- Run the four research passes in the same turn.
- A worker may search the web and fetch pages. It must not create, edit, or delete files.
- A worker returns only the summary the method describes. You write the report after the adversarial check.
