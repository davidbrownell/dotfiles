---
type: Change
title: Add generate-requirements skill
description: Added a skill that interviews the user and produces a traceable, implementation-agnostic requirements document at docs/REQUIREMENTS.md.
tags:
  - robotter
  - skills
  - requirements
status: stable
generated:
  by: claude-code/claude-opus-5-5
  at: 2026-12-18T13:49:57-05:00
sources:
  - id: generate-requirements-skill
    resource: /robotter/skills/generate-requirements/SKILL.md
  - id: install-script
    resource: /install.py
---

# Summary

Added the `generate-requirements` skill, which guides an agent through a structured interview and
produces `docs/REQUIREMENTS.md` containing terminology, personas, prioritized goals, constraints,
non-goals, and traceable requirements.[^generate-requirements-skill] The install script renders
every directory under `robotter/skills`, so the skill is installed without further
changes.[^install-script]

# Changes

## robotter/skills/generate-requirements/SKILL.md

- Added the skill definition at version 0.2.0.[^generate-requirements-skill]
- Established that requirements describe what the system must do, never how, with examples
  contrasting implementation-specific and untestable wording against acceptable
  requirements.[^generate-requirements-skill]
- Defined a nine-step workflow: check for an existing document (update or replace, with ID
  stability and semantic version bumps), interview in batches of at most three questions with
  notes kept in a scratch file, then derive terminology, personas, P0-P2 goals written as user
  stories, constraints, non-goals, and requirements, each confirmed with the user before
  continuing.[^generate-requirements-skill]
- Required stable IDs (`G-`, `C-`, `NG-`, `R-`, `NFR-`), anchors on every table row, and links
  from requirements to the goals they support.[^generate-requirements-skill]
- Provided a document template and final checks covering implementation leakage, term
  consistency, persona and goal coverage, untestable wording, duplicates or conflicts, and link
  resolution.[^generate-requirements-skill]

# Rationale

Requirements gathered ad hoc tend to mix design decisions with needs, use inconsistent terms, and
lack a link between what users want and what the system must do. A repeatable interview with a
fixed structure keeps the document focused on outcomes, makes each requirement testable, and
provides traceability from personas to goals to requirements so that later design and review work
has a stable reference.

[^generate-requirements-skill]: generate-requirements skill definition
[^install-script]: Dotfiles install script
