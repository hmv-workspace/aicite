# AGENTS.md

## Docs-as-Code Workflow

`docs/` is the project's single source of truth. Before starting requirements, design, development, testing, or deployment work, review recent changes and the applicable documents:

| Document | Defines | Written for |
|---|---|---|
| `docs/README.md` | The docs-as-code contract and project brief | Everyone (non-technical) |
| `docs/requirements.md` | What to build and what it must achieve | Everyone (non-technical) |
| `docs/architecture.md` | How the system is designed to meet those requirements | Technical |
| `docs/development.md` | How to implement the design and run it locally | Technical |
| `docs/testplan.md` | What to verify, including the guardrail tests  | Technical |
| `docs/deployment.md` | How to release and operate the system | Technical |

- Keep the non-technical documents in plain language, and put technical detail only in the technical ones.
- Record each fact once, in the document whose scope covers it, and link to it from elsewhere.
- Do not create other documentation files unless explicitly instructed.

## Before and After Every Task

1. **Before:** read the relevant documents and check the task against them. If the task is not covered, or the request, docs, and code disagree, show what differs and ask. Agree the documentation change first; never build past the docs.
2. **During:** when the user's answer changes what the docs say, edit the document that covers it so it states the current decision. Do not keep a log of changes.
3. **After:** compare the result with the docs. Update facts and status, and remove duplicate or outdated content the task left behind. Goals, requirements, and decisions change only when the user says so.

## Operating Rules

- Ask clarifying questions when requirements, architecture, or intent are unclear. Do not assume.
- Keep responses concise and focused on the request.
- Obtain explicit user approval before making source-code or documentation changes. Approval for a task includes the status updates and cleanup in step 3.
- Status markers report verified reality, not intent: `✅ Complete`, `🔄 In Progress`, `⚠️ Blocked`. Use `✅` only after the work has been run and confirmed by the user.
- Name anything skipped, blocked, or unverified. Do not report partial work as complete.

These rules apply to every AI tool or agent working in this project, including tools without a dedicated configuration file.
