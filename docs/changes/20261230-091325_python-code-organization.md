---
type: Change
title: Define code organization order for Python
description: Replaced the private-after-public rule in the Python guidelines with an explicit four-part ordering of types, variables, and functions.
tags:
  - robotter
  - agents
  - python
status: stable
generated:
  by: claude-code/claude-opus-5-6
  at: 2026-12-30T09:13:25-05:00
sources:
  - id: python-development
    resource: /robotter/python_development.jinja2.md
---

# Summary

The Python guidelines now include a `Code Organization` section that defines the order in which
public and private code appears. It replaces the single rule that placed private functionality
after public functionality.[^python-development]

# Changes

## robotter/python_development.jinja2.md

- Bumped the version from 0.11.0 to 0.12.0.[^python-development]
- Removed the private-after-public rule from the `General` section.[^python-development]
- Added a `Code Organization` section with this order, which applies unless it results in
  errors:[^python-development]
  1. Public types, classes, and/or attributes/variables
  2. Public functions and/or methods
  3. Private types, classes, and/or attributes/variables
  4. Private functions and/or methods

# Rationale

The [previous rule](/docs/changes/20261212-110636_python-uv-private-ordering.md) separated public
from private functionality but did not say how types, variables, and functions are ordered within
each group. An explicit order removes that ambiguity, so generated code has a consistent layout
that still presents the public interface before implementation details.

[^python-development]: Python development guidelines template
