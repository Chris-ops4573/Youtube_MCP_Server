# Stage 2 Review

Stage 2 = Design. Deliverables from the SRS (section 6): design docs, `brain-refine`, `brain-query`, `local-check`.

## Deliverables
- [x] Design document with the architecture, UML and ER diagrams: [[Design Document]]. Detailed notes: [[Design Components]], [[Design Classes]], [[Design Sequences]], [[Design Data]]
- [x] `local-check` skill (SK-2): see [[Testing]]
- [x] `brain-refine` skill (SK-3): `.claude/skills/brain-refine/`
- [x] `brain-query` skill (SK-3): `.claude/skills/brain-query/`
- [x] `brain-ingest` skill (SK-3): `.claude/skills/brain-ingest/`
- [x] Skills have valid `SKILL.md`, cite a note and have evals (SK-4, TQ-7): see [[Brain]] and [[Skill Evaluations]]
- [x] Skill cases that need a person to judge them: done in Stage 3 by a person, see [[Skill Evaluations]] and [[Stage 3 Review]]
- [x] ADRs cite brain notes (SE-3): every ADR in the [[Index]] has a `Cites:` line
- [x] Development plan (SE-4): [[Development Plan]]

## TBDs due by Stage 2
| TBD | Question | Result |
|---|---|---|
| TBD-1 | Language and libraries | Python 3.11+: [[ADR-008 Python 3.11 and libraries]] |
| TBD-3 | Are like dates available? | Yes, from the likes playlist: [[ADR-010 Like dates from the likes playlist]] |
| TBD-4 | stdio or HTTP? | stdio only: [[ADR-009 Stdio transport only]] |
| TBD-9 | Transcripts? | No, metadata only: [[ADR-011 Metadata only, no transcripts]] |
| TBD-8 | Re-check API unit costs | **Done later, in Stage 3** (2026-11-26): confirmed by a person in Google's Quota Calculator, see [[Quota]] |

## Done early (Stage 3 and later work)
FR-1, FR-2, FR-7 and the FR-6 sign-in core are built and tested. See [[Traceability]].

## Not part of this review
- TBD-2, TBD-5 and TBD-6 (Stage 3) are still open, and TBD-7 (cover page names) was closed in Stage 3: see [[Requirements]].
- The CI check for notes and skills (SRS section 6) is built: `python scripts/brain.py check`, see [[Brain]].

## Design submission checklist
What the design submission asks for, and where each item is in this repository. The project follows the SRS layout (the vault is `docs/`, skills are in `.claude/skills/` where Claude Code finds them), so the paths differ from the generic names in the course handout.

| Required | Where it is |
|---|---|
| Design doc: system architecture, design documentation, UML diagrams, ER diagram | [[Design Document]] (architecture, class diagram, sequence diagram, ER diagram), with the detailed [[Design Components]], [[Design Classes]], [[Design Sequences]] and [[Design Data]] |
| `docs/adr/`: ADRs citing a brain note | 21 ADRs in `docs/adr/`, all listed in the [[Index]]. Each has a `Cites:` line, and `python scripts/brain.py check` fails the build if one is missing (SE-3) |
| `brain-refine` skill | `.claude/skills/brain-refine/SKILL.md` |
| `brain-query` skill | `.claude/skills/brain-query/SKILL.md` |
| `local-check` skill, first working version | `.claude/skills/local-check/SKILL.md`, backed by `scripts/local_check.py` |
| Obsidian vault: index, log, refined PARA notes | [[Index]] and [[Log]] in `docs/`; PARA folders `docs/Projects/`, `docs/Areas/`, `docs/Resources/` and `docs/Archive/` (the finished refactor plan is archived) |
| Stage 2 review note | this note |

Also in the repository: `brain-ingest` and `video-to-playlist` skills, each with an `evals.md` ([[Skill Evaluations]]), and the CI check for notes and skills ([[Brain]]).
