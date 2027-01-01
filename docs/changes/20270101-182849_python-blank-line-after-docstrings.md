---
type: Change
title: Require a blank line after Python docstrings
description: Added a documentation rule to the Python guidelines that requires a blank line after every docstring.
tags:
  - robotter
  - agents
  - python
status: stable
generated:
  by: claude-code/claude-opus-5-6
  at: 2027-01-01T18:28:49-05:00
sources:
  - id: python-development
    resource: /robotter/python_development.jinja2.md
---

# Summary

The Python guidelines now require a blank line after docstrings.[^python-development]

# Changes

## robotter/python_development.jinja2.md

- Bumped the version from 0.12.0 to 0.13.0.[^python-development]
- Added a rule to the `Documentation` section requiring a blank line after every
  docstring.[^python-development]

# Rationale

Without an explicit rule, spacing after docstrings varies across generated code. Requiring a blank
line makes that code uniform and visually separates documentation from implementation.

[^python-development]: Python development guidelines template
