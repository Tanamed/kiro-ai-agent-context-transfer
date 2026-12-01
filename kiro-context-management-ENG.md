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

For Kiro CLI 3.3 and later, the compaction threshold can be configured through:

```text
/settings
```

Then select Compaction.

### Step 3 — Verify Context

Use the following prompt to verify that the agent still understands the current project state:

```text
Summarize the current project state, including:

- Project objectives
- Architecture decisions
- Requirements and constraints
- Completed tasks
- Pending tasks
- Known issues and test results

Verify against the actual project files before continuing.
```

### Important Considerations

- Some details may be lost during compaction.
- `/compact` and `/clear` serve different purposes.
- Starting a new Kiro CLI session does not automatically inherit the conversation history from Kiro IDE.
- Kiro IDE has its own automatic compaction mechanism.
- Compaction and session resume behavior may vary depending on the CLI version.

## 3. Method 2: Session Handoff (HANDOFF.md)

This method is suitable for long-term projects or situations where you need to start a new session while preserving the current project state.

### Step 1 — Export Conversation (Optional)

In supported versions of Kiro IDE:

1. Right-click the Chat tab.
2. Select **Export Conversation**.
3. Save the Markdown file for future reference.

The new session does not need to read the entire conversation history.

### Step 2 — Create HANDOFF.md

Use the following prompt in your current session:

```text
Create or update HANDOFF.md at the project root.

Include:
- Project objectives
- Architecture decisions
- Requirements and constraints
- Completed tasks
- Pending tasks
- Current Git branch and commit
- Uncommitted changes
- Known issues and test results
- Relevant files
- Next actionable step

Verify against actual project files and Git status.
Distinguish completed work from planned or untested work.
Do not include credentials or sensitive information.
Do not modify implementation files.
```

### Step 3 — Start a New Session

Click `+` to start a new chat session in Kiro IDE using the existing project and workspace.

**You do not need to create a new project.**

Use the following prompt:

```text
#HANDOFF.md

Read HANDOFF.md and the relevant steering and spec files.

Verify the current project state.
Identify any discrepancies.
Continue from the next pending task.
```

The new session can access files in the existing workspace, but it does not automatically read every file. Explicitly reference important files when needed.

### Example: HANDOFF.md

```markdown
# Project Handoff

## Objective
Design an enterprise AI solution using Amazon Bedrock.

## Architecture
- Amazon Bedrock
- AWS Lambda
- Amazon S3

## Completed
- Requirements drafted
- Architecture designed
- Solution diagrams prepared

## Pending
- Validate integration permissions
- AWS cost estimation
- Implementation
- Security and functional testing

## Repository State
- Branch: main
- Commit: verify current SHA
- Uncommitted changes: verify Git status

## Constraints
- Verify AWS Region availability
- Follow security requirements
- No credentials in source code

## Next Step
Validate integration prerequisites.
```

This example represents a hypothetical project state.

Use [HANDOFF.template.md](./HANDOFF.template.md) as a reusable template for other projects.

## 4. Recommended Project Structure

```text
my-project/
├── .kiro/
│   ├── steering/
│   └── specs/
│       └── my-feature/
│           ├── requirements.md
│           ├── design.md
│           └── tasks.md
├── docs/
├── src/
├── README.md
└── HANDOFF.md
```

| File | Purpose |
|---|---|
| README.md | Project overview |
| Steering | Rules and standards |
| requirements.md | Project requirements |
| design.md | Architecture and technical design |
| tasks.md | Implementation tasks |
| HANDOFF.md | Current project state and next steps |

HANDOFF.md should reference relevant steering and spec files rather than duplicate their content.

## 5. Comparison

| Feature | CLI Compaction | HANDOFF.md |
|---|---|---|
| Supported tools | CLI | IDE / CLI |
| Setup effort | Low | Moderate |
| Context management | Automated summarization | Project state file |
| Information control | Limited | Higher |
| Git version control | Not directly supported | Supported |
| Cross-agent portability | Limited | Supported |
| Main risk | Loss of important details | Outdated project state |
| Best for | Continuing the current task | Long-term projects |

## 6. Recommended Workflow

```mermaid
flowchart TD
    A[Context usage increasing] --> B[Check Context Usage]
    B --> C{Continue current task?}
    C -->|Yes - CLI| D[Run /compact]
    C -->|New Session| E[Create HANDOFF.md]
    E --> F[Start New Session]
    D --> G[Verify Project State]
    F --> G
    G --> H[Continue Working]
```

## 7. Conclusion

- Use `/compact` when continuing the current task in Kiro CLI.
- Use `HANDOFF.md` when starting a new session or moving to another project phase.
- Store requirements, architecture decisions, and constraints in project files.
- Always verify HANDOFF.md against Git status and actual test results.

Both methods can be used together. However, neither guarantees that all contextual information will be preserved.

**Conversation is temporary. Project knowledge should persist.**

## References

- [Kiro IDE — Context and Diagnostics](https://kiro.dev/docs/chat/diagnostics/)
- [Kiro CLI 3.3 — Compaction Settings](https://kiro.dev/changelog/cli/3-3/)
- [Kiro CLI — Context Management](https://kiro.dev/docs/cli/chat/context/)
- [Kiro CLI — Slash Commands](https://kiro.dev/docs/cli/reference/slash-commands/)
- [Kiro IDE — Slash Commands](https://kiro.dev/docs/chat/slash-commands/)
- [Kiro IDE — Automatic Compaction](https://kiro.dev/docs/hooks/types/)
- [Kiro IDE — Chat and Conversation Export](https://kiro.dev/docs/ide/chat/)