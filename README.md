# spec-driven

A lightweight, agent-friendly workflow for **spec-driven development**. Write a short feature idea, and the agent scaffolds a structured spec file and a dedicated Git branch — ready for planning and implementation.

---

## How It Works

1. **Trigger the spec workflow** with a short feature idea.
2. The agent parses your idea into a human-readable title and a git-safe slug.
3. A new branch (`agent/feature/<feature-slug>`) is created automatically.
4. A detailed spec file is saved under `_specs/<feature-slug>.md`.
5. You receive a summary of the branch name, spec file path, and feature title.

---

## Directory Structure

```
spec-driven/
├── .agent/
│   └── workflows/
│       └── specs.md       # Workflow definition for generating specs
├── _specs/
│   └── template.md        # Spec template used for all new features
└── README.md
```

---

## Usage

Run the `/specs` workflow with your feature idea:

```
/specs <your feature idea>
```

**Example:**

```
/specs notification dropdown for unread alerts
```

This will:
- Create branch: `agent/feature/notification-dropdown`
- Save spec: `_specs/notification-dropdown.md`

> **Note:** The workflow will abort if there are any uncommitted, unstaged, or untracked files in the working directory. Commit or stash your changes before running.

---

## Spec Template

Each generated spec follows this structure (from [`_specs/template.md`](./_specs/template.md)):

| Section | Purpose |
|---|---|
| **Summary** | Brief description of the feature |
| **Functional Requirements** | What the feature must do |
| **Possible Edge Cases** | Scenarios to handle carefully |
| **Acceptance Criteria** | Definition of done |
| **Open Questions** | Unresolved decisions or clarifications needed |

---

## Branch Naming Convention

All agent-generated branches follow the pattern:

```
agent/feature/<feature-slug>
```

Where `feature-slug` is:
- Lowercase
- Kebab-case
- Only `a-z`, `0-9`, and `-`
- Max 40 characters
