---
type: Change
title: Require uv for Python invocation and order private after public
description: Tightened the Python guidelines to forbid invoking python directly and to require private functionality be defined after public functionality.
tags:
  - robotter
  - agents
  - python
status: stable
generated:
  by: claude-code/claude-opus-5-5
  at: 2026-12-12T11:06:36-05:00
sources:
  - id: python-development
    resource: /robotter/python_development.jinja2.md
---

# Summary

The Python guidelines now explicitly prohibit invoking `python` directly and add an ordering rule
placing private functionality after public functionality.[^python-development]

# Changes

## robotter/python_development.jinja2.md

- Bumped the version from 0.10.0 to 0.11.0.[^python-development]
- Converted the `General` section to a list and extended the `uv` rule to state that `python` must
  not be invoked directly.[^python-development]
- Added a rule that private functions, classes, and methods are defined after public
  functionality, unless doing so results in errors.[^python-development]

# Rationale

Agents occasionally bypassed `uv` by calling `python` directly, running outside the project's
managed environment and dependencies; stating the prohibition removes that ambiguity. Defining
public functionality first lets readers see a module's interface before its implementation
details, with an exception for cases where definition order is required at import time.

[^python-development]: Python development guidelines template
