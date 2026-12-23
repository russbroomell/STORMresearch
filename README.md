# STORM

One research procedure, three hosts. The procedure lives in one file. The host files only say how to run it.

The procedure: `.claude/skills/storm/references/method.md`

## Claude Code

The skill is `.claude/skills/storm/`. In a checkout of this repo, Claude Code loads it as `/storm`.

```
/storm <topic>
```

Example: `/storm solid-state batteries for grid storage`

The skill does not run unless you invoke it. It spawns four general-purpose subagents with the Agent tool, then writes the report itself.

`argument-hint` and `disable-model-invocation` are Claude Code fields. A claude.ai skill upload rejects those keys. For that upload, keep `name` and `description` only.

## ChatGPT

1. Make a Project.
2. Paste `chatgpt/INSTRUCTIONS.md` into the Project instructions.
3. Upload `.claude/skills/storm/references/method.md`.
4. Name the topic in the chat.

ChatGPT runs the four passes itself. It does not have Claude's Agent tool.

## Grok Bot

1. Open a one-to-one chat with the Bot.
2. Attach `.claude/skills/storm/references/method.md`.
3. Send the message in `grok/INSTALL.md`.

The Bot saves a skill named STORM. It is not a routine. Ask for a report by naming the topic.

## Report

The method file sets the order: decision, what holds, what is contested, what failed, numbers, gaps, sources. A claim without a page you opened does not go in.
