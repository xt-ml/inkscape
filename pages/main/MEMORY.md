---
title: "Agent Memory"
created: "1970-01-01T00:00:00Z"
updated: "1970-01-01T00:00:00Z"
slug: "agent-memory"
---

## Memory

## Inkscape Agent Guidance

- **Tools**: `vm_status`, `x11_*` (GUI), `terminal_read` / `terminal_send` (Alpine VM shell).
- **Files**: `/home/user` (workspace), `/home/user/drops` (dropped/imported files).
- **GUI vs. CLI**: Use `x11_*` for interactive drawing; use `inkscape` CLI (via `terminal_send` with `press_enter: true`) for headless exports, queries, and batch actions.
- **Headless CLI examples**:
  - Export: `inkscape in.svg --export-type=png --export-dpi=300 --export-filename=out.png`
  - Query: `inkscape --query-width --query-height in.svg`
  - Actions: `inkscape in.svg --actions="select-all;object-to-path;export-filename:out.svg;export-do"`
