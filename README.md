# AgentForge Universal AGENTS

Reusable operating instructions for AI coding agents.

| Canonical template | Destination and purpose |
| --- | --- |
| [Project instructions](AGENTS.md) | The project's root `AGENTS.md`. Adapt engineering, architecture, development, documentation, validation, and maintenance policies to the project. This is the default adoption mode. |
| [Global Codex instructions](templates/codex/AGENTS.global.md) | `AGENTS.md` under `CODEX_HOME` (defaults to `~/.codex/AGENTS.md`). Covers general agent behavior, quality, autonomy, efficient execution, and communication across projects. Install only on explicit request. |

Personalize the global copy before installation. Keep it written in English and apply response-language preferences and any other user-specific settings only to that copy. Keep the two templates separate.

## Quick Start

Paste this prompt into your agent session.

```text
Use AgentForge as the reference for agent instructions:

https://github.com/ossacolsale/AgentForge-Universal-AGENTS.md

Inspect its README, canonical templates, and relevant supporting documentation.

### Default mode: project instructions

Unless I explicitly request global Codex configuration:

- Use AgentForge's root AGENTS.md as the canonical project template.
- Create or update this project's AGENTS.md, adapting it to its actual architecture, technology stack, conventions, requirements, build commands, testing strategy, security constraints, documentation, and release policies.
- Preserve applicable AgentForge principles without introducing unnecessary bureaucracy, speculative architecture, redundant documentation, or unverified assumptions.
- Keep project instructions concise and delegate detailed information to authoritative project documentation where appropriate.
- Do not import or merge `templates/codex/AGENTS.global.md`.
- Do not modify my global agent configuration.

### Optional mode: global Codex instructions

Only if I explicitly request global Codex configuration:

- Use `templates/codex/AGENTS.global.md` as the canonical source.
- Determine my preferred default response language from explicit instructions or established preferences.
- If no preference is known, ask whether I prefer a fixed response language or automatic adaptation to each request.
- Keep the instructions written in English while personalizing the response language and other explicitly requested user-specific settings.
- Inspect existing global instructions and preserve compatible preferences and local integrations.
- Identify conflicting instructions and request clarification when necessary rather than silently discarding them.
- Back up existing instructions before modifying them.
- Install the personalized copy under CODEX_HOME, defaulting to `~/.codex/AGENTS.md`.
- Do not modify AgentForge's canonical template, project instructions, hooks, sandbox settings, or unrelated configuration.

If I explicitly request both modes, perform them independently without merging their respective instruction files.

### General requirements

- Prioritize correctness, security, reliability, and maintainability over token savings.
- Preserve necessary reasoning, exploration, testing, and verification.
- Avoid arbitrary operational limits and mandatory third-party tools.
- Treat authoritative source material as the source of truth.
- Report changes, personalization decisions, validation results, and remaining blockers in my preferred language, or in the language of my request if no preference is established.
```

When adopting the project template for GitHub, keep the [GitHub Free resource policy](docs/ai/GITHUB-FREE.md) at the linked path. See the [documentation index](docs/ai/INDEX.md), [version](VERSION), [changelog](CHANGELOG.md), and [MIT license](LICENSE).

## Validate this repository

Requires Python 3; no third-party packages are needed.

```sh
python3 scripts/validate_repo.py
python3 -B -m unittest discover -s tests -v
```

The validator reports oversized agent instructions, index, or session-state files as **advisories** only; they do not fail validation. Suggested limits are heuristics, not mandatory requirements, and should not override project-specific needs. GitHub Actions runs validation and unit tests on pull requests and pushes to `main`. There is no release workflow.
