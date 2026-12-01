# Kiro Best Practices

Practical notes on context management, session continuity, and agentic AI development with Kiro IDE and Kiro CLI.

## About this repository

When working with AI coding agents on long-running projects, conversation history can grow until important requirements, architectural decisions, and implementation details become harder to retain. This repository explores practical ways to manage that context without restarting the project or losing track of completed work.

The initial focus is on two approaches: context compaction in Kiro CLI and session handoff using Markdown files. These approaches are particularly relevant to cloud architecture, solution design, and proof-of-concept development.

## Guides and templates

| Resource | Description | Language |
| --- | --- | --- |
| [Kiro Context Management](./kiro-context-management.md) | Context usage guidelines, warning signs, CLI compaction, and session handoff workflow. | Thai |
| [Project Handoff Template](./HANDOFF.template.md) | Reusable template for recording project state, architecture decisions, validation results, and next steps. | English |

## Two approaches to context management

| Approach | When to use | Session |
| --- | --- | --- |
| CLI compaction (`/compact`) | Reduce conversation context while continuing an existing Kiro CLI session. | Same session |
| `HANDOFF.md` | Preserve important project state before starting a fresh chat in Kiro IDE or CLI. | New session, same project |

Neither approach requires creating a new project or Git repository.

## Quick start

### Option 1: Kiro CLI compaction

Within an existing interactive Kiro CLI session, run:

```text
/compact
```

After compaction, verify that the agent still understands the key requirements, constraints, and pending tasks. Compaction is summarization, not a lossless backup.

### Option 2: Session handoff

1. Copy [HANDOFF.template.md](./HANDOFF.template.md) into your existing project as `HANDOFF.md`.
2. Ask the agent to update it with the current project state and review the result.
3. Open a new chat session in the same project or workspace.
4. Reference `HANDOFF.md` and the relevant specs in the new session.

Example prompt:

```text
Read HANDOFF.md and the relevant project specs.
Verify the current project state against the repository.
Identify any discrepancies before making changes.
Continue from the next pending task.
```

## Repository structure

```text
kiro-ai-agent-context-transfer/
├── README.md
├── kiro-context-management.md
└── HANDOFF.template.md
```

## Scope and limitations

- Context usage thresholds in the guide are practical recommendations, not benchmark results or universal Kiro limits.
- Feature availability and commands may vary by Kiro version.
- Kiro CLI compaction does not compact a separate Kiro IDE chat session.
- Handoff files must be reviewed for accuracy and kept up to date. Do not publish credentials, confidential customer data, or proprietary project details.
- The workflows are guidance and examples, not a validated performance comparison.

## References

- [Kiro official documentation](https://kiro.dev/docs/)
- [Kiro CLI documentation](https://kiro.dev/docs/cli/)
- Additional feature-specific references are listed in the [context management guide](./kiro-context-management.md).

## Author

[Tanamed](https://github.com/Tanamed) — Cloud and AI Solution Architecture

Independent technical knowledge sharing; not an official Kiro or AWS publication.
