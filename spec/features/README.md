---
format: https://specscore.org/features-index-specification
---

# Features

Feature specifications for this project.

## Index

| Feature | Status | Description |
|---------|--------|-------------|
| [Lifecycle Status Skill](lifecycle-status-skill/README.md) | Stable | A dedicated Claude Code skill — `specscore:change-status` — that wraps `specscore feature change-status`, `specscore idea change-status`, and `specscore task change-status` behind one entry point and explicitly advertises itself as the canonical route whenever an AI agent needs to change the lifecycle status of any SpecsCore artifact. Serves AI agents executing methodology workflows (`/specify`, `/plan`, `/implement`) that need to transition Feature, Idea, or Task statuses without falling back to direct file edits — and, for the Task kind, to record implementation-commit provenance at completion. |

## Open Questions

None at this time.

---
*This document follows the https://specscore.org/features-index-specification*
