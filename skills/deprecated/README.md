# Deprecated

Skills I no longer use. Each entry says what replaced it and why, so the archive stays worth keeping.

- **[design-an-interface](./design-an-interface/SKILL.md)** — Generate multiple radically different interface designs for a module using parallel sub-agents.
  _Why deprecated:_ absorbed into [codebase-design](../engineering/codebase-design/SKILL.md) as [DESIGN-IT-TWICE.md](../engineering/codebase-design/DESIGN-IT-TWICE.md). The same parallel sub-agent pattern now runs on a chosen deepening candidate and uses the shared deep-module vocabulary (module, interface, depth, seam), instead of standing alone with its own evaluation criteria.
- **[qa](./qa/SKILL.md)** — Interactive QA session where user reports bugs conversationally and the agent files GitHub issues.
  _Why deprecated:_ hard-codes `gh issue create` and reads `UBIQUITOUS_LANGUAGE.md`, both conventions the repo has dropped. Reports now go through [triage](../engineering/triage/SKILL.md) (categorise, verify, write agent-ready briefs), and breakdowns into blocking-ordered issues are [to-tickets](../engineering/to-tickets/SKILL.md)' job. Both use whichever tracker [setup-matt-pocock-skills](../engineering/setup-matt-pocock-skills/SKILL.md) configured.
- **[request-refactor-plan](./request-refactor-plan/SKILL.md)** — Create a detailed refactor plan with tiny commits via user interview, then file it as a GitHub issue.
  _Why deprecated:_ split into steps that other skills already do better: the interview is [grill-me](../productivity/grill-me/SKILL.md), the written plan is [to-spec](../engineering/to-spec/SKILL.md), and the tiny-step breakdown is [to-tickets](../engineering/to-tickets/SKILL.md), which also handles wide refactors with expand–contract. Like `qa`, it was also tied to GitHub issues.
- **[ubiquitous-language](./ubiquitous-language/SKILL.md)** — Extract a DDD-style ubiquitous language glossary from the current conversation.
  _Why deprecated:_ replaced by [domain-modeling](../engineering/domain-modeling/SKILL.md). The glossary now lives in `CONTEXT.md` (plus ADRs in `docs/adr/`), not `UBIQUITOUS_LANGUAGE.md`, and it is maintained while designing, by the model as well as on request, rather than extracted once at the end of a conversation.
