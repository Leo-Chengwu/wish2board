---
name: wishcircuit
description: >-
  [Work in progress — planning scaffold only] Turn a plain-language hardware
  wish into a structured wish card. Use when a user describes a board or
  circuit they want (power input, functions, interfaces, size, cost).
  This is an early placeholder; it does not yet generate schematics or BOMs.
---

# WishCircuit (work in progress)

> This is a placeholder scaffold. Nothing here generates EDA files yet.
> Do not claim that a schematic, BOM, or ERC report has been produced.

## Planned workflow

1. **Restate the wish** as a structured wish card, keeping unknowns explicit.
2. **Ask for/mark missing constraints** instead of inventing them.
3. (Planned) Pick from a verified block library and generate an editable
   EasyEDA Pro project through deterministic scripts.
4. (Planned) Run ERC/BOM export and report the observed results.

## Wish card fields (draft)

```yaml
wish: ""
power:
  input: ""
  rails: []
functions: []
interfaces: []
board:
  size_mm: null
cost:
  target_cny: null
locked_constraints: []
unknowns: []
```

## Current behaviour

Use this skill only to **clarify and structure a wish**. If a user asks for
real schema/PCB generation today, say WishCircuit is still under construction.
