# Everhush Central CodeRabbit Configuration

This repository holds the organization-wide central CodeRabbit configuration (`.coderabbit.yaml`, Schema V2) for **Everhush** public repositories.

## How It Works
- Repositories without a local `.coderabbit.yaml` inherit these organization defaults automatically once the **CodeRabbit** GitHub App (`coderabbitai`) is installed on eligible public repositories.
- Repositories that require custom overrides can add a local `.coderabbit.yaml` with `inheritance: true` at the top level so organization defaults remain inherited.
- Repository-specific guideline files (such as `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, and `REVIEW.md`) are automatically loaded via `knowledge_base.code_guidelines.enabled: true`.
- Private repositories are intentionally excluded from CodeRabbit access unless explicitly approved by organization owners.
