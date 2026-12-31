---
type: Change
title: Attribute agents in prepare-pr commits
description: Added agent attribution to the prepare-pr skill via Co-Authored-By trailers, including trailers carried over from squashed commits.
tags:
  - robotter
  - skills
  - prepare-pr
status: stable
generated:
  by: claude-code/claude-opus-5-6
  at: 2026-12-31T15:15:16-05:00
sources:
  - id: prepare-pr-skill
    resource: /robotter/skills/prepare-pr/SKILL.md
---

# Summary

The `prepare-pr` skill now credits agents that helped create a change by ending the commit message
with `Co-Authored-By` trailers.[^prepare-pr-skill]

# Changes

## robotter/skills/prepare-pr/SKILL.md

- Bumped the version from 0.1.0 to 0.2.0.[^prepare-pr-skill]
- Added an `Attribute agents` section to Step 6:[^prepare-pr-skill]
  - One trailer is written per contributing agent; running the skill does not count as a
    contribution.
  - Distinct trailers, human or agent, are carried over from the commits being squashed.
  - Identities come from the agent's own configuration, and the user is asked when involvement or
    identity is unknown.
- Included trailers in the message passed to `Transform`.[^prepare-pr-skill]

# Rationale

Squashing discards the original commit messages, and any attribution they contain is lost with
them. Carrying trailers into the squashed commit preserves that record, and asking when details are
unknown prevents invented or incorrect credit.

[^prepare-pr-skill]: prepare-pr skill definition
