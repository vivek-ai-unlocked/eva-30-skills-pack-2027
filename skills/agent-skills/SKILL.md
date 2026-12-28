# Agent Skills

## Purpose
Design small, single-purpose agents with clear inputs, outputs, and human approval gates.

## When to use
Building n8n/agent workflows for lead follow-up or content.

## Workflow
1. Define one job per agent (audit, draft, follow-up, report).
2. Specify inputs, tools allowed, and output format.
3. Add a human approval gate before anything leaves the system.
4. Log every run: input, output, result.
5. Test on sample data before real customers.

## Output
Agent spec sheet + tested workflow.

## Guardrails
Agents draft; humans send. No auto-sending to clients.
