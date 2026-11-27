# Auto-compact threshold

- **Decided 2026-11-27:** auto-compact starts at about 250K tokens instead of near the full context window. It's set in the global `settings.json` as `"env": {"CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "25"}`, which means 25% of the window. Claude Opus 5.5 (and Sonnet 5.5 and Haiku 5.5) have a 1M-token window, so 25% is about 250K. Why: in long chats I lose track of the context well before the window is full. Compacting earlier keeps the summary fresher, and the handoff skill already offers a handoff once a chat has been compacted.
- If a model with a smaller window is used (like the 200K Haiku 4.5), 25% would compact very early (about 50K). Change the number then.
