# Prompt Master

## Purpose
Advanced prompting: chain-of-thought scaffolding, self-checks, and structured outputs.

## When to use
Complex audits, scripts, research, and agent instructions.

## Workflow
1. Break the task into steps the model must follow.
2. Ask for evidence/source per claim.
3. Add a self-check: 'list anything you assumed'.
4. Force structured output (JSON/table) for downstream use.
5. Save winning prompts as templates with version notes.

## Output
Tested prompt template + sample output.

## Guardrails
If the model can't verify it, the prompt must say 'unknown'.
