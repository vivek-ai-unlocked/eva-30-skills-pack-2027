# Anthropic Skills

## Purpose
Write clear instructions for AI: role, context, constraints, examples, and output format in every prompt.

## When to use
Writing prompts for Gemini/Claude/ChatGPT in n8n, Eva scripts, or audits.

## Workflow
1. Give the model a role and the exact goal.
2. Provide only relevant context; remove noise.
3. State constraints (length, language, what to avoid).
4. Show one good example of the desired output.
5. Specify output format (JSON, table, script) explicitly.

## Output
A reusable prompt template with placeholders.

## Guardrails
Never ask the model to invent facts, prices, or contact details.
