---
name: generate-requirements
description: Interview the user and produce a requirements document (terminology, personas, prioritized goals, constraints, non-goals, and traceable requirements) for a software project. Use when the user asks to gather or write requirements, a spec, or a PRD, define personas or user stories, or create or update docs/REQUIREMENTS.md.
metadata:
    version: 0.2.0
---

# Generate Requirements
The document describes what the system must do, never how. It must not name technologies, frameworks, libraries, or designs unless they are imposed constraints (e.g. "must integrate with the existing billing system"), not design choices.

| | Example |
|---|---|
| Bad | R-004: The system shall store sessions in Redis with a 30 minute TTL. |
| Good | R-004: The system shall end an inactive Session after 30 minutes. |
| Bad | R-007: The search page shall be fast. |
| Good | R-007: The system shall return Search Results within 2 seconds for 95% of queries. |

## Workflow
Steps 2-6 each end by presenting the artifact and iterating until the user confirms it.

**0. Check for an Existing Document**
If `docs/REQUIREMENTS.md` exists, ask whether to update it or replace it. When updating, read it first, interview only for changes, keep existing IDs stable (never reuse a retired ID), and bump the version (major: requirements removed or changed incompatibly; minor: additions; patch: wording). When replacing, bump the existing major version. Either way, set Status to `Draft` until step 9.

**1. Interview**
Ask a few questions at a time (no more than 3). Cover each area below; the interview ends when every area is answered or the user explicitly defers it (record deferred areas as open questions):

- Problem: what problem exists today and why it matters.
- Users: who uses or is affected by the system, and what motivates them.
- Scope: what the system must do, and what it explicitly will not do.
- Constraints: conditions imposed from outside (platforms, regulations, existing systems, budgets, deadlines).
- Quality expectations: performance, security, privacy, accessibility, availability.
- Success: how the user will know the system succeeded.
- References: existing documents, systems, or links worth citing.

When the user offers an implementation detail, ask what outcome it achieves and record the outcome. Keep it only if the user confirms it is an imposed constraint.

Record notes in a scratch file rather than only in the conversation so they survive context compaction. When the interview ends, present a short summary of the notes and ask the user to correct it before continuing.

**2. Terminology**
Extract domain terms from the notes. Each concept has exactly one term, and each term has exactly one meaning; ask the user to resolve any synonyms or homonyms. Order terms so that a term is defined before any definition that uses it; if definitions are circular, ask the user to resolve the cycle.

From this point on, use only the confirmed terms in questions and in every later artifact.

**3. Personas**
Identify each distinct group of people who interact with or are affected by the system. For each, describe its characteristics and motivations. (Use "motivations", not "goals", to avoid conflicting with the system goals in step 4.)

**4. Prioritized Goals**
Write each goal as a user story ("As a [persona], I want [capability] so that [benefit]") with a priority of P0 (must have), P1 (should have), or P2 (nice to have), plus a success criterion that makes it verifiable. Assign IDs `G-001`, `G-002`, ... and order by priority.

**5. Constraints and Non-Goals**
List imposed constraints (`C-001`, ...) and non-goals (`NG-001`, ...): things the system will explicitly not do.

**6. Requirements**
Derive requirements from the confirmed artifacts. Each requirement:

- Has an ID: `R-001`, ... for behavioral requirements and `NFR-001`, ... for quality requirements (performance, security, etc.).
- Is a single "shall" statement using confirmed terms.
- References the goal IDs it supports.
- Has acceptance criteria that a tester could verify without asking the author.

Group requirements by category.

**7. Write the Document**
Write `docs/REQUIREMENTS.md` using the template below. New documents start at Status `Draft` and Version `0.1.0`.

Table rows do not produce link targets, so give each term, persona, goal, constraint, non-goal, and requirement an anchor (`<a id="g-001"></a>`) and link references to it (`[G-001](#g-001)`). Anchor IDs are lowercase with spaces replaced by hyphens (`term-search-results`) so links resolve. Link the first use of a term in each section to its definition. Cite references gathered during the interview.

```markdown
# [name]

| Status | Version |
|---|---|
| [Draft \| Accepted \| Rejected] | [semantic version] |

[brief description of the problem and the system]

## Terminology
| Term | Definition |
|---|---|
| <a id="term-[term-slug]"></a>[term] | [definition] |

## Personas
| Persona | Characteristics | Motivations |
|---|---|---|
| <a id="persona-[persona-slug]"></a>[persona] | [characteristics] | [motivations] |

## Prioritized Goals
| Id | Priority | Goal | Success Criterion |
|---|---|---|---|
| <a id="g-001"></a>G-001 | P0 | As a [persona], I want [capability] so that [benefit] | [criterion] |

## Constraints
| Id | Constraint |
|---|---|
| <a id="c-001"></a>C-001 | [constraint] |

## Non-Goals
| Id | Non-Goal |
|---|---|
| <a id="ng-001"></a>NG-001 | [non-goal] |

## Requirements
### [category]
| Id | Requirement | Goals | Acceptance Criteria |
|---|---|---|---|
| <a id="r-001"></a>R-001 | The system shall [behavior]. | [G-001](#g-001) | [criteria] |

## Open Questions
- [question deferred during the interview]

## References
- [link]
```

Omit Constraints, Non-Goals, Open Questions, or References only when empty.

**8. Final Checks**
Verify each item. When a check fails because of a possible gap in the user's intent (e.g. a goal with no requirement), ask the user rather than inventing content; fix mechanical issues directly.

- No implementation details other than confirmed constraints.
- Every domain term used is defined, used consistently, and every defined term is used.
- Every persona appears in at least one goal.
- Every goal is referenced by at least one requirement; every requirement references at least one goal.
- No requirement contains vague, untestable wording ("fast", "intuitive", "user-friendly", "etc.").
- No requirements duplicate or conflict with each other or with a non-goal.
- Every link resolves to an anchor in the document.

**9. Review and Confirm**
Present the document to the user and revise until they approve it. On approval, set Status to `Accepted`.
