# ICM Contributions Ledger

> A permanent record of all contributions accepted into the ICM Core Pipeline.
> Every child project that improves the framework is credited here.

## How Contributions Work

When a child project discovers something during execution that could improve the ICM framework:

1. The child project creates a contribution proposal (see `CONTRIBUTING.md`)
2. The proposal is reviewed by ICM maintainers
3. If accepted, the change is merged and this ledger is updated
4. The contributing project is credited in release notes

## Accepted Contributions

| # | Proposal ID | Project | Date | Category | Version Merged | Title |
|---|-------------|---------|------|----------|----------------|-------|
| 1 | PROP-2026-001 | memory-upgrade-llm | 2026-07-04 | error-handling | 1.3.0 | Context Window Overflow Recovery Protocol (conditional) |
| 2 | PROP-2026-002 | memory-upgrade-llm | 2026-07-04 | new-feature | 1.3.0 | Git-Commit-Triggered Memory Consolidation System (conditional: mechanism only) |

## Contribution Statistics

| Metric | Count |
|--------|-------|
| Total proposals received | 2 |
| Total accepted | 2 (both conditional) |
| Total deferred | 0 |
| Total rejected | 0 |
| Unique contributing projects | 1 |

## Proposals Directory

Active proposals are tracked in `proposals/`:

```
proposals/
├── pending/      # Submitted, awaiting review
├── accepted/     # Merged — credited here
├── deferred/     # Valid but not prioritized
└── rejected/     # Declined with rationale
```

## Release Notes

Per-version changelogs with attribution:

```
release_notes/
└── v{X.Y.Z}.md  — Changelog for version {X.Y.Z} with contribution credits
```
