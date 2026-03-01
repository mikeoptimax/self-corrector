# 🔧 Self-Corrector

**Make any OpenClaw agent learn from its mistakes and never repeat them.**

Most "self-improving" agent skills just log errors to a file and call it a day. Self-corrector actually changes behavior. When your agent makes a mistake, it captures the lesson, detects patterns, and rewrites its own workspace rules so the mistake never happens again.

## What It Does

**Error Pattern Detection** — Tracks mistakes by category (tool misuse, wrong assumptions, confabulation, outdated knowledge). When the same type of error hits 3 times, it's flagged as a pattern and auto-promoted to workspace rules.

**Real-Time Correction Capture** — When you say "no, that's wrong" or "actually...", the agent captures the correction, logs it, and applies it immediately. Not next session. Right now.

**Pre-Send Verification** — Before every response, the agent runs a mental checklist: Are these facts sourced? Am I guessing? Could this be outdated? Claims that need evidence get flagged before they reach you.

**Confabulation Detection** — Catches the #1 trust killer: agents stating fiction as fact. Specific red flags for invented statistics, fake quotes, hallucinated file paths, made-up version numbers, and fabricated examples.

**Auto-Promotion to Workspace Files** — Important lessons don't stay buried in logs. They get promoted to AGENTS.md and TOOLS.md where they permanently change how the agent operates.

## How It Works

Self-corrector uses zero external dependencies. No APIs, no databases, no paid services. It works entirely through:

- A `.learnings/` directory that tracks corrections, patterns, confabulations, and tool-specific lessons
- Daily logs that capture every mistake in real-time
- A 3-strike rule: same mistake 3 times = pattern = workspace file update
- Pre-send verification that catches confabulation before it reaches you
- Auto-promotion rules that move important lessons into AGENTS.md and TOOLS.md

The agent reads its learnings at the start of every conversation, so lessons persist across sessions.

## Install

Copy `SKILL.md` to your OpenClaw skills directory:

```bash
# From ClawHub
openclaw skill install self-corrector

# Or manually
cp SKILL.md ~/.openclaw/skills/self-corrector/SKILL.md
```

That's it. No configuration needed. The skill activates automatically and creates its `.learnings/` directory on first use.

## What Gets Tracked

| Category | Example | What Happens |
|---|---|---|
| Tool Misuse | Wrong tool for task, bad parameters | Logged to `tool-lessons.md`, promoted after 3 strikes |
| Wrong Assumption | Assumed a file exists without checking | Logged to `error-patterns.md` |
| Confabulation | Invented a statistic or fake example | Logged to `confabulations.md`, flagged as critical |
| Outdated Knowledge | Referenced deprecated API | Logged with correction |
| User Correction | "No, that's wrong" / "Actually..." | Captured instantly, applied immediately |
| Hallucinated Path | Referenced non-existent file | Logged as high severity |

## The Core Rule

> **Facts require proof. Speculation requires honesty. Mistakes require learning. Learning requires change.**

This isn't a logging tool. It's a behavior-change system. Every lesson either changes what the agent does next, or it's worthless.

## File Structure

```
.learnings/
├── corrections.md          # User corrections captured in real-time
├── error-patterns.md       # Repeated mistakes with root causes
├── confabulations.md       # Times the agent made things up
├── tool-lessons.md         # Tool-specific mistakes and fixes
├── promoted.md             # Lessons promoted to AGENTS.md/TOOLS.md
└── daily/
    └── YYYY-MM-DD.md       # Daily log of all mistakes
```

## Why This Beats "Self-Improving Agent"

| Feature | self-improving-agent | self-corrector |
|---|---|---|
| Logs mistakes | Yes | Yes |
| Detects patterns | No | Yes (3-strike rule) |
| Changes behavior | No | Yes (auto-promotes to workspace files) |
| Catches confabulation | No | Yes (8 specific red flags) |
| Real-time correction capture | No | Yes (detects user corrections in conversation) |
| Pre-send verification | No | Yes (checks claims before sending) |
| External dependencies | None | None |
| Works out of the box | Yes | Yes |

## Requirements

- OpenClaw agent with `read`, `write`, `edit`, `exec` tools
- No external dependencies
- No API keys or paid services

## License

MIT
