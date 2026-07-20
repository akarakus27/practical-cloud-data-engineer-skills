# Chat Setup Guide (Claude.ai / ChatGPT / Gemini)

This skill pack is written in Claude Code's skill format, but you can also use it in a plain chat
assistant. There is no skill system in chat, so the approach is different: load the instructions once
as persistent context, then optionally attach the relevant `SKILL.md` files as knowledge.

Use the chat-adapted instructions from [chat-instructions.md](chat-instructions.md) - they remove the
file-writing behavior that does not apply in a chat window.

## Claude.ai - Projects

1. **Projects** -> **Create Project**.
2. Paste the full block from [chat-instructions.md](chat-instructions.md) into **Custom Instructions**.
3. Upload the relevant `SKILL.md` files into **Project Knowledge** (for example
   `skills/bigquery-optimization/SKILL.md`, `skills/sql-review/SKILL.md`).
4. Every chat inside that project now uses the guidance automatically.

This is the closest match, because the file format already follows Anthropic's conventions.

## ChatGPT - Custom GPT

1. **Explore GPTs** -> **Create** -> **Configure**.
2. Paste the block from [chat-instructions.md](chat-instructions.md) into **Instructions**.
3. Upload only the relevant `SKILL.md` files under **Knowledge**. Even if the UI allows many files,
   start with 1-2 focused skills for the assistant's main job.
4. Name it (for example "Cloud Data Engineer Reviewer") and save.

For a single user, you can instead use **Settings -> Personalization -> Custom Instructions**, but a
Custom GPT keeps the guidance scoped to data work only.

## Gemini - Gems

1. **Gem manager** -> **New Gem**.
2. Paste the block from [chat-instructions.md](chat-instructions.md) into **Instructions**.
3. Add the relevant `SKILL.md` files under **Knowledge**.
4. Save.

## Tips for Strong Chat Results

- Do not paste the whole skill pack at once - it bloats context and dilutes the model. Attach only
  the 1-2 skills relevant to the current task.
- Use [docs/ROUTING.md](../docs/ROUTING.md) to choose the smallest useful skill set.
- Give each question real context: table grain, schedule, latency requirement, data volume, known issue.
- The `## Avoid` section in the instructions is the most valuable part - it is what stops the model
  from giving generic advice. Always keep it in.
- Ask for the response format explicitly when you want a review: Summary, Correctness risks,
  Performance and cost risks, Maintainability notes, Data quality concerns, Suggested minimal changes,
  Validation checklist.

## Per-message Starter (no persistent setup)

If you do not want to set up a Project/GPT/Gem, paste the relevant `SKILL.md` content as the first
message of a fresh chat, then ask your question with context. Example:

```text
[paste skills/bigquery-optimization/SKILL.md here]

Task: Review this BigQuery query.
Context: Grain = one row per order. Known issue = duplicate rows after a rerun.
Output: correctness risks first, then cost, then the smallest safe fix.

[paste query here]
```
