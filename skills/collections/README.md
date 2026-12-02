# Skill Collections

This directory groups collected skills by the product area they support. Each imported skill keeps its original skill name and source provenance; its entry lives at `skills/<collection>/<skill-name>/SKILL.md`, with any required references or assets kept beside it.

## Product areas

- [`superdevtools/`](./superdevtools/README.md) — developer tooling, CLIs, integrations, and workflow helpers.
- [`superpowers/`](./superpowers/README.md) — planning, debugging, implementation, review, and testing workflows.
- [`superskills/`](./superskills/README.md) — general-purpose skills, skill authoring, and skill discovery.
- [`superagents/`](./superagents/README.md) — agent roles, delegation, orchestration, and agent-facing tool guidance.
- [`superappdev/`](./superappdev/README.md) — application design and development across client, server, and mobile.
- [`superwebsitedev/`](./superwebsitedev/README.md) — website design, frontend implementation, browser work, and web testing.

A skill belongs in one primary collection to avoid duplicate copies. Cross-category use should be recorded as tags or links in the catalog, not by cloning the skill. If two files have the same skill name but different contents, retain both under source-qualified names and record both origins.

## Import rules

1. Search repositories in batches of about ten.
2. Compare candidate files with the destination before importing. Skip exact duplicates; retain meaningful variants with clear source attribution.
3. Preserve skill names, referenced resources needed to use the skill, and source repository/path/revision.
4. Check licenses and source visibility. This repository is public, so content imported from a private repository becomes public too; do not import private-source content without explicit approval.
5. Keep an inventory of imported, duplicate, skipped, and unresolved candidates so the collection can be audited and exported.

The initial batch has started; this catalog is a scaffold, not a claim that every repository has been searched.
