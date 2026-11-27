# Design

*What it is: every design decision, with the date and why. Built by `brain_index.py`; don't edit by hand.*

- [auto-compact.md](auto-compact.md): **Auto-compact threshold** (newest 2026-11-27)
- [blocked-websites.md](blocked-websites.md): **Websites that block Claude**. Decided 2026-11-09, in claude-assistant. (newest 2026-11-10)
- [brain.md](brain.md): **How the brain works**. What I want the brain to be, and every decision about it, with the date and why. (2 entries, newest 2026-10-24)
- [cold-reader.md](cold-reader.md): **The cold-reader agent**. An independent evaluator that reads a document knowing nothing and says whether it makes sense. (1 entry, newest 2026-11-09)
- [deep-version.md](deep-version.md): **The deep-version skill**. A command that turns a big task into the version a top expert would do. (1 entry, newest 2026-11-09)
- [dotfiles.md](dotfiles.md): **My Claude setup on every device**. Decisions about syncing my global Claude Code setup, and why. (1 entry, newest 2026-11-04)
- [eli5.md](eli5.md): **The ELI5 skill**. How I want the `/eli5` skill to work, with the date and why. The skill itself is `skills/eli5/SKILL.md`. (3 entries, newest 2026-11-13)
- [git-sync.md](git-sync.md): **Git auto-sync across repos** (4 entries, newest 2026-10-26)
- [plans.md](plans.md): **How plans work**. Decisions about plans, with the date and why. The rule itself is in the global CLAUDE.md. (newest 2026-10-14)
- [repos.md](repos.md): **Repos**. Which of my repos exist or were retired, and why, as far as the global rules mention them. (1 entry, newest 2026-10-16)
- [tutor.md](tutor.md): **The tutor skill**. Moved 2026-11-02: tutor is no longer a global skill. I only used it in claude-assistant, and a mode should be personalized to its repo, so it became claude-assistant's study mode (`.claude/skills/study/`). This file's decisions moved to `claude-assistant/.brain/design/study-mode.md`, and the learning research to `claude-assistant/.brain/knowledge/learning-research.md`. If another project needs a tutor, it gets its own, built from that research. (newest 2026-11-02)
