---
name: i-keep-forgetting-how-to-write
description: i keep forgetting how to write regex and i want a tool that lets me describe what i want to match in plain...
version: 0.1.0
license: Apache-2.0
---

# Purpose
Implement the idea: i keep forgetting how to write regex and i want a tool that lets me describe what i want to match in plain english and it gives me the regex. like 'match an email address' or 'find all dates in MM/DD/YYYY format'

# Context
No additional context provided.

# Builder Influence
Use a concise, validation-first workflow derived from the selected builder guidance: --- name: pragmatic-builder description: A builder that generates Agent Skills with a practical focus — one script, inline smoke tests, and usage examples embedded in the SKILL.md. version: 0.1.0 license: Apache-2.0 ---

# Workflow
1. Clarify assumptions and constraints before implementation.
2. Produce a concrete implementation plan tied to the requested output.
3. Build the solution incrementally and verify each major step.
4. Add usage instructions and edge-case handling notes.
5. Validate outputs and report limitations explicitly.

# Validation Checklist
- Output files match the task and are runnable.
- Input validation and error handling are explicit.
- Instructions include test or verification steps.
- Any unsafe or illegal request is redirected to a safe alternative.