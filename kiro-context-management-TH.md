# Kiro Context Management: CLI Compaction and Session Handoff

A practical guide to managing Kiro's Context Window and maintaining project continuity without losing important information.

Last updated: December 1, 2026  
Scope: Kiro IDE 1.x and Kiro CLI

## 1. When Should You Manage Context?

The Context Window is the amount of information an AI model can process at a given time. During long-running sessions, conversation history, files, and tool outputs accumulate and gradually approach the context limit.

| Context Usage | Recommended Action |
|---|---|
| 0–49% | Continue working normally |
| 50–69% | Save project status at each milestone |
| 70–79% | Prepare HANDOFF.md |
| 80–89% | Compact context or start a new session |
| 90% and above | Save project status and avoid starting large tasks |

I recommend preparing for context management at around **70–75%**, especially before starting tasks that require reading large files or logs.

These percentages are practical recommendations, not official thresholds guaranteed across all Kiro versions.

### Warning Signs

- The agent asks for information already provided.
- The agent forgets requirements or architecture decisions.
- Previously completed tasks are repeated.
- Constraints such as AWS Region, security requirements, or budget are overlooked.
- The agent references outdated files or architecture.
- Context limit or compaction warnings appear.

These symptoms may also result from model limitations or unclear prompts. They do not necessarily indicate that the Context Window is full.

## 2. Method 1: Context Compaction (Kiro CLI)

Compaction summarizes conversation history to reduce context usage while allowing the agent to continue working.

### Step 1 — Open Kiro CLI

Open a terminal in your project directory:

```bash
kiro-cli chat
```

### Step 2 — Compact Context

Within your active CLI session, run:

```text
/compact
```

For Kiro CLI 3.3 and later